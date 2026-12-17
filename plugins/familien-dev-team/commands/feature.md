---
description: Neues Feature von der Idee bis zur Abnahme – Spec, Plan, Bauen mit Tests, Review
argument-hint: <was gebaut werden soll>
---

Feature: $ARGUMENTS

Du bist Lead-Entwickler*in. Du planst, baust und integrierst selbst. Agenten setzt du nur für Tests und Prüfungen ein.

1. **Planen** mit dem Skill `feature-planen`: Spec und Plan unter `docs/specs/`. Offene Fragen stellst du mir, bevor gebaut wird, eine nach der anderen. Danach zeigst du mir den Plan in 5–10 Zeilen und wartest auf mein OK.
2. **Bauen** mit dem Skill `bauen-mit-tests`, Aufgabe für Aufgabe, ein Commit pro Aufgabe. Bei Oberfläche zusätzlich `oberflaeche`, bei Anmeldung, Fremd-Abrufen oder Portal zusätzlich `sicherheit`. Bei unklarem Fehler `fehlersuche`.
   - Zum Suchen im Code den eingebauten `Explore`-Agenten nutzen, statt viele Dateien selbst zu lesen.
   - Wenn eine Aufgabe viel Testarbeit hat, kann der `test-engineer` die Tests parallel schreiben.
3. **Abnahme** wie in `/abnahme` beschrieben.
4. **Bericht** an mich, höchstens 10 Zeilen: was gebaut ist, Tests, Review-Urteil, offene Punkte. Deployen nur, wenn ich es sage (Skill `nas-deploy` im App-Repo).
