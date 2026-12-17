---
name: sicherheit
description: Sicherheitsregeln für die Familien-Apps (Anmeldung, Eingaben, Fremd-Abrufe, Geheimnisse, persönliche Daten). Verwenden bei Änderungen an Portal, Anmeldung, Routen ohne Login, Uploads, Imports von Webseiten oder Einstellungen mit Tokens.
---

# Sicherheit

Kurzfassung von `security-and-hardening` (addyosmani/agent-skills), zugeschnitten auf kleine Familien-Apps hinter einem Login-Proxy.

**Projektregeln zuerst lesen:** `docs/SICHERHEIT.md` im App-Repo (Vertrauensgrenzen, freie Pfade, wertvolle Daten). Diese Datei ist privat und gehört nicht in öffentliche Repos.

## Zuerst: Was kann schiefgehen?

Vor der Änderung kurz beantworten: Wer kann diese Route erreichen (mit/ohne Login)? Welche Eingabe kommt von außen? Was ist das Schlimmste bei Missbrauch: Daten der Familie lesen, ändern oder löschen?

## Immer

- **Fail closed**: Fällt die Anmeldeprüfung aus, wird gesperrt, nie durchgelassen.
- **Freie Pfade bleiben minimal**: nur die in `docs/SICHERHEIT.md` genannten. Jeder neue braucht Begründung, OK und einen Test.
- **Pfad-Tricks abweisen**: `..`, `%2e`, `%2f`, `%5c`, `\`, doppelt kodiert → 400.
- **CSRF**: Schreibende Aufrufe brauchen das im Projekt vereinbarte Merkmal (Header).
- **SQL nur mit Platzhaltern** (`?`), nie per f-String.
- **Ausgaben escapen**: Im Frontend `textContent` statt `innerHTML` für Nutzer- und Fremddaten (Rezepttitel aus Importen!).
- **Fremd-Abrufe (SSRF)**: Beim Rezept-Import per Link nur `http/https`. Keine Ziele im lokalen Netz (127.0.0.1, 10.x, 192.168.x, 172.16–31.x, `localhost`, `.local`), mit Timeout und Größenlimit.
- **Geheimnisse** (Tokens, Secrets des Login-Dienstes, `.env`) nie ins Repo, nie in Logs, nie in Antworten. Tokens mit `secrets.token_urlsafe`, Vergleich mit `hmac.compare_digest`.

## Erst fragen

- Neue Route ohne Login, Änderungen an Weiterleitung, Login-Konfiguration, Startskript oder Container-Konfiguration
- Neue Abhängigkeit (Paket): Nutzen, Pflegezustand, Größe prüfen
- Alles, was `data/` auf dem NAS verändert

## Nie

- Anmeldung abschalten oder umgehen, auch nicht „nur zum Testen“ auf dem NAS
- Den Anmelde-Cookie an die Haus-App weiterreichen
- Persönliche Daten (Namen, Adresse, IBAN, Vertragsnummern) in Web-Suchen, Fremd-Abrufe, Commits oder Testdaten

## Fertig, wenn

Für jede neue Angriffsfläche gibt es einen Test, besonders für „ohne Login → 401/302“ und „Pfad-Trick → 400“. Bei Änderungen an Anmeldung, Weiterleitung oder Container-Konfiguration hat der `security-auditor` geprüft.
