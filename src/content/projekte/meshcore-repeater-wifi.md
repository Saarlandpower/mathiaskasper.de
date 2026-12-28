---
title: MeshCore-Repeater mit WLAN
summary: Repeater-Firmware für den Heltec V4 mit WLAN – Kommandozeile übers Netzwerk, Telemetrie in Home Assistant und Updates ohne USB-Kabel.
category: meshcore
repo: https://github.com/SaarMesh-Bot/meshcore-repeater-wifi
tech: [C++, PlatformIO, ESP32-S3, MQTT]
role: fork
order: 7
---

Ein Fork der [MeshCore](https://github.com/meshcore-dev/MeshCore)-Repeater-Firmware (Basis: v1.19.0) für den
**Heltec V4**. Der Repeater funkt ganz normal im Mesh und hängt zusätzlich im WLAN. Fällt das WLAN aus, läuft er
unverändert weiter.

## Was dazukommt

- **TCP-Kommandozeile**: alle Befehle wie über USB, Anmeldung mit dem Admin-Passwort
- **Home Assistant per MQTT-Discovery**: Akku, Rauschpegel, Airtime, Paketzähler, Temperatur und mehr,
  dazu Buttons für Advert und Neustart
- **Nachbarliste** mit Name, SNR und „zuletzt gehört“ – und ein Ereignis, sobald ein neuer Repeater direkt gehört wird
- **Updates über WLAN** (ArduinoOTA)
- **Uhrzeit per NTP**

Fertige Images für Erstinstallation und Update liegen bei den
[Releases](https://github.com/SaarMesh-Bot/meshcore-repeater-wifi/releases), die Einrichtung steht in der
[Anleitung](https://github.com/SaarMesh-Bot/meshcore-repeater-wifi/blob/saarmesh-wifi-1.19/README-SAARMESH.md).

> Mit aktivem WLAN schläft der ESP32 nicht – für Solar- und Akkubetrieb ist die Firmware ungeeignet.
> Die TCP-Kommandozeile ist unverschlüsselt und gehört nur ins Heimnetz oder hinter ein VPN.
