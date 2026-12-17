---
name: oberflaeche
description: Regeln für die Oberfläche der Familien-Apps (Handy-PWA, Vanilla-JS, ohne Framework). Verwenden beim Bauen oder Ändern von Ansichten, Listen, Formularen, Kacheln oder Styles.
---

# Oberfläche

Kurzfassung von `frontend-ui-engineering` und `accessibility-engineering` (addyosmani/agent-skills).

## Rahmen

- Haus-App: `app/static/` (`index.html`, `app.js`, `styles.css`, `sw.js`), Hash-Routen `#/…`, **kein Framework, kein Build-Schritt**. Das bleibt so.
- Portal: `finanzen/portal/index.html` (eine Datei).
- Hauptgerät ist das **Handy** (Homescreen-App), oft einhändig, beim Kochen oder im Supermarkt.

## Regeln

- **Vorhandenes wiederverwenden**: Erst in `styles.css` und `app.js` nach passenden Klassen und Helfern suchen. Keine neuen Farben, Abstände oder Schriftgrößen erfinden.
- **Touch**: Tippflächen mindestens 44×44 px, wichtige Aktionen unten in Daumenreichweite.
- **Zustände**: Jede Ansicht hat Laden, Leer („Noch keine Rezepte – Link einfügen“) und Fehler mit Ausweg. Nie eine leere weiße Fläche.
- **Sofort-Rückmeldung**: Abhaken und Hinzufügen erscheinen sofort, der Server wird im Hintergrund aktualisiert. Bei einem Fehler zurückrollen und Hinweis zeigen.
- **Sicher rendern**: `textContent` bzw. `createElement` für Nutzer- und Fremddaten, kein `innerHTML` mit diesen Daten.
- **Zugänglich**: Echte `<button>`/`<label>`, Icons mit `aria-label`, Fokus sichtbar, Kontrast mindestens 4,5:1.
- **Texte**: Deutsch, echte Umlaute, kurz und freundlich, „du“.
- **Service Worker**: Bei geänderten statischen Dateien die Cache-Version in `sw.js` erhöhen, sonst sehen die Handys die alte Version.
- **Kein „KI-Look“**: keine Verlaufs-Kacheln, Emoji-Wüsten oder Schatten-Orgien. Ruhig und klar, wie die bestehenden Module.

## Prüfen

Im Browser-Fenster mit Handy-Größe (375×812) ansehen: Ansicht, Leerzustand, Fehlerzustand und einen Klickpfad. Konsole frei von Fehlern.

## Fertig, wenn

Die Ansicht funktioniert auf Handy-Breite in allen drei Zuständen, und die Konsole ist sauber. Wenn statische Dateien geändert wurden, ist die `sw.js`-Version erhöht.
