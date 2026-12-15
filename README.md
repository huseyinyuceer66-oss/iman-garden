# Iman Garden – Web-Beta 12

Statische Web-App, basierend auf Version 11. Keine Installation oder Build-Schritte notwendig. Originaldatei unverändert.

## GitHub Pages
1. Ein neues Repository `iman-garden` erstellen. Bei GitHub Free: Public (Quellcode öffentlich).
2. ZIP entpacken und die sechs Web-Dateien aus dem Paket direkt ins Repository hochladen: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, .nojekyll. README und TESTS optional. Keine persönlichen Spielstanddateien hochladen.
3. Settings → Pages → Source: Deploy from a branch → main → /(root) → Save.
4. Die von GitHub angezeigte Website-Adresse öffnen. Bei unverändertem Kontonamen und Repository-Namen lautet die erwartete Adresse https://huseyinyuceer66-oss.github.io/iman-garden/ (noch nicht veröffentlicht/verifiziert).
5. Auf dem Handy testen. Browser-Menü → Zum Startbildschirm hinzufügen bzw. App installieren, falls angeboten.

Offizielle Anleitung: https://docs.github.com/de/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Technische Grenzen
- Offline-Cache und Web-App-Manifest implementiert, auf HTTPS noch nicht getestet. Externe Quran- und Gebetszeitenabrufe brauchen Internet.
- Lokale Speicherung bleibt im Browser; Backup/Import vorhanden. Kein Cloud-Konto. Keine persönlichen Spielstände veröffentlichen.
- Werbung ist ausschließlich simuliert; keine Einnahmen. Keine AdMob-Integration in dieser Web-Beta.
- Keine verifizierte Live-Prüfung der Quran- und Gebetszeiten-Schnittstellen. Religiöse Inhalte und Zeiten vor regulärer Veröffentlichung fachlich prüfen.
- Vor öffentlichem Start Impressum, Datenschutz, Quellen und Nutzungsrechte prüfen; keine Produktionsfreigabe.
- Tests siehe TESTS.txt: direkter HTML-Browsertest mit simuliertem Speicher; HTTP-Navigation war administrativ blockiert.
