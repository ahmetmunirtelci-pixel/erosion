# Erosion

Erosion ist ein persönliches digitales Journal als Web-App: ein Bücherregal aus Stahlbüchern, in jedem Buch datierte Einträge. Läuft im Browser auf Laptop und iPhone, auch offline und vom Home-Bildschirm.

## Sicherheit

- **Dieses Repository enthält nur den App-Code, keine Einträge.**
- Alle Bücher und Einträge werden **auf dem Gerät** mit dem Passwort verschlüsselt: AES-GCM 256, Schlüssel per PBKDF2-SHA256 mit 600 000 Durchläufen und zufälligem Salt.
- Das Passwort wird nirgends gespeichert. Ohne Passwort lassen sich die Daten nicht entschlüsseln, auch nicht vom Entwickler oder von GitHub.
- Die Synchronisierung legt nur die **verschlüsselte** Datei `journal.enc.json` in einem **privaten** Repository ab (`erosion-data`). Die App verweigert öffentliche Repositories.
- Der GitHub-Token wird ebenfalls verschlüsselt auf dem Gerät gespeichert. Er sollte nur Zugriff auf `erosion-data` mit „Contents: Read and write“ haben.
- Nach 5 Minuten im Hintergrund sperrt sich die App automatisch.

## Dateien

| Datei | Aufgabe |
|---|---|
| `index.html` | Die komplette App |
| `sw.js` | Service Worker für den Offline-Modus |
| `manifest.webmanifest` | Name und Icon für den Home-Bildschirm |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.ico`, `favicon-32.png` | App-Icon und Favicon (Mauerwerk-Foto) |
