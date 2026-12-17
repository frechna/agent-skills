---
description: Qualitätstor vor Merge/Deploy – Tests, Code-Review und bei Bedarf Security-Audit parallel
argument-hint: [basis-branch, Standard main]
---

Abnahme des aktuellen Stands gegen den Basis-Branch `$ARGUMENTS` (leer = `main`).

1. `pytest -q` ausführen. Wenn rot: stoppen, mit dem Skill `fehlersuche` beheben, dann neu beginnen.
2. Geänderte Dateien ermitteln: `git diff --name-only <basis>...HEAD` und ungespeicherte Änderungen.
3. **In einer einzigen Nachricht parallel starten**:
   - Agent `code-reviewer` mit Basis und Spec-Datei, falls vorhanden
   - Agent `security-auditor` **nur**, wenn der Diff eine Datei aus „Sicherheitsrelevante Dateien“ in `docs/SICHERHEIT.md` berührt oder neue Routen ohne Login, Importe von Webseiten, Uploads oder Tokens einführt
4. Befunde einordnen:
   - `kritisch` oder `hoch` beheben, mit Test, dann Schritt 1 wiederholen
   - `wichtig` beheben oder begründet zurückstellen
   - `klein` nur notieren
5. Ergebnis in höchstens 8 Zeilen melden:

```
Abnahme: BESTANDEN | NICHT BESTANDEN
Tests: …
Review: …   Security: … (oder: nicht nötig)
Behoben: …
Offen: …
```
