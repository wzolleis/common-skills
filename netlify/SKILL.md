---
name: netlify
description: Wie ein Projekt auf Netlify läuft - Netlify Functions unter /api/…, netlify.toml und _redirects, netlify dev, Umgebungsvariablen und Kontexte, die lokale MariaDB in Docker (OrbStack), Migrationen mit Drizzle, Deploy und Deploy-Previews, und die bekannten Fallen. Verwenden bei Arbeiten an Functions, an der Konfiguration von Netlify, an Variablen oder Secrets, an der lokalen Datenbank, bei Migrationen und beim Deploy in einem Projekt mit Netlify.
---

# Netlify

Gilt in Projekten, die mit `create-project` für die Plattform Netlify angelegt wurden (Abschnitt „Plattform:
Netlify“ in `CLAUDE.md`). Wohin eine Datei im Backend gehört, beschreibt `backend-modules`. Hier steht, wie Netlify
und die lokale Umgebung funktionieren. Was nur ein Projekt betrifft, steht im Projekt-Skill `netlify-<suffix>`.

## Functions

- Das Backend sind **Netlify Functions** (nicht Edge Functions) unter `netlify/functions/`, eine Datei pro
  Aggregat. Es gibt kein `netlify/edge-functions/`.
- Eine Function ist `(req: Request, context: Context) => Response | Promise<Response>` (Typen aus
  `@netlify/functions`). Der Pfad steht in der Datei: `export const config: Config = {path: "/api/<aggregat>"}`,
  mehrere Pfade als Array (z. B. `["/api/users", "/api/users/:id"]`).
- Gemeinsame Hilfen liegen in `netlify/functions/lib/`. Netlify macht jede Datei direkt in `netlify/functions/` zu
  einer Function, ein Unterverzeichnis nur, wenn es eine `index.ts` oder eine Datei mit seinem Namen enthält. Deshalb
  gibt es kein `lib/index.ts` und kein `lib/lib.ts`.
- Geplante Functions mit `export const config: Config = {schedule: "0 2 * * *"}` (Cron in UTC). Sie laufen nur im
  veröffentlichten Deploy, nicht in Previews und nicht unter `netlify dev`.
- Functions sind zustandslos: Sessions und alles Dauerhafte stehen in der Datenbank, nicht im Arbeitsspeicher.

## Konfiguration

- **`netlify.toml`**: `[build]` mit `command = "npm run build"` und `publish = "dist"`, `[functions]` mit
  `directory = "netlify/functions"`.
- **Kein Abschnitt `[dev]`.** `netlify dev` erkennt Vite selbst. Mit `[dev]` und `command`/`targetPort` wendet es
  `public/_redirects` auch auf die Module von Vite an, liefert für `/src/main.tsx` die `index.html` aus, und die
  Seite bleibt leer.
- **`public/_redirects`** leitet alle Pfade auf `index.html` (SPA). Die Pfade der Functions gehen vor.
- **`tsconfig.backend.json`** prüft `netlify/functions` und `db/schema.ts`.

## Lokal entwickeln

| Befehl             | Was läuft                                                                  |
|--------------------|----------------------------------------------------------------------------|
| `npx netlify dev`  | Vite und die Functions auf Port **8888** mit der lokalen Datenbank. Der normale Weg |
| `npm run dev:test` | Dasselbe auf Port 8889 mit der Testdatenbank                               |
| `npm run dev`      | Nur Vite auf Port 3000, ohne Functions: `/api/…` antwortet nicht           |

`netlify dev` setzt `NETLIFY_DEV=true` und lädt die Variablen aus `.env.local`. Fehlt eine Variable dort, nimmt es
sie aus den Einstellungen der Site bei Netlify, und das sind die Werte der **Produktion**.

## Lokale Datenbank

- MariaDB 10.11 (wie die Produktion, Zeichensatz `latin1`) im Container `<name>-db` aus `compose.yaml`, Port
  `127.0.0.1:3307`, Volume `<name>-mariadb`. Docker kommt von **OrbStack**, es muss laufen (`npm run orb`).
- Zwei Datenbanken im selben Container: `<db>` für die Entwicklung, `<db>_test` für Tests und `dev:test`.
- `docker compose` immer über die npm-Skripte `db:up`, `db:down`, `db:reset`. Sie übergeben `--env-file .env.local`.
- Die Werte in `.env.local` gelten nur beim ersten Start mit leerem Volume. Ein neues Passwort braucht `npm run db:reset`.
- **Schutz der Produktion:** `netlify/functions/lib/db.ts` bricht unter `netlify dev` ab, wenn `DB_HOST` nicht
  lokal ist. Skripte laden ihre Zugangsdaten über `scripts/lib/env.ts`: lokal `.env.local`, nur mit
  `APP_ENV=production` die `.env.production`. Beide Dateien sind nie eingecheckt.
- Der Pool hat eine Verbindung (`connectionLimit: 1`), weil das Shared Hosting nur wenige erlaubt. Abfragen laufen
  nacheinander, auch mit `Promise.all`.
- Mehr im Projekt: `features/boundaries/local-environment.md`.

## Migrationen

- Das Schema steht in `db/schema.ts` (Drizzle, `mysql-core`). Eine Migration entsteht nur mit `npm run db:generate`
  (eigene SQL-Migration: `npx drizzle-kit generate --custom --name <name>`), nie von Hand in `db/migrations/`.
- `npm run db:migrate:local` wendet sie auf beide lokalen Datenbanken an.
- `npm run db:migrate:prod` migriert die Produktion mit `.env.production`. **Nur, wenn der User es ausdrücklich
  verlangt.**

## Variablen und Secrets

- Werte der Produktion nur für den Kontext `production` setzen, Secrets mit `--secret`:
  `npx netlify env:set DB_PASSWORD <wert> --context production --secret`.
- `npx netlify env:list` zeigt die Variablen (Secrets ohne Wert). Werte nennt der User, Claude erfindet keine.
- Nie Zugangsdaten in `netlify.toml`, im Code oder in einem Commit.

## Deploy

- Die Site ist mit dem GitHub-Repo verbunden: jeder Push auf `main` deployt die Produktion, jeder Pull Request
  bekommt eine **Deploy-Preview**. Die Checks der Netlify-GitHub-App (`deploy/netlify` u. a.) zeigen das Ergebnis,
  der Link zur Preview steht im Check `deploy/netlify`.
- **Buildzeit sparen:** Jeder Merge nach `main` und jeder PR löst einen Build aus, auch ohne Code-Änderung. Ein PR,
  der nur Dokumentation ändert, wird deshalb nicht von selbst gemerged, sondern nur, wenn der User es ausdrücklich
  verlangt. Besser: Beschreibung und Umsetzung auf demselben Branch, dann gibt es einen Merge und einen Build.
- `npx netlify status` zeigt Site und Verknüpfung, `npx netlify open` öffnet die Site.
- Befehle, die interaktiv fragen (`netlify login`, `netlify init`), führt der User mit `! npx netlify …` aus.

## Fallen

- Leere Seite unter `netlify dev`: Abschnitt `[dev]` in `netlify.toml` (siehe oben).
- `/api/…` antwortet nicht: läuft `npm run dev` statt `npx netlify dev`?
- Die Function verbindet sich mit der Produktion: `.env.local` fehlt oder `DB_HOST` fehlt darin.
- Eine geplante Function läuft nicht: sie läuft nur im veröffentlichten Deploy.
