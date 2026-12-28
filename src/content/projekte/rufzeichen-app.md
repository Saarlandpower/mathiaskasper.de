---
title: Rufzeichen-App
summary: Android-App für Funkamateure – Rufzeichensuche bei der BNetzA, Offline-Analyse, Funkwetter und Locator-Werkzeuge. Im Google Play Store.
category: tools
repo: https://github.com/SaarMesh-Bot/rufzeichen-app
tech: [Kotlin, Jetpack Compose]
order: 31
---

Native Android-App mit Material 3, erhältlich im [Google Play Store](https://play.google.com/store/apps/details?id=de.hamlookup.rufzeichen).

## Funktionen

- **Rufzeichensuche** in der öffentlichen Liste der Bundesnetzagentur, optional international über HamQTH,
  mit Wildcard `*`, Favoriten, Verlauf und Cache
- **Offline-Analyse**: Präfix, geschätzte deutsche Klasse und Land
- **Funkwetter**: Bandbedingungen, Sonnen- und Magnetfeld-Indizes, Kp-Verlauf und Grayline
- **Locator-Werkzeuge**: Locator ↔ Koordinaten, Entfernung und Peilung von A nach B, Kompass zum Ziel
- **Relaissuche** in der Nähe per Absprung zu repeatermap.de

### Neu in Version 1.19

- **DX-Cluster** mit den Spots der letzten 30 Minuten, filterbar nach Band, Betriebsart und Kontinent
- **Funkwetter-Widget** für den Startbildschirm
- Offline-Analyse kennt alle 340 DXCC-Gebiete

Version 1.19 liegt bei den [GitHub-Releases](https://github.com/SaarMesh-Bot/rufzeichen-app/releases); im Play Store ist
derzeit noch 1.18.

Die BNetzA bietet keine offizielle API; die App fragt die öffentliche Suchmaske ab und fällt bei Änderungen
der Website auf Cache und Offline-Analyse zurück.
