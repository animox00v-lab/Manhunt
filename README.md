# Revierjagd

Spielbare Vorschau für Manhunt und Eisfangen.

## Was geht und was nicht
**Geht:** Profil mit Foto und Name, Spiel hosten mit Einstellungen, 6-stelliger Code, QR-Code anzeigen und scannen, Lobby, Spiel-Overlay, beide Modi, Drohne, Frostschutz, Verstecke, echtes GPS (du gegen Bots), installierbar.

**Geht noch nicht:**
- Freunde in derselben Runde. Dafür fehlt der Server. Wer deinen Code eingibt, landet in einer Beispiel-Runde mit Bots.
- Google Maps. Die Karte ist ein Platzhalter.
- GPS bei ausgeschaltetem Display. Der Bildschirm muss an bleiben.

## Auf GitHub Pages stellen
1. Neues Repository anlegen. Mit GitHub Free muss es **öffentlich** sein. Jeder mit dem Link kann die Seite öffnen.
2. Diese 5 Dateien in die oberste Ebene hochladen: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Der Rest ist Quellcode.
3. Settings → Pages → „Deploy from a branch“ → `main`, `/ (root)` → Save.
4. Den Link in Chrome öffnen, Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

## GPS ausprobieren
Spiel hosten → unten „Mit echtem GPS laufen“ anhaken → draußen starten. Dein Startpunkt ist die Mitte des Spielfelds.

## Entwickeln (am Computer)
    npm install
    npm test          # Regeln, Lasttest mit 100 Bots
    npm run build     # baut index.html neu
    npm i -D playwright && npx playwright install chromium && npm run e2e

`src/` Spielregeln (server-tauglich), `web/` Oberfläche, `test/` Tests.

## Nächste Schritte
1. Server: `src/game.ts` und `src/lobby.ts` in ein Cloudflare Durable Object. Handy sendet `join, fix, claim, answer, judge, frost, drone, stop`, Server antwortet mit `lobby` und `viewFor()`.
2. Google Maps einbauen (Konto mit Zahlungsmittel nötig, siehe Spezifikation).
3. Android-APK für GPS im Hintergrund.

Enthält jsQR (Apache-2.0) und qrcode-generator (MIT).
