---
name: pull-request
description: Erstellt aus dem Arbeitsstand einen Branch, committet, pusht, öffnet einen Pull Request gegen main und merged ihn. Bei Code-Änderungen erst nach grünen Checks, bei reiner Dokumentation sofort. Verwenden, wenn der User „PR“, „Pull Request“ oder „commit, PR und merge“ sagt. Nie von selbst nach Abschluss einer Arbeit.
---

# Pull Request erstellen und mergen

## Nur auf ausdrücklichen Auftrag

- Der Skill läuft nur, wenn der User im aktuellen Auftrag ausdrücklich einen PR verlangt. Ein „mach weiter“
  oder „setz das um“ ist kein Auftrag für einen PR, auch wenn frühere Änderungen mit einem PR endeten.
- Ist eine Arbeit fertig und es gibt keinen solchen Auftrag, wird nichts committet, gepusht oder gemerged.
  Stattdessen dem User das Ergebnis melden und fragen, ob ein PR erstellt werden soll.
- Ändert der PR das Aussehen der App, vor dem Merge den Link zur Deploy-Vorschau nennen (falls es eine gibt)
  und auf das OK des Users warten, auch wenn die Checks grün sind.

1. Den Arbeitsstand ansehen mit `git status --short` und `git log --oneline -5`.
2. Steht man auf `main`, zuerst einen Branch anlegen: `git checkout -b <type>/<thema>`, z. B.
   `docs/todo-use-case` oder `feat/todo-due-date`. Der `type` ist derselbe wie in der Commit-Nachricht.
   Liegen schon lokale Commits auf `main`, den Branch dort anlegen und `main` danach auf `origin/main`
   zurücksetzen (`git branch -f main origin/main`), damit nichts verloren geht.
3. Committen nach dem Skill `commit`, also mit Prüfungen, Format und den Regeln, was nie ins Git kommt.
4. Pushen: `git push -u origin <branch>`.
5. Den PR öffnen mit `gh pr create --base main`:
   - **Titel:** wie die Commit-Nachricht, `<type>(<scope>): <Beschreibung>` auf Deutsch.
   - **Beschreibung:** Abschnitt `## Zusammenfassung` mit einer kurzen Liste der Änderungen. Ändert der PR
     keinen Code, steht dort zusätzlich „Nur Dokumentation, kein Code.“
6. Mergen, abhängig davon, ob der PR Code ändert (siehe unten).
7. Danach aufräumen (siehe „Branch löschen“ unten), dann den Merge-Commit mit
   `git log --oneline -2` melden, zusammen mit dem Link zum PR.

## Wann auf die Checks gewartet wird

Welche Checks ein PR bekommt (Build, Deploy-Vorschau, Tests in der CI), beschreibt der Projekt-Skill. Sind sie
in der Branch Protection von `main` nicht Pflicht, prüft der Agent sie selbst.

- **Mit Code-Änderung** (alles außer reiner Dokumentation): warten, bis die Checks fertig sind, und nur
  mergen, wenn sie grün sind.
  ```sh
  gh pr checks <nr> --watch --interval 15
  gh pr merge <nr> --squash
  ```
  Schlägt ein Check fehl, nicht mergen, sondern dem User den Check und den Link melden.
  Hat der PR keine Checks, nach grünen lokalen Prüfungen aus dem Skill `commit` mergen.
- **Ohne Code-Änderung**, z. B. nur Markdown unter `features/` oder `.claude/skills/`: nicht warten, sofort mergen.
  **Ausnahme Netlify:** Baut jeder Merge nach `main` (Skill `netlify`, „Buildzeit sparen“), wird ein PR ohne
  Code-Änderung nicht gemerged, nur auf ausdrückliche Nachfrage des Users. Den PR offen lassen und den Link melden.
  ```sh
  gh pr merge <nr> --squash
  ```

## Merge

Immer als Squash-Merge (`--squash`). Der Commit auf `main` heißt dann wie der PR mit der Nummer, z. B.
`docs(todos): Use Case Todo anlegen beschreiben (#4)`.

## Branch löschen

Löscht GitHub den Remote-Branch nach dem Merge selbst („Automatically delete head branches“), nicht
`--delete-branch` verwenden. Das Aufräumen darf keinen Fehler erzeugen, wenn der Branch schon weg ist:

```sh
git checkout main && git pull
git push origin --delete <branch> 2>/dev/null || true
git fetch --prune
git branch -D <branch> 2>/dev/null || true
```

`git fetch --prune` steht nach dem Löschen, weil GitHub den Branch erst kurz nach dem Merge entfernt. Ein
früheres Prune würde den lokalen Verweis `origin/<branch>` sonst stehen lassen.
