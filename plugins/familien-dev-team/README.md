# familien-dev-team

Schlankes Dev-Team für die Familien-Apps (Familien-Super-App, Familienfinanzen-Portal).
Zugeschnitten aus [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills): nur das, was wir brauchen, auf Deutsch und stark gekürzt (5 Skills mit zusammen ~11 KB statt 26 mit ~360 KB).

## Installation

```
/plugin marketplace add frechna/agent-skills
/plugin install familien-dev-team@addy-agent-skills
```

Im App-Repo ist das Plugin über `.claude/settings.json` bereits vorgemerkt, Claude Code fragt beim ersten Öffnen danach.
Das Plugin `agent-skills` (alle 26 Original-Skills) bitte **nicht** zusätzlich aktivieren. Es überschneidet sich mit diesem Plugin und kostet in jeder Sitzung Kontext.

## Team

| Rolle | Wer | Modell | Werkzeuge |
|---|---|---|---|
| Lead-Entwickler*in | Hauptsitzung: plant, baut, integriert | Sitzungsmodell (Opus) | alle |
| Code-Reviewer | Agent `code-reviewer` | Sonnet | nur lesen + Bash |
| Test-Engineer | Agent `test-engineer` | Sonnet | schreibt nur in `tests/` |
| Security-Auditor | Agent `security-auditor`, nur bei sicherheitsrelevanten Diffs | Opus | nur lesen + Bash |
| Recherche im Code | eingebauter Agent `Explore` | (eingebaut) | nur lesen |
| Deploy | Skill `nas-deploy` im App-Repo, dahinter ein Skript | – | – |

Es gibt bewusst keinen Router- oder Chef-Agenten. Die Hauptsitzung bzw. ein Befehl orchestriert, Agenten rufen keine Agenten auf.

## Ablauf

```
/feature <Idee>  →  feature-planen  →  bauen-mit-tests (Commit je Aufgabe)  →  /abnahme  →  nas-deploy
```

| Skill | Wofür |
|---|---|
| `feature-planen` | Spec (1 Seite) + Plan aus kleinen, vertikalen Aufgaben in `docs/specs/` |
| `bauen-mit-tests` | rot → grün → aufräumen, ein Commit pro Aufgabe |
| `fehlersuche` | Ursache statt Symptom, Regressionstest |
| `sicherheit` | Anmeldung fail closed, freie Pfade, SSRF, CSRF, Geheimnisse |
| `oberflaeche` | Handy-PWA, Vanilla-JS, drei Zustände, `sw.js`-Version |

Für Bugs im Diff und Aufräumen die eingebauten Befehle `/code-review`, `/simplify` und `/security-review` nutzen, nicht nachbauen.

## Warum das Token spart

1. **Wenig Dauerlast**: 5 kurze Skill-Beschreibungen statt 26. Skill-Texte werden erst geladen, wenn sie greifen, und sind 2–3 KB groß statt 8–22 KB.
2. **Modell passend zur Rolle**: Reviews und Tests laufen auf Sonnet. Opus ist dem Lead und dem seltenen Security-Audit vorbehalten.
3. **Kurze Berichte**: Agenten liefern höchstens ~30 Zeilen Befunde, keine Diff-Nacherzählung.
4. **Feste Abläufe als Skripte**: Deploy (`finanzen/nas/update.sh`) und Test-Gate (Hook) laufen ohne Nachdenken. Bei Erfolg sind sie still.
5. **Projektwissen in `CLAUDE.md`**: Architektur und Stolperfallen stehen im App-Repo, statt in jeder Sitzung neu erkundet zu werden.
6. **Suchen delegieren**: Der `Explore`-Agent liest viele Dateien in seinem eigenen Kontext und gibt nur das Ergebnis zurück.

## Upstream-Updates

Die Original-Skills unter `skills/` bleiben unverändert, damit sich der Fork mit `addyosmani/agent-skills` synchronisieren lässt. Gute Neuerungen von dort übernehmen wir bewusst und gekürzt in dieses Plugin.
