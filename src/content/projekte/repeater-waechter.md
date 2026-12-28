---
title: SaarMesh Repeater-Wächter
summary: Android-App, die meldet, wenn ein SaarMesh-Repeater ausfällt oder sein Akku schwach wird – mit Widget für den Startbildschirm.
category: meshcore
repo: https://github.com/SaarMesh-de/saarmesh-repeater-waechter
tech: [Android]
order: 9
---

Für alle, die im SaarMesh einen Repeater betreiben oder betreuen. Die App liest nur öffentliche Daten von
[live.saarmesh.de](https://live.saarmesh.de), sendet nichts ins Mesh und ändert nichts an den Repeatern.

## Funktionen

- **Repeater-Liste** mit Suche, Filtern und „zuletzt gesehen vor …“, eigene Repeater per Stern markieren
- **Benachrichtigung** bei Ausfall und Rückkehr, Schwelle pro Repeater einstellbar
- **Akku**: Spannung, Verlauf, Trend und Warnung, passend zum Akku-Typ (Li-Ion, LiFePO4, Inhero MR2 oder eigene Schwellen)
- **Widget** mit Ampel für die eigenen Repeater
- Zeigt ohne Netz die zuletzt geladenen Daten

Ohne Konto, Werbung oder Tracking und ohne Google-Dienste, ab Android 8.0. Die APK gibt es bei den
[Releases](https://github.com/SaarMesh-de/saarmesh-repeater-waechter/releases/latest). Wer eigene Akkuwerte beisteuern
will, kann das mit [CoreScope Telemetry](/projekte/corescope-telemetry-ha/) aus Home Assistant tun. Lizenz: MIT.
