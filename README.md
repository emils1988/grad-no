# Grad no!

**Die Abfahrtsanzeige für den Schreibtisch**, damit du den Zug (oder Bus) grad no derwischst.

Eine kleine Abfahrtstafel für Bahn und Bus in Österreich: ein **ESP32 mit 2,8"-Touchdisplay**
(„Cheap Yellow Display“, ca. 15 €) holt die Abfahrten direkt aus der ÖBB-Fahrplanauskunft *Scotty*
oder von den Wiener Linien, mit Echtzeit-Verspätungen und Ausfällen. Kein Server, kein Home Assistant, keine App nötig:
anstecken, WLAN einrichten, Haltestelle im Browser suchen, fertig.

<p align="center">
  <img src="docs/foto.jpg" alt="Grad no! zeigt die Abfahrten von Villach Hbf mit Verspätungen" width="640">
</p>

<p align="center">
  <img src="docs/demo.gif" alt="Umschalten zwischen Haltestellen per Tippen" width="440"><br>
  <sub>Umschalten zwischen den Haltestellen per Tippen · <a href="docs/demo.mp4">Video in voller Qualität</a></sub>
</p>

> **Ohne Hardware, in Home Assistant:** Die gleiche Abfahrtstafel gibt es auch als Integration mit Lovelace-Karte,
> installierbar über HACS: **[Grad no! für Home Assistant](https://github.com/emils1988/grad-no-homeassistant)**.

> **Hinweis:** Privates Bastelprojekt, **nicht von den ÖBB oder den Wiener Linien** und nicht mit ihnen verbunden.
> Es nutzt öffentlich erreichbare, aber nicht offiziell dokumentierte Schnittstellen von ÖBB Scotty und ÖBB Live
> (Wagenreihung). Die können sich jederzeit ändern. Bitte sparsam abfragen (Standard: alle 60 s, mindestens 20 s).

## Funktionen

- Bis zu **8 Haltestellen** (Bahnhof oder Bushaltestelle), umschalten durch Tippen oder **automatisch** (Standard alle 2 Minuten)
- Datenquellen: **ÖBB Scotty** (ganz Österreich inkl. Postbus, Wiener Linien, Graz Linien …) oder **Wiener Linien** direkt (Echtzeit)
- Pro Haltestelle: Filter **Zug / Bus**, **Richtung**, **über Haltestelle** (z.B. alle Züge über Wien Meidling, egal wohin sie fahren), **Linien** (kombinierbar), **Gehzeit**, **Vorschau** (wie weit in die Zukunft, Standard 60 min) und **Farbschema** (Standard, ÖBB-Blau, Wiener Linien oder eigene Farben)
- Dieselbe Haltestelle kann mehrfach mit unterschiedlichen Filtern angelegt werden (z.B. einmal Züge, einmal Bus 11)
- Anzeige: 8 Abfahrten mit Zeit, Verspätung, Linie, Ziel, Gleis/Steig, Countdown in Minuten, Ausfälle
- **Wagenreihung**: Doppeltipp auf einen ÖBB-Fernverkehrszug zeigt Wagen, Klassen, Zugteile, Speisewagen, Rad-/Rollstuhlplätze und Auslastung
- **Weboberfläche** unter `http://grad-no.local` mit Haltestellensuche, Einstellungen und Live-Vorschau
- **Firmware-Update im Browser** (OTA), passwortgeschützt
- WLAN-Einrichtung über einen Hotspot, Nachtmodus (dimmen oder aus)
- Auch als **[Home-Assistant-Integration](https://github.com/emils1988/grad-no-homeassistant)** (HACS) mit Sensoren und Abfahrtstafel-Karte, ganz ohne Display

## Was du brauchst

| Teil | Hinweis | ca. Preis |
|---|---|---|
| ESP32-2432S028R („Cheap Yellow Display“, 2,8", 320×240, resistiver Touch) | z.B. Amazon: [einzeln](https://link.amazon/B01ojlv62)\* oder [im Set](https://link.amazon/B0dKI31nA)\*, auch AliExpress; Standardvariante mit **einer** Micro-USB-Buchse (siehe Fehlersuche für andere) | 12–18 € |
| USB-Kabel mit Datenleitungen | liegt dem Display meist bei; reine Ladekabel funktionieren nicht. Für das [Gehäuse](gehaeuse/) zusätzlich eine USB-C-Verlängerung (Stecker → Buchse, 0,5 m): [einzeln](https://link.amazon/B00Mi6oz0)\* oder [im Set](https://link.amazon/B08dYbdqL)\* | – |
| USB-Netzteil 5 V / 1 A | | – |
| Gehäuse (optional) | eigene Halterung „Haltestellen-Mast“ zum 3D-Drucken, siehe [gehaeuse/](gehaeuse/) | – |

<sub>* Affiliate-Links (Werbung): Als Amazon-Partner verdiene ich an qualifizierten Verkäufen. Für dich ändert sich am Preis nichts, du unterstützt damit das Projekt.</sub>

Löten ist nicht nötig.

### Gehäuse zum Drucken

<a href="gehaeuse/"><img src="gehaeuse/foto.jpg" alt="Grad no! in der Halterung Haltestellen-Mast" width="260" align="right"></a>

Im Ordner [`gehaeuse/`](gehaeuse/) liegt eine Halterung im Stil eines Haltestellen-Masts: Das Display hängt wie ein
Haltestellenschild am Mast, das USB-Kabel läuft unsichtbar durch den Mast in den Sockel, die Buchse sitzt seitlich im Sockel.
Alle Teile drucken ohne Stützmaterial, das „H“ geht auch zweifarbig. STL-Dateien, Zubehörliste und Anleitung
stehen im [Gehäuse-README](gehaeuse/README.md), die Maße lassen sich in OpenSCAD anpassen.

<br clear="right">

## Installation

### Variante 1: Im Browser flashen (am einfachsten)

1. Display per USB an den Computer anschließen.
2. In **Chrome oder Edge** die Installationsseite öffnen: **https://emils1988.github.io/grad-no/**
3. *Installieren* klicken, den Anschluss wählen (Name enthält meist „usbserial“ oder „CH340“), bestätigen.

Klappt die Verbindung nicht: BOOT-Taste gedrückt halten, kurz RST drücken, BOOT loslassen und nochmal versuchen.
Windows braucht eventuell den [CH340-Treiber](https://www.wch-ic.com/downloads/CH341SER_EXE.html).

### Variante 2: Fertige Datei manuell flashen

Unter [Releases](../../releases) liegt `grad-no-komplett-<version>.bin`. Diese mit
[esptool-js](https://espressif.github.io/esptool-js/) auf Adresse **0x0** flashen
(vorher einmal *Erase Flash*).

### Variante 3: Selbst bauen (PlatformIO)

```bash
git clone https://github.com/emils1988/grad-no.git
cd grad-no
pio run -t upload      # bauen und per USB flashen
pio device monitor     # serielle Ausgabe (115200 Baud)
```

## Einrichtung

1. Das Display zeigt **„WLAN einrichten“**. Mit dem Handy ins WLAN **GradNo-Setup** (Passwort `gradno123`).
2. Die Setup-Seite öffnet sich automatisch (sonst `http://192.168.4.1`): eigenes WLAN wählen, Passwort eingeben.
   Optional gleich ein Passwort für die Weboberfläche vergeben.
3. Im Browser **`http://grad-no.local`** öffnen (oder die IP, die am Display steht).
   Anmeldung: Benutzer **`admin`**, Passwort **`gradno`** (oder das selbst vergebene). **Bitte gleich ändern.**
4. Unter *Haltestellen* suchen, hinzufügen, Filter einstellen, **Speichern**.

## Bedienung am Gerät

| Aktion | Wirkung |
|---|---|
| rechts tippen | nächste Haltestelle |
| links tippen | vorige Haltestelle |
| Doppeltipp auf einen Zug | Wagenreihung (ÖBB-Fernverkehr: RJ, RJX, IC, EC, NJ …); Tippen schließt sie |
| 1,2 s gedrückt halten | Info (IP-Adresse, WLAN, Version) |
| BOOT-Taste kurz / lang | nächste Haltestelle / Info |

## Updates

In der Weboberfläche unter *System → Firmware-Update* die Datei `firmware-<version>-ota.bin`
aus den [Releases](../../releases) hochladen (oder selbst gebaut: `.pio/build/cyd/firmware.bin`).
Die Einstellungen bleiben dabei erhalten.

## Fehlersuche

| Problem | Lösung |
|---|---|
| Display weiß, negativ oder falsche Farben | In der Weboberfläche „Farben invertieren“. Bei CYD-Varianten mit 2 USB-Buchsen in `platformio.ini` `-DILI9341_2_DRIVER=1` durch `-DST7789_DRIVER=1` oder `-DILI9341_DRIVER=1` ersetzen |
| Touch links/rechts vertauscht | „Touch vertauscht“ aktivieren; Kalibrierung über `TOUCH_*` in `src/display.cpp` |
| Keine Abfahrten, Fehlermeldung | *System → Debug: Rohdaten* zeigt die letzte Anfrage und die Antwort, beim Melden eines Fehlers bitte mitschicken |
| Roter Punkt neben der Uhr | Die letzte Abfrage ist fehlgeschlagen, es werden die zuletzt geladenen Abfahrten gezeigt |
| Wiener-Linien-Haltestelle nicht gefunden | Ohne „Wien“ suchen, z.B. „Hauptbahnhof“ oder „Praterstern“ |
| Abfahrt doppelt oder falsche Haltestelle | Statt der Sammelhaltestelle (z.B. „Spittal/Drau“) den genauen Haltepunkt wählen (z.B. „Spittal/Drau-Millstätter See Bahnhof“) |
| `grad-no.local` geht nicht | IP-Adresse verwenden (am Display lange drücken) |
| Anderes WLAN | *System → WLAN zurücksetzen*, danach startet der Setup-Hotspot |
| Passwort vergessen | Mit esptool-js *Erase Flash* und neu flashen |

## Aufbau des Codes

| Datei | Inhalt |
|---|---|
| `src/hafas.cpp` | Datenquellen: Scotty (`stboard.exe`, `ajax-getstop.exe`), Wiener Linien (OGD-Monitor, Haltestellenliste), Wagenreihung (ÖBB Live) |
| `src/display.cpp` | Darstellung (TFT_eSPI), Touch (XPT2046), Hintergrundbeleuchtung |
| `src/web.cpp`, `src/webpage.h` | Webserver, JSON-API, OTA-Upload, Weboberfläche |
| `src/main.cpp` | WLAN, Zeit, Abruf-Task, Bedienung, Nachtmodus |
| `src/config.*` | Einstellungen (im NVS-Flash gespeichert) |
| `web/` | Installationsseite für GitHub Pages (ESP Web Tools) |
| `test/` | Tests der Datenauswertung am PC (laufen bei jedem Build auf GitHub mit) |

JSON-API (Basic Auth): `GET/POST /api/config`, `GET /api/search?p=<0 Scotty|1 Wiener Linien>&q=`, `GET /api/board?i=`,
`GET /api/formation?i=&row=`, `POST /api/show?i=`, `POST /api/refresh`, `GET /api/status`, `GET /api/raw`, `POST /update`.

Änderungen je Version: [CHANGELOG.md](CHANGELOG.md).

## Mitmachen

Ideen, Fehlerberichte und Pull Requests sind willkommen, siehe [CONTRIBUTING.md](CONTRIBUTING.md).
Besonders gesucht: Tests mit anderen Display-Varianten, Gehäuse-Designs, weitere Verkehrsverbünde.

## Lizenz und Danksagung

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).

Verwendete Bibliotheken: [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) (Bodmer),
[XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen) (Paul Stoffregen),
[WiFiManager](https://github.com/tzapu/WiFiManager) (tzapu),
[ArduinoJson](https://arduinojson.org) (Benoît Blanchon),
[ESP Web Tools](https://esphome.github.io/esp-web-tools/) (ESPHome). Es gelten deren jeweilige Lizenzen.
Fahrplandaten: ÖBB Scotty, Wagenreihung: ÖBB Live.
Echtzeitdaten der Wiener Linien: Datenquelle Stadt Wien – [data.wien.gv.at](https://data.wien.gv.at), Lizenz CC BY 4.0.
