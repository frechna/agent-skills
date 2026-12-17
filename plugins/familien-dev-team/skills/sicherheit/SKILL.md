---
name: sicherheit
description: Sicherheitsregeln für die Familien-Apps (Anmeldung, Eingaben, Fremd-Abrufe, Geheimnisse, persönliche Daten). Verwenden bei Änderungen an Portal, Anmeldung, Routen ohne Login, Uploads, Imports von Webseiten oder Einstellungen mit Tokens.
---

# Sicherheit

Kurzfassung von `security-and-hardening` (addyosmani/agent-skills), zugeschnitten auf Portal + Haus-App.

## Zuerst: Was kann schiefgehen?

Vor der Änderung kurz beantworten: Wer kann diese Route erreichen (mit/ohne Login)? Welche Eingabe kommt von außen? Was ist das Schlimmste bei Missbrauch: Daten der Familie lesen, ändern oder löschen?

## Immer

- **Fail closed**: Das Portal (`server.py`) leitet `/haus/…` **erst nach** der Authelia-Prüfung weiter. Ist Authelia nicht erreichbar, wird gesperrt, nie durchgelassen.
- **Freie Pfade bleiben minimal**: ohne Login nur `kalender/muell.ics?token=…`, `manifest.webmanifest`, `static/icons/`. Jeder neue freie Pfad braucht eine Begründung und einen Test in `tests/test_portal.py`.
- **Pfad-Tricks abweisen**: `..`, `%2e`, `%2f`, `%5c`, `\` liefern 400.
- **Schreibende Aufrufe** brauchen den Header `X-FF: 1` (CSRF-Schutz).
- **SQL nur mit Platzhaltern** (`?`), nie per f-String.
- **Ausgaben escapen**: Im Frontend `textContent` statt `innerHTML` für Nutzer- und Fremddaten (Rezepttitel aus Importen!).
- **Fremd-Abrufe (SSRF)**: Beim Rezept-Import per Link nur `http/https`. Keine Ziele im lokalen Netz (127.0.0.1, 10.x, 192.168.x, 172.16–31.x, `localhost`, `.local`), mit Timeout und Größenlimit.
- **Geheimnisse** (ntfy-Token, Kalender-Token, Authelia-Secrets, `.env`) nie ins Repo, nie in Logs, nie in Antworten. Tokens mit `secrets.token_urlsafe`, Vergleich mit `hmac.compare_digest`.

## Erst fragen

- Neue Route ohne Login, neue Weiterleitung im Portal, Änderungen an `authelia.yml`, `start.sh` oder `compose.yml`
- Neue Abhängigkeit (Paket): Nutzen, Pflegezustand, Größe prüfen
- Alles, was `data/` auf dem NAS verändert

## Nie

- Anmeldung abschalten oder umgehen, auch nicht „nur zum Testen“ auf dem NAS
- Den Anmelde-Cookie an die Haus-App weiterreichen
- Persönliche Daten (Namen, Adresse, IBAN, Vertragsnummern) in Web-Suchen, Fremd-Abrufe, Commits oder Testdaten

## Fertig, wenn

Für jede neue Angriffsfläche gibt es einen Test, besonders für „ohne Login → 401/302“ und „Pfad-Trick → 400“. Bei Änderungen an Portal, Anmeldung oder compose hat der `security-auditor` geprüft.
