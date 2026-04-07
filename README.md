# Zahntechnik Fertigungsplaner - Lokale Installation

Diese App wurde mit React, Vite und Tailwind CSS entwickelt. Um sie auf deinem eigenen Computer auszuführen, folge diesen Schritten:

## Voraussetzungen

Du musst **Node.js** (Version 18 oder höher) auf deinem System installiert haben. Du kannst es hier herunterladen: [nodejs.org](https://nodejs.org/)

## Installation & Start

1. **Abhängigkeiten installieren:**
   Öffne ein Terminal im Projektordner und führe folgenden Befehl aus:
   ```bash
   npm install
   ```

2. **Entwicklungsserver starten:**
   Starte die App mit:
   ```bash
   npm run dev
   ```

3. **App im Browser öffnen:**
   Nach dem Start wird im Terminal eine URL angezeigt (standardmäßig `http://localhost:3000`). Öffne diese Adresse in deinem Webbrowser.

## Warum sehe ich eine weiße Seite, wenn ich die index.html direkt öffne?

Moderne Web-Frameworks wie React nutzen JavaScript-Module und benötigen einen Web-Server, um Sicherheitsrichtlinien (CORS) einzuhalten und Dateipfade korrekt aufzulösen. Das direkte Öffnen der HTML-Datei vom Dateisystem (`file://`) wird von Browsern aus Sicherheitsgründen blockiert.

## Produktion (Build)

Wenn du die App für die Veröffentlichung vorbereiten möchtest, nutze:
```bash
npm run build
```
Die fertigen Dateien liegen dann im Ordner `dist/`.
