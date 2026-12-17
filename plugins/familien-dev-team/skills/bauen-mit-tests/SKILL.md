---
name: bauen-mit-tests
description: Baut Änderungen in kleinen Schritten, jeden mit Test zuerst (rot, grün, aufräumen). Verwenden für jede Code-Änderung, jeden Bugfix und jede Aufgabe aus einem Plan.
---

# Bauen mit Tests

Kurzfassung von `incremental-implementation` und `test-driven-development` (addyosmani/agent-skills).

Testbefehl: wie in der `CLAUDE.md` des Projekts, im Folgenden kurz `pytest -q`.

## Der Zyklus (pro Aufgabe)

1. **Rot**: Test schreiben, der das gewünschte Verhalten beschreibt. Laufen lassen, **muss scheitern**, und zwar aus dem erwarteten Grund.
2. **Grün**: Minimalen Code schreiben, bis der Test besteht. Nicht mehr.
3. **Aufräumen**: Namen, Duplikate, Struktur verbessern. Tests bleiben grün.
4. **Gesamtlauf**: `pytest -q` komplett grün, dann committen (eine Aufgabe = ein Commit).

**Bugfix = Beweis zuerst**: Erst ein Test, der den Fehler nachstellt (rot), dann der Fix (grün). Ohne roten Test kein Fix.

## Regeln

- **Einfach zuerst**: Die einfachste Lösung, die die Akzeptanz erfüllt. Keine Abstraktion „für später“.
- **Im Rahmen bleiben**: Nur anfassen, was die Aufgabe verlangt. Gefundenes anderes Problem notieren, nicht nebenbei mit umbauen.
- **Eins nach dem anderen**: Nie zwei Verhaltensänderungen ohne Testlauf dazwischen.
- **Immer lauffähig**: Nach jedem Schritt startet die App, und die Tests laufen.
- **Sichere Standards**: Neues Verhalten ist aus, bis es fertig ist. Neue Einstellungen haben harmlose Standardwerte.
- **Rückbaubar**: Datenbank-Änderungen nur additiv (neue Spalte/Tabelle mit Default). Nie Spalten löschen oder umbenennen, solange alte Daten existieren.

## Gute Tests

- **Verhalten statt Interna**: über die API (`client` aus `tests/conftest.py`) oder öffentliche Funktionen testen, nicht private Helfer.
- **Echte Teile statt Mocks**: echte SQLite im Temp-Ordner (macht die Fixture schon). Mocken nur Fremd-Netz (TBR, Rezeptseiten, Lidl, ntfy).
- **Aufbau Arrange, Act, Assert**, ein Konzept pro Test, Name sagt das Verhalten: `test_einkaufsliste_zieht_vorrat_ab`.
- **Lieber lesbar als DRY**: Testdaten im Test sichtbar halten.
- **Portal-Änderungen** (`finanzen/portal/server.py`) immer mit Test in `tests/test_portal.py`, besonders bei Anmeldung, Pfaden und Weiterleitung.

## Warnsignale

- Test nach dem Code geschrieben und nie rot gesehen
- „Test angepasst, damit er grün wird“, ohne Begründung
- Mehr als ~100 geänderte Zeilen ohne Testlauf
- Tests übersprungen oder auskommentiert

## Fertig, wenn

Die Akzeptanz ist durch Tests belegt und `pytest -q` ist grün. Der Diff enthält nur das, was die Aufgabe verlangt.
