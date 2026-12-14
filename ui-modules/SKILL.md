---
name: ui-modules
description: Beschreibt die Verzeichnisse der UI unter src/ und was wohin gehört. Verwenden beim Umsetzen eines Features oder Changes (features/use-case, features/changes), beim Anlegen oder Verschieben von Dateien unter src/ und vor jedem Commit, um zu prüfen, ob neue Dateien am richtigen Ort liegen.
---

# Aufbau der Module in der UI

Der Skill gilt nur für `src/`, nicht für die Verzeichnisse `features/`, `shared/` oder das Backend im Projekt-Root.
Für `shared/` gilt der Skill `shared-modules`, für das Backend der Skill `backend-modules`.
Pfad-Aliase: `@/*` → `src/*`, `@features/*` → `src/features/*`, `@shared/*` → `shared/*`.

Stack: React, tanstack-router (file-basiertes Routing), tanstack-query, Tailwind und shadcn.

# Wohin gehört eine Datei?

| Die Datei …                                                   | gehört nach                         |
|---------------------------------------------------------------|-------------------------------------|
| setzt einen HTTP-Request an das Backend ab                    | `api/`                              |
| ist eine Query (lesender Zugriff mit tanstack-query)          | `views/`                            |
| ist ein Hook für einen Use Case (schreibender Zugriff)        | `features/<feature>/use-cases/`     |
| ist eine Komponente, die nur ein Feature verwendet            | `features/<feature>/components/`    |
| ist eine Komponente, die mehrere Features verwenden           | `components/<art>/`                 |
| passt ein shadcn-Element an                                   | `components/<art>/`, nie `components/ui/` |
| ist eine Dashboard-Aktion eines Features                      | `features/<feature>/actions/`       |
| gehört zum Rahmen (Layout, Breadcrumb, Navigation, Not-Found) | `application/<bereich>/`            |
| ist eine fachunabhängige Hilfsfunktion oder ein Hook          | `lib/`                              |
| ist nur ein Typ, der überall gebraucht wird                   | `common/`                           |
| legt eine URL fest                                            | `routes/admin/` oder `routes/user/` |
| ist ein Test                                                  | neben der getesteten Datei          |
| testet die ganze Anwendung über den Router (Routen, Rahmen)   | `tests/`                            |
| ist eine gemeinsame Hilfe der Tests (Setup, Mocks, Rendern)   | `tests/`                            |
| bildet im gemockten Modus das Backend nach (MSW-Handler)      | `mocks/`                            |

Beispiel Todo-Liste: `api/todos.ts`, `views/todos.ts` mit `useTodos`, `features/todos/use-cases/use-add-todo.ts`,
`features/todos/components/todos-page.tsx`, `routes/user/todos.tsx`.

# Regeln je Verzeichnis

- **`src/`** direkt: nur `main.tsx`, `query-client.ts`, `index.css`, `vite-env.d.ts` und `routeTree.gen.ts`.
  `routeTree.gen.ts` wird von tanstack-router generiert und **nie von Hand geändert**.
- **`api/`**: eine Datei pro Aggregat. Keine Hooks, kein Caching.
- **`views/`**: eine Datei pro Aggregat. Nur lesende Zugriffe, ruft `api/` auf.
- **`application/`**: nur die Unterordner `breadcrumb`, `layout` (inkl. `not-found.tsx`) und `navigation`.
  In `navigation` liegen nur Definitionen der Navigations-Items, keine Komponenten.
- **`common/`**: nur Typen, kein ausführbarer Code.
- **`lib/`**: kennt keine fachlichen Features. Hier liegt, was nur die UI braucht: React-Hooks wie `use-now`, den
  Kontext des angemeldeten Users (`user-context`) und Hilfen für Bibliotheken (`utils` mit `cn`). Was Client und
  Server beide brauchen, gehört nach `shared/`. Beispiel Formatierung: Der Text „fällig in 3 Tagen“ steht in
  `shared/format.ts`, wenn auch der Server ihn zeigt. Die CSS-Klasse für ein überfälliges Todo steht in
  `src/lib/format.ts`, weil nur die UI sie braucht.
- **`components/`**: nur Unterordner nach Art, z. B. `buttons`, `cards`, `form`, `login`, `page`, `table`,
  `text`, `ui`. Keine Dateien direkt in `components/`. Welche Unterordner es gibt, nennt der Projekt-Skill.
  Ein neuer Unterordner nur nach Rückfrage.
- **`components/ui/`**: shadcn-Elemente, **nie von Hand ändern**, nur über shadcn. Anpassungen kommen in eine eigene
  Komponente in einem anderen Unterordner von `components/`.
- **`features/<feature>/`**: nur die Unterordner `components`, `use-cases` und `actions`. Kein `pages/`.
  - Die Einstiegskomponente für die Route heißt `<name>-page.tsx` und liegt in `components/`.
  - In `use-cases/` eine Datei pro Use Case, benannt `use-<use-case>.ts`.
  - Direkt im Feature-Verzeichnis liegt nur, was sich nicht eindeutig in einen Unterordner einsortieren lässt.
- **`routes/`**: die Verzeichnisstruktur legt die URLs fest (`admin/`, `user/`). Jede Datei legt mit
  `createFileRoute` eine Route an und zeigt die Einstiegskomponente eines Features. Keine Logik, keine eigenen
  Komponenten.
- **`mocks/`**: nur in Projekten mit gemocktem Backend (MSW). Eine Datei pro Aggregat wie in `api/`, mit den
  Handlern für dessen Endpoints, eingetragen in `mocks/handlers.ts`. Dazu die gemeinsamen Teile des Mocks (`db.ts`,
  `http.ts`, `session.ts`, `browser.ts`, `server.ts`). Die Handler prüfen Eingaben mit den Schemas aus `@shared` und
  antworten mit denselben Statuscodes wie ein echtes Backend.
- **`tests/`**: nur Tests, die die ganze Anwendung über den Router rendern (`routeTree`, `UserProvider`), z. B.
  die Routen, die Navigation oder das Dashboard. Eine Datei pro Thema. Alle anderen Tests liegen neben der
  getesteten Datei als `<name>.test.ts(x)`. Dazu die gemeinsamen Hilfen aller Tests: das Setup für `setupFiles`
  von vitest, der fetch-Mock und das Rendern der App.

# Wer darf wen importieren?

- `routes` → `features`, `application`, `components`
- `application` → `features`, `components`, `lib`, `views`, `common`
- `features` → `components`, `lib`, `views`, `api`, `common`, `@shared`. Features importieren nicht aus anderen
  Features. Aus `application/` nur die Definitionen in `application/navigation` (Navigations-Items, Kataloge und
  reine Funktionen dazu), keine Komponenten und nichts aus `layout` oder `breadcrumb`.
- `lib` → `lib`, `common`, `@shared` und Bibliotheken. Nie `api`, `views` oder `components`. Ausnahme: `lib/mock.ts`
  startet den Mock aus `mocks/browser.ts`.
- `mocks` → `mocks`, `@shared` und Bibliotheken. Tests aller Verzeichnisse dürfen aus `mocks/` importieren,
  Produktivcode außer `lib/mock.ts` nie.
- `components`, `lib`, `views`, `api`, `common` importieren nie aus `features`, `application` oder `routes`.

# Beim Umsetzen eines Features oder Changes

Schon beim Planen und Anlegen der Dateien entscheidet dieser Skill, wohin jede neue Datei kommt. Ein angepasstes
shadcn-Element (z. B. ein Button mit eigenem Stil) wird sofort eine eigene Komponente in `components/<art>/`,
nicht erst im Review. Wo CSS-Klassen stehen dürfen und wann daraus eine Komponente wird, regelt der Skill
`ui-styling`.

# Prüfung vor dem Commit

Vor jedem Commit werden alle neuen und verschobenen Dateien unter `src/` gegen diesen Skill geprüft: Liegt die
Datei im richtigen Verzeichnis, heißt sie richtig und hält sie die Import-Regeln ein?

Gibt es einen Verstoß, wird nicht committet. Stattdessen dem User jeden Verstoß melden (Datei, Regel, Vorschlag für
den richtigen Ort) und nachfragen. Nur wenn der User ausdrücklich bestätigt, dass der Verstoß in Ordnung ist, darf
committet werden.
