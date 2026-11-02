# VdMot Controller – ESP32-Firmware (software_esp32)

Stand: 2. November 2026

## Überblick

`software_esp32` ist die Netzwerk- und Bedien-Firmware des VdMot Controllers, Stand Version 1.4.12. Sie läuft auf einem WT32-ETH01 (ESP32, 240 MHz, Arduino-Framework) und arbeitet ohne Cloud.

Die Firmware steuert die Ventile nicht selbst. Motoren und Sensoren hängen am STM32 (BlackPill), den der ESP32 per UART anspricht. Der ESP32 stellt Web-UI, JSON-HTTP-Schnittstelle und MQTT bereit, speichert die Konfiguration im NVS und führt optional die PI-Regelung pro Ventil aus. Er setzt mindestens STM32-Firmware 1.4.0 voraus (`minFirmwareSTMRequired`).

## Projektstruktur

Der Code liegt in `src/` und `include/`, die Web-Oberfläche wird aus getrennten Quellen erzeugt.

| Pfad | Inhalt |
| --- | --- |
| `src/`, `include/` | Firmware-Module, je `.cpp` und `.h` |
| `src/tfs_data.c` | Generiert: gepackte Web-UI, in die Firmware einkompiliert |
| `include/WT32UpdateWebpage.h` | Generiert: OTA-Seite der ESP32-Firmware |
| `web_pages_source/h/` | Quellen der Web-UI (`index.html`, `stmupdate.html`, Icons) |
| `web_pages_source/zz.sh`, `mktfs.exe` | Packt die Web-UI nach `web_pages/` und `src/tfs_data.c` |
| `web_pages/` | Generiert: gzip-Dateien als Zwischenstufe |
| `WebUpdateEsp/` | Angepasste Kopie von ElegantOTA, Oberfläche in Vue 2 unter `ui/src/` |
| `media/` | Screenshots der Oberfläche |
| `boot_app0.bin`, `bootloader_dio_40m.bin`, `partitions.bin`, `ESP32_firmware_test_Boot0.bin` | Fertige Binärdateien zum Flashen |
| `ChangeLog.md` | Änderungshistorie der ESP32-Firmware |
| `test/` | Nur die PlatformIO-README, keine Tests |

## Build und Flashen

Gebaut wird mit PlatformIO aus `software_esp32/`. Es gibt zwei Umgebungen und kein `default_envs`, ohne `-e` entstehen also beide.

```bash
pio run -e wt32-eth01_dev
pio run -e wt32-eth01_release
pio run -e wt32-eth01_dev -t upload --upload-port <port>
```

| Umgebung | Version | Zusätzliche Flags |
| --- | --- | --- |
| `wt32-eth01_dev` | `1.4.12_Dev` | `FIRMWARE_BUILD`, `OTADebug`, `EnvDevelop` |
| `wt32-eth01_release` | `1.4.12` | keine |

Beide setzen `-O2`, `USE_LittleFS`, `DYNAMIC_JSON_DOCUMENT_SIZE=4096` und `minSTMRequired`. Auskommentiert stehen in der Dev-Umgebung `netDebug`, `netDebugWIFI`, `AppDebug`, `netUseMDNS`, `EnvDevelop_Level1`, `useRS485` und `useCAN`.

**Abhängigkeiten:** Plattform `espressif32@6.1.0`, ArduinoJson 6, Syslog, PubSubClient, TaskManagerIO, AsyncWebServer_WT32_ETH01, AsyncTCP, CRC32 und ESP-Mail-Client.

**Flashen per Kabel:** Die Datei `platformio.ini` legt `COM4` fest, der Upload braucht Jumper X22 und einen USB-UART-Adapter. Im Betrieb läuft das Update über die OTA-Seite.

Tests gibt es nicht. Prüfen bedeutet: beide Umgebungen bauen und auf der Hardware testen.

Ein frischer Build kompiliert, scheitert aber an der Größenprüfung. Der Grund steht in den Auffälligkeiten unter Build, die Abhilfe für lokale Builds in der [Entwickleranleitung](entwickleranleitung.md).

## Architektur

Die Firmware besteht aus globalen Singletons, die ein kooperativer Scheduler (`taskManager`) in `loop()` aufruft. `loop()` selbst macht nichts anderes als `taskManager.runLoop()`.

```mermaid
flowchart TD
    Browser["Browser<br/>Web-UI, JSON-Clients"]
    Broker["MQTT-Broker<br/>auch für Home Assistant"]
    Extern["Externe Dienste<br/>Pushover, E-Mail-Server"]

    subgraph ESP32["ESP32-Firmware"]
        Server["ServerServices, Web<br/>HTTP-Routen und /cmd, JSON-Antworten"]
        Mqtt["Mqtt<br/>Topics, Publish, Empfang, Discovery"]
        Messenger["Messenger<br/>Meldungen per Pushover und E-Mail"]
        Config["VdmConfig<br/>Einstellungen im RAM, gespeichert im NVS"]
        Pi["PiControl[12]<br/>Temperaturregelung, setzt Sollpositionen"]
        Services["Services<br/>Startphasen, Prüfungen, geordneter Neustart"]
        Task["VdmTask, VdmNet, VdmSystem<br/>Scheduler, Netz, NTP, Zeit, Dateien"]
        App["StmApp, Queue<br/>UART-Verkehr, Abbild von Ventilen und Sensoren"]
        Flash["Stm32, StmOta<br/>Flasht den STM32, übernimmt dann die UART"]
    end

    STM["STM32 (BlackPill)<br/>Motoren, Strom und Gegen-EMK, 1-Wire, EEPROM"]
    HW["Ventile, DS18B20- und DS2438-Sensoren"]

    Browser <-->|"HTTP, Port 80"| Server
    Broker <-->|MQTT| Mqtt
    Messenger -->|"HTTPS, SMTP"| Extern
    Server --> Config
    Server --> App
    Mqtt --> Pi
    Mqtt --> App
    Pi --> App
    App <-->|"UART 115200 8N1"| STM
    Flash -->|"UART 115200 8E1"| STM
    STM <--> HW
```

HTTP und MQTT setzen Sollwerte entweder direkt in `StmApp` oder über den PI-Regler, und `StmApp` gibt sie an den STM32 weiter. Nur beim Update übernimmt `Stm32` die UART.

### Startablauf

1. `setup()` deaktiviert die Watchdogs, startet die Debug-UART und initialisiert die Pins zum STM32. Nach einem Neustart ohne Power-on setzt es den STM32 zurück.
2. `VdmConfig.init()` setzt Vorgaben und liest das NVS. `checkToResetCfg()` prüft Pin IO2 auf den Werksreset.
3. `VdmNet.init()` bindet das Dateisystem ein, `VdmTask.init()` startet WLAN-Scan und Netzprüfung.
4. `checkNet` baut alle 2 s das Netz auf. Sobald der Webserver läuft, startet es Syslog und die Services und beendet sich selbst.
5. Nach 1 s: Zeit holen und Parameter vom STM32 anfordern (`runOnce`).
6. Nach 10 s: STM-App und MQTT starten (`runOnceDelayed10`).
7. Nach 60 s: PI-Tasks starten (`runOnceDelayed60`).

### Tasks

| Task | Takt | Aufgabe |
| --- | --- | --- |
| `checkNet` | 2 s, bis der Server läuft | Netzaufbau per Zustandsautomat |
| `scanWifiTask` | 1 s, bis der Scan fertig ist | SSID-Liste für die Web-UI |
| `app_loop` | 100 ms | UART-Verkehr mit dem STM32 |
| `mqttBroker` | `brokerInterval`, Vorgabe 1000 ms, mindestens 100 ms | Verbindung halten, Werte senden |
| `servicesLoop` | 60 s | Kalibrierplan, NTP, Netzprüfung, DS18-Überwachung |
| PI-Regler je Ventil | `ts`, Vorgabe 900 s | Ventilposition berechnen |
| `STM32ota_loop` | 50 ms, nur beim Update | STM32 flashen |

Die Web-Handler laufen nicht in diesem Scheduler. Der AsyncWebServer ruft sie aus dem AsyncTCP-Task auf, also nebenläufig zu `loop()`.

### Blockierende Stellen

Einige Aufrufe halten den Scheduler an: Mail und Pushover senden synchron, `mqtt_client.connect` wartet auf den Broker. `delay()` steht unter anderem in `startApp`, `startStm32Ota` und im OTA-Neustart. Der Watchdog ist abgeschaltet, ein Hänger führt also nicht automatisch zum Reset.

## Module

Jedes Modul ist eine Klasse mit genau einer globalen Instanz, nur `PiControl` gibt es einmal je Ventil.

| Instanz | Datei | Aufgabe |
| --- | --- | --- |
| `VdmConfig` | `VdmConfig.cpp` | Einstellungen im RAM und NVS, JSON-Eingaben, Login-Prüfung |
| `VdmNet` | `VdmNet.cpp` | Ethernet/WLAN-Aufbau, WLAN-Scan, NTP, Syslog, Reconnect |
| `VdmTask` | `VdmTask.cpp` | Startet und stoppt alle Tasks |
| `Services` | `Services.cpp` | Startphasen, periodische Prüfungen, geordneter Neustart |
| `VdmSystem` | `VdmSystem.cpp` | Systemzustand, Uptime, Zeit, Dateisystem |
| `StmApp` | `stmApp.cpp` | UART-Protokoll, Abbild von Ventilen und Sensoren |
| `Queue` | `Queue.cpp`, `TypedQueue.cpp` | Warteschlange für Befehle an den STM32 |
| `ServerServices` | `ServerServices.cpp` | HTTP-Routen und `/cmd` |
| `Web` | `web.cpp` | Baut JSON-Antworten per String-Verkettung |
| `WT32AsyncOTA` | `WT32AsyncOTA.cpp` | Update der ESP32-Firmware |
| `Mqtt` | `mqtt.cpp` | Topics, Publish, Empfang, Home-Assistant-Discovery |
| `PiControl[12]` | `PIControl.cpp` | Temperaturregelung je Ventil |
| `Stm32`, `StmOta` | `stm32.cpp`, `stm32ota.cpp` | Flashen des STM32 |
| `Messenger` | `Messenger.cpp`, `PushOver.cpp` | Meldungen per Pushover und E-Mail |

### Netzwerk

`eth_wifi` wählt die Schnittstelle: 0 Auto, 1 Ethernet, 2 WLAN. Bei Auto gewinnt Ethernet, sobald Link und IP da sind, und WLAN wird abgeschaltet.

`timeOutNetConnection` (`netCT`, Vorgabe 5) begrenzt die Reconnect-Versuche. Beim Aufbau zählt ein Versuch nach 30 Durchläufen, im Betrieb einer pro Minute. Danach startet der ESP32 neu, der Wert 0 schaltet das ab.

### STM-Anbindung

`app_loop` liest alle 100 ms die UART und sendet höchstens einen Befehl, wenn keine Antwort aussteht. Ein Zyklus läuft so:

1. Geänderte Sollposition eines aktiven Ventils senden (`stgtp`).
2. Daten des nächsten Ventils holen (`gvlvd`), je Zyklus eines.
3. Alle 20 Zyklen die Anzahl der Temperatursensoren abfragen, dann einen Sensorwert holen (`gonec`, `goned`).
4. Dasselbe für die Spannungssensoren (`gowvc`, `gowvd`).
5. Einen Befehl aus der `Queue` senden.

Bleibt die Antwort 100 Durchläufe aus (etwa 10 s), gilt das als Timeout. Nach mehr als 10 Timeouts setzt der ESP32 den STM32 zurück und meldet den Fehler.

### PI-Regelung

Jedes Ventil mit aktiver Regelung und ohne Verknüpfung bekommt einen eigenen Task mit dem Takt `ts`. Der Regler rechnet in Prozent, mit `kp = 100 / xp`:

```math
y = k_p \cdot e + 50 + \mathrm{offset} + \mathrm{dynOffset} + I
```

Beim Heizen gilt `e = Soll - Ist`, sonst `e = Ist - Soll`. Der I-Anteil hängt von `scheme` ab, `dt` ist die vergangene Zeit geteilt durch `ti`:

| `scheme` | Berechnung des I-Anteils | Parameter |
| --- | --- | --- |
| 0, dynamisch | `I += dt * kp * e` | `xp`, `ti` |
| 1, statisch | `esum += e * dt`, `I = ki * esum` | `xp`, `ti`, `ki` |

Das Ergebnis wird auf 0 bis 100 begrenzt, der I-Anteil dabei zurückgenommen. Danach bildet die Firmware es auf den Arbeitsbereich `startActiveZone` bis `endActiveZone` ab. Liegt der Fehler innerhalb von `deadband`, bleibt die Position unverändert.

| `heatControl` | Verhalten |
| --- | --- |
| 0, manuell | Regler greift nicht ein |
| 1, heizen | Regelt, wenn `allow` Heizen erlaubt, sonst `startActiveZone` |
| 2, kühlen | Regelt, wenn `allow` Kühlen erlaubt, sonst `startActiveZone` |
| 3, aus | Fährt auf `parkPosition` |

Weitere Regeln:

- **Istwert (`vSource`):** 0 MQTT, 1 erster Sensor, 2 zweiter Sensor, 3 JSON.
- **Sollwert (`tSource`):** 0 MQTT, 1 JSON.
- **Verknüpfung (`link`):** Das Ventil übernimmt die Position des angegebenen Ventils und hat keinen eigenen Task.
- **Fenster:** Offen fährt auf `windowOpenTarget`, geschlossen zurück auf die letzte Reglerposition. Das gilt nur beim Heizen oder Kühlen.
- **Ausfallschutz:** Fehlt `tValue` länger als `mqttTO` Minuten (Vorgabe 120) oder fällt der DS18-Sensor aus, fährt das Ventil auf `mqttToPos` (Vorgabe 10).
- **RTC-RAM:** Der Reglerzustand überlebt einen Software-Neustart, weil er in `RTC_NOINIT_ATTR`-Speicher liegt und per Muster geprüft wird.

### Periodische Prüfungen

`servicesLoop` startet zur Kalibrierstunde die Kalibrierung aller Ventile. `dayOfCalib` ist eine Bitmaske mit Bit 0 für Sonntag, die Vorgabe 9 bedeutet Sonntag und Mittwoch. Die Kalibrierung setzt eine aktive Zeitquelle voraus.

Die DS18-Überwachung meldet einen Sensor, wenn er in mehr als 4 aufeinanderfolgenden Prüfungen ausfällt.

### Meldungen

`Messenger.sendMessage` versendet über die aktiven Kanäle, Pushover per HTTPS oder E-Mail per SMTP. Auslöser sind ausgefallene, blockierte oder fehlende Ventile, ein MQTT-Timeout, ein Reset, DS18-Fehler und fehlende `tValue`-Werte. Jeder Auslöser hat einen eigenen Schalter in `reasonFlags`.

## Schnittstellen

Nach außen gibt es HTTP auf Port 80 und MQTT, nach innen die UART zum STM32. Die Tabellen geben den Stand des Codes wieder, `software.md` ist in Teilen veraltet (siehe Auffälligkeiten).

### HTTP lesen (GET)

Alle Antworten sind JSON, außer bei den Seiten.

| Route | Inhalt |
| --- | --- |
| `/`, `/stmupdate`, `/update` | Web-UI, STM32-Update-Seite, ESP32-Update-Seite |
| `/valves`, `/temps`, `/volts` | Aktuelle Werte von Ventilen und Sensoren |
| `/sysinfo`, `/sysdyninfo` | Versionen und Chip, Laufzeitwerte wie Heap, Uptime, Status |
| `/netinfo`, `/ssidinfo` | Aktive Netzdaten, gefundene WLANs |
| `/netconfig`, `/protconfig`, `/sysconfig`, `/msgconfig` | Netz, Protokoll, System, Meldungen |
| `/valvesconfig`, `/valvesctrlconfig`, `/motorconfig` | Ventile, Regelung, Motorkennwerte |
| `/tempsconfig`, `/voltsconfig` | Konfiguration der Sensoren |
| `/tempsensorsid`, `/voltsensorsid` | Am Bus gefundene Sensor-IDs |
| `/fsdir`, `/stmupdstatus` | Dateiliste, Fortschritt des STM32-Updates |
| `/update/identity` | Chip-ID und Hardware für die Update-Seite |

### HTTP schreiben (POST mit JSON)

Die Konfigurationsrouten ändern nur das RAM. Dauerhaft wird es erst mit `saveCfg` oder `vCtrlSave` über `/cmd`.

| Route | Wirkung |
| --- | --- |
| `/netconfig`, `/sysLogCfg`, `/protconfig`, `/sysconfig`, `/msgconfig` | Einstellungen setzen |
| `/valvesconfig`, `/valvesctrlconfig`, `/tempsconfig`, `/voltsconfig` | Ventile, Regelung und Sensoren setzen |
| `/setvalve` | Sollposition und Reglerwerte setzen: `valve`, `value`, `ctrlValue`, `ctrlTarget`, `ctrlDynOffs` |
| `/cmd` | Aktion auslösen, Schlüssel `action` |
| `/auth` | Prüft `user` und `pwd`, Antwort `auth`: Bit 0 Name, Bit 1 Passwort |
| `/testPO`, `/testEmail` | Testnachricht senden |
| `/fupload` | Datei-Upload ins LittleFS (Multipart) |
| `/stmdoupdate` | STM32-Update starten: `file`, `cmd` (0 normal, 1 leerer Chip) |
| `/update` | ESP32-Firmware laden, Multipart mit `MD5` |

### Aktionen von `/cmd`

Beispiel: `curl -H "Content-Type: application/json" -d '{"action":"reboot"}' http://<ip>/cmd`

| `action` | Wirkung | Weitere Schlüssel |
| --- | --- | --- |
| `reboot` | Neustart | |
| `saveCfg` | Konfiguration speichern, dann Neustart | |
| `resetCfg` | Alles außer Netzeinstellungen zurücksetzen, dann Neustart | |
| `restoreCfg` | Werkseinstellungen, dann Neustart | |
| `vCtrlSave` | Regelung speichern, ohne Neustart, MQTT verbindet neu | |
| `sysLogSave` | Syslog speichern und neu starten | |
| `fDelete` | Datei löschen | `file` |
| `getFS`, `clearFS` | Dateiliste neu lesen, Dateisystem formatieren | |
| `scanTempSensors` | 1-Wire-Suche starten | |
| `scanWifi` | WLAN-Scan starten | |
| `vCalib` | Kalibrierung | `valve` 1 bis 12, ohne Angabe alle |
| `vAssembly` | Montageposition | `valve` 1 bis 12, ohne Angabe alle |
| `valvesDetect` | Ventile erkennen | |
| `mqttReconnect` | MQTT trennen, verbindet danach neu | |
| `discoveryHA` | Home-Assistant-Discovery | `actionHA`: 0 senden, 1 löschen, 2 beides |

### MQTT

Der Haupttopic ist der Stationsname, die Vorgabe `VdMot`. Das Ventil-Subtopic ist der Ventilname mit `_` statt Leerzeichen, ohne Namen die Ventilnummer.

Flags in `protConfig` ändern das Format:

- `publishPathAsRoot` stellt einen `/` voran.
- `publishSeparate` hängt beim Senden `/value` und beim Abonnieren `/set` an.
- `publishPlainText` sendet Zustände als Text statt als Zahl.
- `numFormat` schreibt Temperaturen und Sensorwerte mit Komma.

| Topic unter `<station>/` | Richtung | Inhalt |
| --- | --- | --- |
| `common/heatControl` | beide | 0 manual, 1 heat, 2 cool, 3 off |
| `common/parkPosition` | beide | Parkposition in % |
| `common/ip` | senden | IP, nur nach dem Verbinden |
| `common/state`, `common/message` | senden | 0 ok, 1 info, 2 error, dazu Meldungstext |
| `common/uptime` | senden | Nur mit `publishUpTime` |
| `valves/<v>/target` | beide | Sollposition in % |
| `valves/<v>/state` | senden | Ventilzustand |
| `valves/<v>/tValue`, `tTarget` | beide | Ist- und Solltemperatur, Senden nur mit `publishSeparate` |
| `valves/<v>/temp1`, `temp2` | senden | Zugeordnete Sensoren oder `failed` |
| `valves/<v>/control/mode` | beide | `auto` oder `off`, auch 1 oder 0 |
| `valves/<v>/control/min`, `max` | senden | Arbeitsbereich in % |
| `valves/<v>/control/dynOffs` | empfangen | Dynamischer Offset |
| `valves/<v>/control/link` | senden | Name des führenden Ventils |
| `valves/<v>/window/state` | empfangen | `open` oder `close`, auch 1 oder 0 |
| `valves/<v>/window/target` | empfangen | Position bei offenem Fenster in % |
| `valves/<v>/calibration/date`, `repetitions` | senden | Letzte Kalibrierung, Wiederholungen |
| `valves/<v>/diag/*` | senden | Nur mit `publishDiag`: `meanCurrrent`, `openCount`, `closeCount`, `deadZoneCount`, `moves` |
| `temps/<name>/id`, `value` | senden | Sensoren ohne Ventil, mit `publishAllTemps` alle |
| `sensors/<name>/id`, `value`, `unit` | senden | Spannungssensoren |

Der Sendezyklus hängt von `publishOnChange` ab. Ohne das Flag sendet die Firmware alle `publishInterval` Sekunden alles. Mit dem Flag sendet sie Änderungen frühestens nach `minBrokerDelay` Sekunden und alle `publishInterval` Sekunden den Gesamtstand.

**Home Assistant:** Mit `discoveryHA` sendet die Firmware retained Nachrichten an `homeassistant/<class>/<station>/<topic>/config`. Die Topics stehen in `/HADiscovery.cfg`, damit sie sich später wieder löschen lassen.

### UART zum STM32

Die Verbindung läuft mit 115200 8N1 über IO5 (RX) und IO17 (TX). Ein Befehl ist eine Textzeile aus 5 Zeichen und Argumenten, die Antwort wiederholt das Kürzel und endet mit `\r`. Die Ventilnummer `x` zählt ab 0, 255 bedeutet alle.

| Befehl | Zweck | Antwort |
| --- | --- | --- |
| `stgtp x y` | Sollposition setzen | `stgtp` |
| `gtgtp x` | Sollposition lesen | `x y` |
| `gvlvd x` | Ventildaten | `x pos strom zustand t1 t2`, optional `moves open close deadzone retries` |
| `gvlst` | Zustand aller Ventile | `anzahl z1,z2,...` |
| `staop x` | Montageposition | |
| `staln x` | Kalibrierung | |
| `stlnm n`, `gtlnm` | Bewegungen bis zur Kalibrierung setzen, lesen | `n` |
| `stdet 255` | Ventile erkennen | |
| `smotc low high start minCount maxCal`, `gmotc` | Motorkennwerte setzen, lesen | Die 5 Werte |
| `stons` | 1-Wire-Suche | |
| `gonec`, `gonec 255` | Anzahl, mit 255 auch die IDs | `anzahl`, `anzahl id1,id2,...` |
| `goned i` | Temperatursensor lesen | `id wert` |
| `gowvc`, `gowvd i` | Dasselbe für Spannungssensoren | |
| `stvls x id1 id2`, `gvlon 255` | Sensoren zuordnen, lesen | |
| `masns` | Sensorabgleich | |
| `gvers`, `ghwin` | Version, Hardware-ID | `version build`, `id` |
| `eepst` | EEPROM-Zustand | 1 fertig, 0 Schreiben aussteht |
| `reset` | Neustart nach Sichern des EEPROM | |

Im Zustandsbyte ist Bit 7 das Flag für die laufende Kalibrierung. Die übrigen Bits haben diese Werte:

| Wert | Bedeutung | Wert | Bedeutung |
| --- | --- | --- | --- |
| 0 | Start | 5 | Unbekannt |
| 1 | Leerlauf | 6 | Kein Ventil angeschlossen |
| 2 | Öffnet | 7 | Direkt voll öffnen |
| 3 | Schließt | 8 | Verbunden |
| 4 | Fehler | 9 | Blockiert |

## Konfiguration

Alle Einstellungen liegen in der Struktur `configFlash` im RAM und werden über `Preferences` in getrennten NVS-Namensräumen gespeichert. Sie stehen im Klartext im Flash, auch Passwörter und Tokens.

| Namensraum | Teilstruktur | Inhalt | Speicherform |
| --- | --- | --- | --- |
| `sysCfg` | `systemConfig` | Stationsname, Celsius/Fahrenheit | Einzelwerte |
| `netCfg` | `netConfig` | Netz, Login, Zeitserver, Syslog | Einzelwerte |
| `tZCfg` | `timeZoneConfig` | Zeitzone | Einzelwerte |
| `protCfg` | `protConfig` | MQTT | Einzelwerte, Flags als Byte |
| `valvesCfg` | `valvesConfig` | Namen, Aktivierung, Kalibrierplan | Binärblock und Einzelwerte |
| `valvesCtrlCfg` | `valvesControlConfig`, `valvesControl1Config`, `valvesControlInit` | Regelung | Binärblöcke und Einzelwerte |
| `tempsCfg` | `tempsConfig` | 34 Temperatursensoren | Binärblock |
| `voltsCfg` | `voltsConfig` | 8 Spannungssensoren | Binärblock |
| `msgCfg` | `messengerConfig` | Pushover, E-Mail, Auslöser | Einzelwerte |
| `Misc` | `miscValues` | Zeit der letzten Kalibrierung | Einzelwert |

Die Binärblöcke entsprechen dem Speicherlayout der Strukturen. Ändert man Felder oder Reihenfolge, liest die neue Firmware die Daten vorhandener Geräte falsch. Neue Felder gehören deshalb in einen eigenen Block oder einen eigenen Schlüssel, wie es `valvesControl1Config` zeigt.

Nicht alles liegt im NVS:

- **STM32-EEPROM:** Sensorzuordnung der Ventile, Motorkennwerte, Bewegungen bis zur Kalibrierung.
- **Nur im RAM:** `heatValues`. Per MQTT gesetzte Werte für `heatControl` und `parkPosition` gehen beim Neustart verloren.

### Zurücksetzen

| Weg | Wirkung |
| --- | --- |
| `/cmd` `resetCfg` | `clearConfig()`: alles außer den Netzeinstellungen, mit der Ausnahme aus den Auffälligkeiten |
| `/cmd` `restoreCfg` | `setDefault()`: Werkseinstellungen |
| IO2 beim Start mindestens 1 s auf Masse | Wie `restoreCfg`, sobald die Brücke entfernt ist |

### Neue Einstellung ergänzen

1. Feld in der passenden Struktur in `VdmConfig.h` anlegen, bei Bedarf einen `nvs*`-Schlüssel definieren.
2. Vorgabe in `setDefault()` oder `clearConfig()` setzen.
3. In `readConfig()` lesen und in `writeConfig()` schreiben, für die Regelung in `writeValvesControlConfig()`.
4. JSON-Eingabe in der passenden `post*`-Funktion ergänzen.
5. JSON-Ausgabe in der passenden `get*`-Funktion in `web.cpp` ergänzen.
6. Feld in `web_pages_source/h/index.html` einbauen und die Web-UI neu erzeugen.

## Web-UI und Updates

Die drei Oberflächen sind in die Firmware einkompiliert, die erzeugten Dateien bearbeitet man nicht von Hand.

| Oberfläche | Quelle | Erzeugen | Ergebnis |
| --- | --- | --- | --- |
| Web-UI und STM32-Update-Seite | `web_pages_source/h/` | `./zz.sh` in `web_pages_source/` | `src/tfs_data.c` |
| ESP32-Update-Seite (Vue 2) | `WebUpdateEsp/ui/src/` | `npm run build` in `ui/` | `include/WT32UpdateWebpage.h` |

`zz.sh` ruft `mktfs` auf, und im Projekt liegt nur `mktfs.exe`. Es braucht also Windows oder eine passende Umgebung. Neue Dateien müssen in die gzip-Liste von `zz.sh`.

Die Web-UI ist eine einzelne Seite: `index.html` mit rund 4800 Zeilen ruft die JSON-Routen per `fetch` ab. Der Server liefert jede Datei aus `tfs_data` mit `Content-Encoding: gzip` aus.

### ESP32 aktualisieren

1. Die Seite `/update` berechnet im Browser die MD5-Summe der Datei.
2. Sie sendet Datei und `MD5` per POST an `/update`. Die Datei `filesystem` schreibt in die Dateisystem-Partition, alle anderen in die Firmware.
3. Nach dem Upload startet der ESP32 nach 2 s neu.

### STM32 aktualisieren

Die Datei liegt erst im LittleFS und wird von dort über die UART geflasht. Der Fortschritt steht in `/stmupdstatus`.

1. `/stmupdate` lädt die Datei über `/fupload` hoch und ruft `/stmdoupdate` auf.
2. `startStm32Ota` hält die App- und MQTT-Tasks an, weil das Update die UART übernimmt.
3. Die UART wechselt auf 115200 8E1, der ESP32 setzt den STM32 zurück.
4. Der ESP32 sendet bis zu 4-mal `DEADBEEF` und wartet auf `BEEFIT`. Danach ist der STM32 in seinem internen Bootloader.
5. Die Firmware liest die Chip-ID und löscht den Flash.
6. Sie schreibt die Datei in Blöcken zu 256 Byte ab `0x08000000`.
7. Sie liest alles zurück und vergleicht die CRC32 mit der Datei.
8. Sie setzt den STM32 zurück und schaltet auf 8N1. Anschließend startet auch der ESP32 neu.

Bei `cmd` 1 entfällt `DEADBEEF`, für einen leeren Chip muss man die Taste BOOT0 am BlackPill drücken. Scheitert die Chip-ID, halbiert die Firmware die Baudrate, insgesamt gibt es bis zu 3 Versuche.

`software.md` nennt für den Handshake 9600 Baud, der Code nutzt 115200. Die Gegenseite steht in `software_stm32/src/otasupport.cpp`, beide müssen zusammenpassen.

## Auffälligkeiten

Das ESP32-Image passt derzeit nicht in die App-Partition, und die HTTP-Schnittstelle ist ungeschützt. Die Build-Punkte sind am 2. November 2026 mit einer Kopie unter Linux geprüft. Alle übrigen Punkte stammen aus dem Lesen des Codes und sind weder kompiliert noch auf Hardware getestet.

### Build

Die Firmware kompiliert und linkt, aber das Image ist zu groß. Es hat 1,58 MB statt 1,23 MB beim Release 1.4.12, die App-Partition hat 1280 KB. Deshalb schlägt `checkprogsize` in beiden Umgebungen fehl, die Ursache ist ungeklärt.

Mit `min_spiffs.csv` baut es, das ändert aber das Flash-Layout (siehe [Entwickleranleitung](entwickleranleitung.md)).

### Sicherheit

| Stelle | Problem | Folge |
| --- | --- | --- |
| `ServerServices.cpp`, `VdmConfig.cpp:716` | `/auth` vergleicht nur, der Login gilt allein im Browser (`localStorage`) | Jeder im Netz kann alle Routen ohne Login aufrufen |
| `ServerServices.cpp:686` | `WT32AsyncOTA.begin` ohne Zugangsdaten | Firmware-Upload über `/update` ohne Login |
| `web.cpp:84-89` | `/msgconfig` liefert Klartext | Mail-Passwort und Pushover-Tokens sind per GET lesbar |
| `VdmConfig.cpp:661`, `:673` | `chunkStart`, `chunkEnd` und die Listenlänge bei den Volts ungeprüft | Ein POST schreibt über das Array-Ende hinaus |
| `ServerServices.cpp:444-448` | `action` wird nicht auf Text geprüft | `{"action":1}` führt zu `strcmp` mit Nullzeiger, also vermutlich zum Absturz |

### Fehler im Verhalten

| Stelle | Problem | Folge |
| --- | --- | --- |
| `stmApp.cpp:420-424` | Kopiert bis zu 2000 Byte aus der UART in `buffer[1200]`, ohne Grenze | Pufferüberlauf bei vielen Daten am Stück |
| `VdmConfig.cpp:170` | `memset` trifft `pwd`, gemeint ist wohl `timeServer` | `resetCfg` löscht das WLAN-Passwort, obwohl Netzdaten bleiben sollen |
| `VdmConfig.cpp:604-613` | Schleife nutzt `[idx]` statt `[i]`, nur `allow` ist richtig | Globale Werte von `/valvesctrlconfig` treffen nur Ventil 1 |
| `stmApp.cpp:536`, `:657`, `:732` | `idx++` zusätzlich im Schleifenkörper | Listenantworten füllen nur jeden zweiten Eintrag. `gvlvd` und `goned` korrigieren das vermutlich später |
| `VdmSystem.cpp:199` | Abbruch erst bei `numfiles>maxFiles` | Bei mehr als 100 Dateien wird `Filenames[100]` beschrieben |
| `mqtt.cpp:664`, `mqtt.h:65` | `STATE_FAILED` ist 9, das bedeutet `blocked` | Ein `tValue`-Timeout erscheint als „blockiert“ statt „Fehler“ |
| `mqtt.cpp:157` | `actual_position` wird verglichen, aber nie gesendet und nie gemerkt | Keine Istposition per MQTT, bei `publishOnChange` gilt jede Position außer 0 als geändert |
| `mqtt.cpp:613` | Numerisches `control/mode` setzt `controlActive` direkt | Verknüpfte Ventile folgen nur bei `auto` oder `off` |
| `VdmSystem.cpp:173` | Reset-Meldung prüft nur das Pushover-Flag | Wer nur E-Mail nutzt, bekommt sie nicht |

### Zu prüfen

Diese Stellen funktionieren vermutlich, sind aber fragil oder unklar.

- **Temperatur als Position:** `PIControl.cpp:81` und `VdmTask.cpp:212` nutzen `tTarget` als Ventilposition. 20 °C ergeben also 20 %. Der auskommentierte Rest zeigt, dass früher `startOnPower` dort stand.
- **String als Speicher:** `stmApp.cpp:328`, `:550`, `:809` und `:1151` behandeln ein `String`-Objekt wie ein Zeichenfeld. Das klappt nur dank der internen Kurzstring-Ablage des Arduino-Core.
- **Nebenläufigkeit:** Web-Handler schreiben ohne Sperre in `Queue` und Konfiguration, während `loop()` beides liest.
- **Fehlender Stringabschluss:** Viele `strncpy` mit vollem `sizeof` lassen bei zu langer Eingabe die abschließende Null weg.
- **Toter Code:** `disOrEnableTask` (`VdmTask.cpp:259`) enthält `taskId=!...` statt `!=`, wird aber nirgends aufgerufen. `COMM_CHECKTARGET` wird nie erreicht, `/stm?` antwortet nicht.

### Veraltete Dokumentation

- **`software.md`:** Der Handshake steht dort mit 9600 Baud, und `heatControl` hat nur 0 bis 2. Die Topics `actual`, `meancur` und `temperature` gibt es nicht mehr. Die Schlüssel `pubTarget`, `timeOffset` und `timeDST` wertet der Code nicht aus. Bei `dayOfCalib` steht Freitag auf Bit 6 statt Bit 5.
- **`AGENTS.md`:** Die Netzprüfung läuft alle 2 s, nicht jede Sekunde.
