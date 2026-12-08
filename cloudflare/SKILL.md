---
name: cloudflare
description: Wie ein Projekt auf Cloudflare läuft - ein Worker mit Static Assets (worker/, wrangler.jsonc), Endpoints unter /api/…, Bindings und wrangler types, Variablen und Secrets (.dev.vars, wrangler secret), D1 mit Drizzle und Migrationen, Tests mit getPlatformProxy, Deploy mit Workers Builds, Cloudflare Access und die bekannten Fallen. Verwenden bei Arbeiten am Worker, an wrangler.jsonc, an Variablen oder Secrets, an D1 und Migrationen, an Tests des Workers, an der Anmeldung über Access und beim Deploy in einem Projekt mit Cloudflare.
---

# Cloudflare

Gilt in Projekten, die mit `create-project` für die Plattform Cloudflare angelegt wurden (Abschnitt „Plattform:
Cloudflare“ in `CLAUDE.md`). Wohin eine Datei im Backend gehört, beschreibt `backend-modules`. Hier steht, wie der
Worker und die lokale Umgebung funktionieren. Was nur ein Projekt betrifft, steht im Projekt-Skill
`cloudflare-<suffix>`.

## Worker und Assets

- Ein Worker liefert alles aus. Static Assets (`dist/` aus `vite build`) liefert Cloudflare direkt aus, unbekannte
  Pfade bekommen `index.html` (`not_found_handling: "single-page-application"`). Nur `/api/*` erreicht den Worker
  (`run_worker_first: ["/api/*"]`). Statische Dateien kosten nichts und zählen nicht als Request.
- `worker/index.ts` ist der Einstieg. Er sucht in `ENDPOINTS` den Endpoint zum Pfad, sonst 404. **Jeder neue
  Endpoint wird dort eingetragen.**
- Ein Endpoint ist eine Datei `worker/api/<aggregat>.ts` wie eine Netlify Function:
  `export const config = {path: ["/api/todos", "/api/todos/:id"]}` und `export default` ein Handler
  `(req, {env, params, waitUntil}) => Response`. Kein Framework (kein Hono).
- Hilfen liegen in `worker/lib/`, die Testumgebung in `worker/test/`.
- `env` kommt bei jedem Request mit, es gibt kein `process.env`. Bindings (`env.DB`) und Variablen nur über `env`.
- Arbeit nach der Antwort (Logs, Aufräumen) mit `waitUntil(promise)`, sonst bricht die Laufzeit sie ab.

## Konfiguration und Typen

- **`wrangler.jsonc`**: `name`, `main`, `compatibility_date`, `compatibility_flags: ["nodejs_compat"]`, `assets`,
  `workers_dev: false`, `observability`, Bindings wie `d1_databases`, Variablen in `vars`, Domain in `routes` mit
  `custom_domain: true`.
- **`npm run types`** (`wrangler types`) erzeugt `worker-configuration.d.ts` mit dem Typ `Env` und den Typen der
  Laufzeit. **Nach jeder Änderung an `wrangler.jsonc` oder `.dev.vars` ausführen**, die Datei wird eingecheckt.
- `compatibility_date` legt das Verhalten der Laufzeit fest. Nur bewusst anheben und danach testen.
- Vite baut mit `@cloudflare/vite-plugin` (in `vite.platform.ts`) Frontend und Worker. `wrangler deploy` nimmt die
  erzeugte Konfiguration aus dem Build.

## Lokal entwickeln

- `npm run dev` startet Vite auf Port **3000** mit dem Worker in workerd (derselben Laufzeit wie die Produktion) und
  lokalen Bindings unter `.wrangler/state/`. Kein Docker, kein zweiter Prozess.
- Lokale Variablen und Secrets stehen in `.dev.vars` (nie eingecheckt, Vorlage `.dev.vars.example`).
- Bindings sind lokal, solange in `wrangler.jsonc` kein `"remote": true` steht. So berührt die Entwicklung die
  Produktion nie.

## D1 und Migrationen

- D1 ist SQLite. Das Schema steht in `db/schema.ts` (Drizzle, `sqlite-core`), Zugriff mit `getDb(env)` aus
  `worker/lib/db.ts`.
- Migration erzeugen nur mit `npm run db:generate` (eigene SQL-Migration:
  `npx drizzle-kit generate --custom --name <name>`), nie von Hand in `db/migrations/`. Angewendet werden sie mit
  wrangler: `npm run db:migrate:local`, die Produktion mit `npm run db:migrate:prod` (`--remote`), **nur wenn der
  User es ausdrücklich verlangt**.
- **Keine interaktiven Transaktionen.** `db.transaction()` mit Lesen und Schreiben dazwischen gibt es nicht. Mehrere
  Schreibvorgänge atomar mit `db.batch([...])`. Regeln, die über Zeilen gehen (z. B. „es muss ein Administrator
  bleiben“), sichert ein Trigger mit `RAISE(ABORT, '<CODE>')` ab, der Endpoint erkennt den Code in der Meldung.
- Fremdschlüssel sind in D1 eingeschaltet, `ON DELETE CASCADE` wirkt, und Trigger feuern auch beim Cascade.
- Zeitpunkte als ISO-8601-Text speichern (`text`), SQLite hat keinen Datumstyp.

## Tests

- Tests des Workers laufen in vitest unter Node, mit echten Bindings aus `getPlatformProxy` (wrangler).
  `createTestEnv(vars)` aus `worker/test/env.ts` liefert ein frisches D1 im Arbeitsspeicher mit allen Migrationen und
  `request(path, init, vars)`, das einen Request an den Worker schickt.
- `@cloudflare/vitest-pool-workers` (Tests in workerd) unterstützt vitest 5 noch nicht und wird deshalb nicht
  verwendet. Was nur in workerd gilt, zeigt `npm run dev`.
- Variablen aus `.dev.vars` gelten auch in den Tests. Ein Test setzt deshalb selbst, was er braucht.
- Unter vitest ist das Vite-Plugin aus (`vite.platform.ts`), die UI-Tests laufen wie sonst mit jsdom.

## Variablen und Secrets

- Variablen ohne Geheimnis in `wrangler.jsonc` unter `vars`, Secrets mit `npx wrangler secret put <NAME>`.
  `npx wrangler secret list` zeigt nur die Namen, nie die Werte.
- **Den Wert immer per Pipe übergeben:** `printf '<wert>' | npx wrangler secret put <NAME>`. Im `!`-Modus von
  Claude Code gibt es keine Eingabe: die Abfrage von wrangler speichert dann einen leeren Wert und meldet trotzdem
  „Success“. Ein geheimer Wert gehört nicht in den Chat, dann führt der User den Befehl in einem eigenen Terminal aus.
- Damit `Env` ein Secret kennt, steht es in `.dev.vars.example` (lokal leer oder mit einem Wert für die
  Entwicklung) und danach `npm run types`.
- Nie Secrets in `wrangler.jsonc`, im Code oder in einem Commit.

## Deploy

- **Workers Builds** ist mit dem GitHub-Repo verbunden (Dashboard: Worker → Settings → Builds): jeder Push auf
  `main` baut (`npm run build`) und deployt (`npx wrangler deploy`), jeder andere Branch bekommt eine Preview.
  Der Name des Workers im Dashboard muss `name` in `wrangler.jsonc` entsprechen.
- Workers Builds setzt `WORKERS_CI_COMMIT_SHA`, `vite.config.ts` nimmt daraus den Commit für den Dialog „Version“.
- `npx wrangler deployments list` zeigt die Deploys, `npx wrangler tail` die Logs der Produktion live.
- Befehle, die den Browser öffnen (`wrangler login`), führt der User mit `! npx wrangler …` aus. Für Secrets siehe
  „Variablen und Secrets“: per Pipe, nie mit der Abfrage im `!`-Modus.

## Vorschauen

Workers Builds lädt für jeden anderen Branch eine Vorschau hoch (`<id>-<worker>.<subdomain>.workers.dev`).

- **Bindings werden nicht geerbt.** Mit D1 bricht der Upload ab („missing a `previews` block“). Die Vorschau bekommt
  ein eigenes D1 (`npx wrangler d1 create <name>-preview`) im Block `previews` von `wrangler.jsonc`, nie das D1 der
  Produktion. Auch `observability` steht dort eigens, sonst gibt es für Vorschauen keine Logs.
- **Die `d1`-Befehle kennen den Block `previews` nicht.** Migrationen und Skripte gegen das D1 der Vorschau laufen
  mit einer eigenen kleinen Konfiguration, z. B.
  `wrangler d1 migrations apply DB --remote --config wrangler.preview.jsonc`. Eine neue Migration kommt dort vor
  dem Push des Branches an.
- **Secrets** (z. B. `ACCESS_TEAM_DOMAIN`, `ACCESS_AUD`) für alle Vorschauen in der Preview base config:
  `printf '<wert>' | npx wrangler preview base-config secret put <NAME>`. Für eine bestehende Vorschau:
  `npx wrangler preview secret put <NAME> --name <branch>`, das erzeugt sofort ein neues Deployment.
- **Logs:** `wrangler tail` zeigt nur die Produktion. Logs einer Vorschau stehen im Dashboard (Observability, Feld
  `preview`). Ein 500 mit `wallTimeMs: 0` heißt: der Worker ist vor jedem Netzwerk- oder D1-Zugriff gescheitert, z. B.
  an fehlenden oder leeren Secrets.

## Cloudflare Access

In Projekten mit der Variante „Access“ (`create-application`) meldet Cloudflare Access an, die Anwendung prüft die
Rollen (Skill `authorization`). Ausnahme von `authentication`: kein eigenes Login.

- Access ist am Worker eingeschaltet (Worker → Access → „All traffic“). Das schützt Domain, `workers.dev` und
  Previews. Die Policy (wer hereindarf) steht im Dashboard, nicht im Repo.
- Der Worker prüft trotzdem selbst das JWT aus `Cf-Access-Jwt-Assertion` (`worker/lib/access.ts`): Signatur über
  `https://<team>/cdn-cgi/access/certs`, Aussteller `https://<team>`, Audience = AUD-Tag der Anwendung. Team und
  AUD stehen als Secrets `ACCESS_TEAM_DOMAIN` und `ACCESS_AUD`. Fehlen sie, antwortet der Worker mit 500.
- Lokal gilt `ACCESS_DEV_EMAIL` aus `.dev.vars` als angemeldeter User, nur für Requests an `localhost`.
- Ein neuer User wird beim ersten Aufruf ohne Rolle angelegt. Die Rolle vergibt ein Administrator.
- Abmelden: `/cdn-cgi/access/logout` (beendet die Sitzung für alle Anwendungen des Teams).
- Läuft die Sitzung ab, leitet Access `/api/*` auf seine Anmeldung um. `fetch` folgt dem nicht
  (`redirect: "manual"`), die App lädt neu.
- Service-Tokens (Agents) haben keine E-Mail im JWT und werden noch nicht unterstützt.

## Fallen

- `tsc` kennt `Env` oder ein Binding nicht: `npm run types` vergessen.
- Eine Seite unter einem tiefen Pfad zeigt 404: `not_found_handling` fehlt in `assets`.
- `/api/…` liefert `index.html`: `run_worker_first` fehlt, oder der Endpoint steht nicht in `ENDPOINTS` (dann 404 als JSON).
- `wrangler d1 …` ohne `--local`/`--remote`: die Befehle von wrangler arbeiten lokal, `--remote` geht an die Produktion.
- CPU-Zeit: im Free-Plan 10 ms pro Request. Teures Rechnen (z. B. bcrypt) passt nicht, Warten auf D1 zählt nicht.
- Node-APIs nur mit `nodejs_compat` und nicht vollständig: kein Dateisystem, keine Kindprozesse.
