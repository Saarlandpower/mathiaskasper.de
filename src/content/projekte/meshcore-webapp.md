---
title: MeshCore Webapp
summary: Browser-App für MeshCore-Companions per USB, Bluetooth oder WLAN – eine einzige HTML-Datei, kein Server.
category: meshcore
repo: https://github.com/SaarMesh-Bot/meshcore-webapp
live: https://saarmesh-bot.github.io/meshcore-webapp/
tech: [HTML, JavaScript, Web Serial, Web Bluetooth, PWA]
featured: true
order: 1
---

Die offizielle MeshCore-App ist ein Messenger. Die Webapp ist zusätzlich ein **Werkzeugkasten fürs Netz**:
Sie zeigt, was im Mesh tatsächlich passiert – rohe Pakete, Pfade, Signalwerte, entdeckte Kanäle und Regionen.

## Funktionen

- Chat mit Zustellbestätigung, @Erwähnungen und Benachrichtigungen pro Chat
- **Übersetzung** eingehender und eigener Nachrichten – lokal im Browser, ohne API-Schlüssel
- **Room-Server**: Anmeldung direkt im Chat, automatische Wiederanmeldung, verpasste Beiträge werden nachgeholt
- **Reichweite** gesendeter Nachrichten laut CoreScope: wie oft gehört und über wie viele Hops
- **Postausgang** für ohne Verbindung geschriebene Nachrichten, eigene Nachrichten mit einem Klick nochmal senden
- **Vorlagen** mit Platzhaltern für Name, Hops und SNR, etwa für eine schnelle Empfangsbestätigung
- Live-Traffic: jedes empfangene Paket mit Route, Hops und SNR
- Karte mit allen Knoten und Nachbar-Linien nach Signalqualität
- **Sichtlinie und Höhenprofil** zwischen zwei Punkten, mit Erdkrümmung und Fresnelzone – praktisch für die Standortsuche
- Kontakte sortierbar nach zuletzt gehört, Name, Typ, Pfad, SNR oder Entfernung
- Repeater-Verwaltung mit Terminal, Telemetrie mit Verlauf, Trace-Route
- **Für Betreiber mehrerer Repeater**: Akku-Warnung, automatische Abfrage, eine Einstellung auf mehreren Repeatern setzen,
  Einstellungen sichern, vergleichen und zurückschreiben
- Öffentliche Kanäle, die die App selbst im Funkverkehr entdeckt
- Oberfläche auf Deutsch, Englisch oder Französisch
- Als App installierbar, startet dann auch offline

Verbindung per USB (Web Serial), Bluetooth LE oder TCP/WLAN – für TCP braucht es eine kleine Bridge.
Kanäle und Kontakte lassen sich per QR-Code im Format der offiziellen App austauschen. Lizenz: MIT.
