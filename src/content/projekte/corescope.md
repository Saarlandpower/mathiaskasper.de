---
title: CoreScope
summary: MeshCore-Analyzer mit Live-Paketansicht, VCR-Replay und Kanal-Entschlüsselung – ich trage Fixes und Features bei.
category: meshcore
repo: https://github.com/Kpa-clawbot/CoreScope
live: https://live.saarmesh.de
tech: [Go, JavaScript, Docker]
role: mitarbeit
order: 3
---

CoreScope ist ein Open-Source-Analyzer für MeshCore-Netze. Für SaarMesh betreibe ich eine Instanz auf
[live.saarmesh.de](https://live.saarmesh.de) und schicke Verbesserungen über den Account
[SaarMesh-Bot](https://github.com/SaarMesh-Bot/CoreScope) ans Upstream-Projekt zurück.

Zwölf Pull Requests sind bisher übernommen (Stand Dezember 2026), zum Beispiel:

- [#2413](https://github.com/Kpa-clawbot/CoreScope/pull/2413): abgelehnte MQTT-Abos erkennen und erneut versuchen
- [#2366](https://github.com/Kpa-clawbot/CoreScope/pull/2366): Kanäle und Regionen aus einem Katalog, aber nur mit Beleg im Funkverkehr
- [#2192](https://github.com/Kpa-clawbot/CoreScope/pull/2192): Kanalfilter wirkt auch auf live eintreffende Pakete
- [#1909](https://github.com/Kpa-clawbot/CoreScope/pull/1909): Fehler bei der Schema-Erkennung melden statt falsch zwischenspeichern
