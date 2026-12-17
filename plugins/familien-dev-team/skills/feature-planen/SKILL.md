---
name: feature-planen
description: Macht aus einer Idee eine kurze Spec und einen Plan aus kleinen, prüfbaren Aufgaben. Verwenden, bevor ein neues Feature oder eine größere Änderung (mehr als eine Datei, neue Daten, neue Route) gebaut wird.
---

# Feature planen

Kurzfassung von `spec-driven-development` und `planning-and-task-breakdown` (addyosmani/agent-skills).
Ziel: wenig Text, keine offenen Fragen beim Bauen.

## 1. Spec (max. 1 Bildschirmseite)

Datei `docs/specs/<jjjj-mm-tt>-<kurzname>.md`, Abschnitte:

- **Ziel**: Welches Problem der Familie wird gelöst? Ein Satz.
- **Verhalten**: 3–7 Akzeptanzkriterien als „Wenn … dann …“. Jedes ist später ein Test.
- **Nicht-Ziele**: Was ausdrücklich nicht gebaut wird.
- **Berührt**: Module/Dateien, Datenbank-Tabellen, Routen, Portal (`server.py`) ja/nein.
- **Risiken**: Daten, Anmeldung, Handy-Bedienung, NAS-Deploy.
- **Offene Fragen**: Nur echte Entscheidungen der Familie. Diese **vor** dem Bauen stellen, eine nach der anderen.

Bei kleinen Änderungen (eine Datei, klares Verhalten) die Spec weglassen und direkt planen.

## 2. Plan

- **Vertikal schneiden**: Jede Aufgabe liefert ein sichtbares Stück Verhalten (DB → API → Oberfläche → Test), nicht „erst alle Tabellen, dann alle Routen“.
- **Größe**: Eine Aufgabe = ca. 1–3 Dateien, in einer Sitzung fertig, mit eigenem Test. Größer → teilen.
- **Reihenfolge**: Riskantes zuerst (Fremd-Webseiten, Datenmigration, Anmeldung).
- **Checkpoint** nach je 2–3 Aufgaben: `pytest -q` grün, kurz im Browser prüfen.
- **Parallel** nur, was keine Dateien teilt. Dann je ein Worktree.

Format pro Aufgabe (in der Spec-Datei unter „Plan“):

```
### A<n>: <Titel>
Akzeptanz: <welches Kriterium aus der Spec>
Dateien: <pfade>
Test: <testname oder Prüfschritt>
```

## Warnsignale

- Aufgabe ohne Test oder Prüfschritt
- „Und außerdem …“-Aufgaben (zwei Dinge in einer)
- Plan ändert `data/`, `.env` oder das Portal, ohne dass die Spec das als Risiko nennt
- Mehr als ~8 Aufgaben → Feature teilen und in zwei Lieferungen bauen

## Fertig, wenn

Spec und Plan liegen in `docs/specs/`. Offene Fragen sind beantwortet, und jede Aufgabe hat einen Test.
