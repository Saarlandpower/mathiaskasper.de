---
title: Sticker-Tracker 3. Liga
summary: App für das Panini-Album der 3. Liga – Sticker mit der Kamera erfassen, Fehlende und Doppelte im Blick, Tauschen per QR-Code.
category: tools
repo: https://github.com/Saarlandpower/3liga-sticker-tracker
live: https://saarlandpower.github.io/3liga-sticker-tracker/
tech: [Kotlin, Jetpack Compose, ML Kit, PWA]
order: 32
---

Welche der 423 Sticker der Saison 2026/27 fehlen noch, welche sind doppelt? Es gibt eine native Android-App und eine
[Web-App](https://saarlandpower.github.io/3liga-sticker-tracker/), die auch auf dem iPhone läuft.

## Funktionen

- **Scannen**: Die Kamera liest die Nummer auf der Rückseite. Gezählt wird erst, wenn mehrere Bilder dasselbe ergeben.
- **Album** mit farbigen Kacheln für fehlend, vorhanden und doppelt, Fortschritt pro Verein und Kategorie
- **Tauschen**: Liste als Text teilen oder QR-Code scannen – die App zeigt sofort die passenden Tauschpaare
- **Sicherung** als JSON, übertragbar zwischen Android- und Web-App
- Farbschema in Blau-Schwarz-Gelb, passend zum 1. FC Saarbrücken

Kein Login; der Bestand bleibt auf dem Gerät. Die Android-App liegt als APK bei den
[Releases](https://github.com/Saarlandpower/3liga-sticker-tracker/releases).

> Inoffizielle Fan-App ohne Verbindung zu Panini, dem DFB oder den Vereinen.
