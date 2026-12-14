---
name: dependencies
description: Wie wir npm-Dependencies auswählen, prüfen und aktualisieren - Bibliothek oder eigener Code, Bericht mit npm outdated und npm audit, Updates innerhalb der Ranges, Major-Updates einzeln mit Skills und Codemods der Pakete, Lücken in indirekten Dependencies, overrides, Install-Skripte (allowScripts), min-release-age, @types/node und fest gesetzte Versionen. Verwenden, wenn der User Dependencies prüfen oder aktualisieren möchte, bei Sicherheitslücken aus npm audit wenn npm install Lücken, ERESOLVE-Warnungen oder ungeregelte Install-Skripte meldet, und bevor für ein allgemeines Problem (Parser, Editor, Diff …) eine Bibliothek aufgenommen oder eigener Code geschrieben wird.
---

# Dependencies

Gilt für Projekte mit npm und Node. Hier steht, wann eine Bibliothek statt eigenem Code aufgenommen wird und wie
bestehende Dependencies aktualisiert und Sicherheitslücken geschlossen werden. Wie die Größe einer neuen Dependency
gemessen wird, beschreibt `performance`. Was nur ein Projekt
betrifft (Sonderfälle, Freigaben, Overrides, offene Updates), steht im Projekt-Skill `dependencies-<suffix>`.

# Bibliothek oder eigener Code

Bevor für ein allgemeines Problem eine Bibliothek aufgenommen oder eigener Code geschrieben wird:

1. **Abschätzen, wie viel eigener Code entstünde und wie viel der Bibliothek genutzt würde.**
   - Nur wenig wird genutzt, und eigener Code bleibt kurz und überschaubar: eigener Code. Beispiel: ein paar Zeilen,
     die Markdown-Zeichen um eine Auswahl setzen.
   - Viel eigener Code für etwas Gelöstes mit vielen Randfällen (Parser, Editor, Diff, Datumsrechnung), und die
     Bibliothek ist gut gepflegt: Bibliothek. Beispiele: `jsonc-parser` statt eines eigenen JSON-Parsers, CodeMirror
     statt eines Textfelds mit eigener Tastatur- und Cursorlogik.
2. **Pflege prüfen und dem User als Tabelle zeigen:** Herausgeber und Maintainer, Downloads pro Woche, Releases im
   letzten Jahr, letzter Commit, offene Issues, Lizenz, Abhängigkeiten, Install-Skripte, bekannte Lücken (OSV unter
   `api.osv.dev`, `npm audit`, GitHub Advisories). Ein altes Release ist kein Mangel, wenn die Bibliothek fertig ist
   und das Repository gepflegt wird. Ein archiviertes Repository kann ein Umzug sein: `repository` in `npm view`
   zeigt, wo entwickelt wird.
3. **Größe im Browser messen** nach `performance`: Build vorher und nachher, Haupt-Chunk und der Chunk der Seite,
   die die Bibliothek lädt.
4. **Der User entscheidet.** Der Agent empfiehlt und begründet, nimmt aber keine neue Bibliothek ohne Zustimmung auf.

# Wann

- Dependencies werden nur auf Auftrag des Users geprüft und aktualisiert, nie nebenbei in einer anderen Arbeit.
- Meldet `npm install` bei einer anderen Arbeit neue Lücken, ERESOLVE-Warnungen oder Install-Skripte, die noch
  nicht geregelt sind, weist der Agent den User darauf hin, ändert aber nichts.

# Werkzeuge

- Nur npm: `npm outdated`, `npm update --save`, `npm install <pkg>@<version>`, `npm audit`, `npm ls`,
  `npm explain`. Kein `ncu`: Es ist ein Paket mehr aus dem Netz und hält sich nicht sicher an `min-release-age`.
- Die `.npmrc` des Projekts enthält `min-release-age=7`. npm installiert dann nur Versionen, die mindestens 7 Tage
  alt sind, denn kompromittierte Releases werden meist in den ersten Tagen entdeckt. Eine jüngere Version, z. B.
  für eine dringende Sicherheitslücke, nur auf ausdrücklichen Wunsch des Users.

# Ablauf

Vor jedem Schritt fragt der Agent den User. Jeder Schritt nach dem ersten wird ein eigener PR nach dem Skill
`pull-request`, mit dem Typ `chore(deps)` und einem Branch `chore/<thema>`.

## Schritt 1: Prüfen und berichten

Nichts ändern. Zuerst den Abschnitt „Offen“ im Projekt-Skill lesen, dann `npm outdated --long` und `npm audit`.
Der Bericht hat vier Teile:

1. **Updates innerhalb der Ranges**, gruppiert nach Frontend, Backend und Tools.
2. **Updates, die `package.json` ändern** (Major, 0.x, fest gesetzte Versionen), mit einer Einschätzung pro
   Paket. Hilfen für die Migration, die die Release Notes nennen, gehören dazu (siehe Schritt 3).
3. **`npm audit`** mit der Kette zu jeder Lücke (`npm ls <pkg>`, `npm explain <pkg>`) und der Einschätzung, ob der
   betroffene Code überhaupt läuft.
4. **Vorschlag**, welche Schritte in welcher Reihenfolge.

## Schritt 2: Updates innerhalb der Ranges

Ein PR mit:

- `npm update --save`: Die Ranges in `package.json` steigen auf die installierten Versionen (`^8.4.1` statt
  `^8.3.4`). So zeigt `package.json`, welche Version mindestens gebraucht wird.
- `npm audit fix`, **nie** `npm audit fix --force`: Das stuft Pakete auch zurück.
- Sicherheitsupdates fest gesetzter Versionen (siehe Regeln).

Nach Semver bringen diese Updates keine Breaking Changes, deshalb wird hier nicht nach Hilfen für die Migration
gesucht.

## Schritt 3: Major-Updates einzeln

Jedes Major-Update und jedes Update einer 0.x-Version (dort zählt die Minor-Version wie eine Major-Version) wird
ein eigener PR. So ist sofort klar, welches Update etwas kaputt gemacht hat.

1. **Peer-Dependencies prüfen:** Welche Pakete hängen davon ab, und erlauben ihre `peerDependencies` die neue
   Version (`npm view <abhängiges-paket> peerDependencies`)?
2. **Release Notes und Leitfaden zur Migration lesen.** Ist das Update blockiert, gilt der Weg, den der Hersteller
   dokumentiert (z. B. zwei Versionen nebeneinander über npm-Aliase). Gibt es keinen, wird gewartet und das
   Update im Projekt-Skill unter „Offen“ eingetragen.
3. **Neue Version auf dem Branch installieren** und nach Hilfen suchen:
   - im Paket: `node_modules/<pkg>/skills/`, `node_modules/<pkg>/skill/`, `node_modules/<pkg>/codemods/` (auch
     unter `build/` oder `dist/`). Diese Hilfen passen genau zur installierten Version.
   - beim Hersteller: Codemods oder Skills, die die Release Notes oder der Leitfaden nennen.
4. **Skills aus Paketen** direkt aus `node_modules` lesen und befolgen, nicht nach `~/.claude/skills/` kopieren.
   Widersprechen sie unseren Skills (z. B. `architecture`, `ui-styling`), gelten unsere.
5. **Codemods** nur aus dem Paket oder vom Hersteller und mit fester Version. Vor einem Codemod per `npx` den
   User fragen, das ist fremder Code aus dem Netz. Der Codemod läuft auf dem Branch bei sauberem Arbeitsstand.
   Danach den Diff durchsehen und alle Prüfungen laufen lassen. Den Diff des Codemods und die Handarbeit danach
   getrennt committen, damit im PR zu sehen ist, was automatisch kam.

Vorabversionen (RC, Beta, Canary) wählt der Agent nie selbst. Er nennt sie als Möglichkeit mit Vor- und
Nachteilen, entscheiden muss der User.

# Prüfungen pro Schritt

- Die Prüfungen aus dem Skill `commit` (Tests, Lint, Typen, Format).
- `npm run build` vorher und nachher, mit dem Vergleich der Größe nach `performance`.
- Eine Stichprobe mit dem Werkzeug, das sich geändert hat, z. B. `drizzle-kit check` nach einem Update von
  drizzle oder `tsc -v` nach einem Update von TypeScript. Die Tests decken Werkzeuge oft nicht ab.
- Vor dem Merge die Checks des PR.

In der Beschreibung des PR stehen die Messungen: Größe beim Start, `npm audit` vorher und nachher und bei einem
Major-Update der Weg der Migration.

# Regeln

## Lücken in indirekten Dependencies

1. Nie `npm audit fix --force`.
2. Prüfen, über welche Kette die Lücke kommt und ob der betroffene Code läuft (wird das Paket importiert, wird
   die betroffene Funktion genutzt?).
3. Wege in dieser Reihenfolge: das übergeordnete Paket aktualisieren, dann ein Eintrag in `overrides`, sonst die
   Lücke bewusst hinnehmen und den Grund im Projekt-Skill festhalten.
4. Jeder Override steht im Projekt-Skill mit Grund und mit der Bedingung, unter der er wieder entfällt. Ein Override
   ohne diese Bedingung bleibt sonst für immer stehen.

## Install-Skripte

Seit npm 11 laufen Install-Skripte (`install`, `postinstall`) nur, wenn sie in `allowScripts` in `package.json`
freigegeben sind. Das schützt gegen Pakete, die bei `npm install` fremden Code ausführen.

- Für jedes Paket, das `npm install-scripts ls` meldet, nachsehen, was das Skript tut.
- Nur freigeben (`npm install-scripts approve <pkg>`), wenn ohne das Skript etwas fehlt, z. B. eine Binärdatei,
  die nur das Skript herunterlädt. Sonst ablehnen (`npm install-scripts deny <pkg>`).
- Die Entscheidung mit Grund im Projekt-Skill festhalten.
- Danach meldet `npm install-scripts ls` kein Paket mehr.

Eine Freigabe gilt nur für die freigegebene Version. Nach einem Update fragt npm erneut.

## Node und `@types/node`

- Die Node-Version der Produktion steht im Projekt, z. B. in `.nvmrc`. Netlify nimmt sie für den Build und
  übernimmt sie für die Functions.
- Die Major-Version von `@types/node` folgt dieser Version und ist nie höher, sonst erlaubt TypeScript APIs, die
  es in der Produktion nicht gibt. Beide werden nur zusammen erhöht, in einem eigenen PR.

## Fest gesetzte Versionen

Eine Version ohne `^` oder `~` ist absichtlich festgelegt.

- Vor einem Update mit `git log -S'"<pkg>": "<version>"' -- package.json` nachsehen, warum.
- Nur bei einer Sicherheitslücke oder auf Wunsch des Users ändern.
- Die neue Version bleibt fest gesetzt (`npm install <pkg>@<version> --save-exact`).
