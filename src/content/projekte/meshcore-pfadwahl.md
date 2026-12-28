---
title: MeshCore-Pfadwahl (Testfirmware)
summary: Experimentelle Companion-Firmware, die für Direktnachrichten den besseren statt des erstbesten Wegs wählt – kompatibel zum normalen MeshCore-Netz.
category: meshcore
repo: https://github.com/SaarMesh-Bot/MeshCore/tree/feature/saarmesh-routing
tech: [C++, PlatformIO, LoRa]
role: fork
order: 8
---

Kommt eine geflutete Direktnachricht an, meldet MeshCore bisher den Weg der **ersten** Kopie zurück. Eine Auswertung von
14 Tagen SaarMesh-Daten mit 27 Observern zeigt: In rund 54 % der Fälle trifft später noch eine Kopie ein, deren letzter
Hop mindestens 5 dB besser ist.

## Was die Testfirmware anders macht

- **Pfadwahl nach Qualität**: 1,5 Sekunden lang Kopien sammeln, dann den Weg mit den wenigsten Hops zurückmelden –
  ein schwacher letzter Hop gibt Punktabzug
- **Kürzeren Weg behalten**: ein späterer, längerer Pfad derselben Nachricht überschreibt ihn nicht mehr
- **Bestätigung per Flood**, wenn dieselbe Nachricht erneut direkt ankommt – der gespeicherte Rückweg taugt dann offenbar nicht
- **Längere Wartezeiten**, bevor eine Nachricht als nicht zugestellt gilt

Die Firmware spricht dasselbe Protokoll und läuft mit allen anderen Knoten zusammen. Die Wirkung wird im SaarMesh über
[CoreScope](/projekte/corescope/) gemessen.

> Testversion, bisher nur kurz auf echter Hardware erprobt und nicht von den MeshCore-Maintainern geprüft. Images für
> Heltec V3 und V4, Heltec Mesh Node T1 und Wio Tracker L1 gibt es bei den
> [Releases](https://github.com/SaarMesh-Bot/MeshCore/releases).
