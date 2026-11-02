# Entwickleranleitung VdMot Controller

Stand: 2. November 2026

Diese Anleitung zeigt, wie du beide Firmwares baust und flashst, die Webseite änderst und ein Release vorbereitest. Aufbau und Schnittstellen der Firmwares stehen in [software_esp32.md](software_esp32.md) und [software_stm32.md](software_stm32.md).

**Wichtig:** Die ESP32-Firmware braucht für einen erfolgreichen Build noch eine lokale Einstellung, Abschnitt 2 erklärt sie. Die Build-Befehle sind am 2. November 2026 unter Linux in einer Kopie durchgelaufen, mit Node 26. Getestet ist nur der Build, nichts davon lief auf echter Hardware.

## 1. Voraussetzungen

| Werkzeug | Wofür | Hinweis |
| --- | --- | --- |
| PlatformIO | Beide Firmwares bauen und flashen | Als VS-Code-Erweiterung oder CLI. Die Erweiterung legt `pio` unter `~/.platformio/penv/bin/` ab |
| Python 3 | Webseite unter Linux packen | Nur für den `mktfs`-Ersatz |
| `gzip`, Bash | Webseite packen | Unter Windows z. B. Git Bash |
| Node.js und npm | Nur für die ESP32-Update-Seite | Nicht für die normale Webseite nötig |
| USB-UART-Adapter | Erstes Flashen des ESP32 | FT232 oder CH340 |
| J-Link | STM32 direkt flashen | Alternativ flasht der ESP32 den STM32 |

Das Projekt besteht aus zwei getrennten PlatformIO-Projekten, `software_esp32/` und `software_stm32/`. Führe `pio` immer im jeweiligen Ordner aus.

## 2. Festgelegte Versionen und lokale Einstellung

### Festgelegte Plattformen

Die Versionen stehen in den beiden `platformio.ini`. Ändere sie nur gezielt, denn neuere Versionen brechen den Build.

| Festlegung | Grund |
| --- | --- |
| `espressif32@6.1.0` | Ohne Version lädt PlatformIO Arduino-Core 3.3.12, damit bricht `AsyncWebServer_WT32_ETH01` ab. Das Release 1.4.12 enthält ESP-IDF 4.4.4, das passt zu Core 2.0.7 in dieser Plattform |
| `ststm32@17.0.0` | Der aktuelle Core 3.0.0 deklariert `Serial2` und `Serial6` selbst, das kollidiert mit dem Code. Mit 17.0.0 ist das Image fast so groß wie das Release: 53.616 statt 53.680 Byte |
| `tcmenu/TaskManagerIO@^1.5.0` | Der Code braucht die Bibliothek, und unter `davetcc` findet die Registry sie nicht mehr |

### Lokale Einstellung für den ESP32-Build

Ohne weitere Einstellung schlägt der ESP32-Build am Ende mit `checkprogsize` fehl. Kommentiere für lokale Builds diese Zeile in `software_esp32/platformio.ini` ein, committe sie aber nicht:

```ini
board_build.partitions = min_spiffs.csv
```

### Offener Punkt: Größe der ESP32-Firmware

Das Image ist mit rund 1,58 MB zu groß für den Standard-App-Bereich von 1280 KB. Das Release 1.4.12 hat nur 1,23 MB, obwohl es fast dieselbe Mail-Bibliothek enthält (3.4.23 statt 3.4.24). Woher die rund 300 KB Unterschied kommen, ist ungeklärt.

Mit `min_spiffs.csv` passt das Image, das hat aber Folgen, und deshalb steht die Zeile nicht fest im Repo:

- **Anderes Flash-Layout:** App-Bereiche mit 1920 KB, Dateisystem nur noch 128 KB. Ein vorhandenes Gerät mit 1280-KB-Bereich lässt sich so nicht per OTA aktualisieren, das Layout ändert nur das Flashen per Kabel.
- **Daten:** Beim Wechsel gehen die Dateien im LittleFS verloren, etwa hochgeladene STM32-Images und `/HADiscovery.cfg`.
- **Nicht für Releases gedacht:** Für lokale Entwicklung reicht es. Für Releases sollte erst die Größe geklärt sein, damit vorhandene Geräte updatefähig bleiben.

## 3. Firmware bauen

### ESP32

```bash
cd software_esp32
pio run                          # beide Umgebungen
pio run -e wt32-eth01_dev        # mit Debug-Ausgaben, Version 1.4.12_Dev
pio run -e wt32-eth01_release    # Version 1.4.12
```

Das Ergebnis liegt in `.pio/build/<umgebung>/firmware.bin`. Der erste Lauf lädt Plattform und Bibliotheken und dauert einige Minuten, danach etwa 80 Sekunden.

Weitere Debug-Ausgaben schaltest du in `platformio.ini` frei, indem du Flags wie `;-DnetDebug` oder `;-DAppDebug` einkommentierst.

### STM32

```bash
cd software_stm32
pio run                          # STM32_release_C1 und STM32_release_C2
pio run -e STM32_release_C2
```

Weitere Umgebungen sind `STM32_development_C1` und `_C2` sowie `STM32F411_development_C1` und `_C2`. C1 ist die Relais-Revision, C2 die mit FETs. Alle sechs Umgebungen bauen.

### Sauber neu bauen

```bash
pio run -t clean
```

Wenn sich Bibliotheken seltsam verhalten, lösche zusätzlich den Ordner `.pio`. PlatformIO lädt ihn beim nächsten Lauf neu.

## 4. Firmware auf das Gerät bringen

### ESP32 per Kabel (erstes Flashen oder neues Layout)

1. FT232 an X23 anschließen: Pin 1 GND an GND, Pin 2 RX an TX, Pin 3 TX an RX.
2. Jumper X22 stecken.
3. Controller einschalten.
4. Jumper X22 abziehen.
5. Hochladen:

```bash
pio run -e wt32-eth01_dev -t upload --upload-port /dev/ttyUSB0
```

`platformio.ini` nennt `COM4`, `--upload-port` überschreibt das. Unter Linux brauchst du eventuell die Gruppe `dialout`. Die Debug-Ausgabe liest du mit:

```bash
pio device monitor -p /dev/ttyUSB0 -b 115200
```

### ESP32 per Browser (OTA)

Öffne `http://<ip>/update` und wähle `.pio/build/<umgebung>/firmware.bin`. Das Gerät startet danach selbst neu. Das Image muss in den App-Bereich des Geräts passen (siehe Abschnitt 2).

### STM32 über den ESP32

Das ist der übliche Weg, Jumper X20 muss dafür gesteckt sein.

1. In der Web-UI zu „Update“ und dann „Update STM32“ gehen.
2. `firmware.bin` wählen und „Upload STM32 file“ klicken.
3. „Normal partition“ wählen. Beim allerersten Flashen stattdessen „boot partition“ wählen und die Taste BOOT0 am BlackPill halten, bis der Fortschritt über 15 % liegt.
4. Die Datei in der Liste auswählen und „Upload STM32 now“ klicken.

### STM32 per J-Link

```bash
pio run -e STM32_development_C2 -t upload
```

## 5. Die Webseite ändern

Die Webseite ist in die Firmware einkompiliert. Eine Änderung braucht deshalb immer drei Schritte: Quelle ändern, packen, Firmware bauen und flashen.

```mermaid
flowchart LR
    A["web_pages_source/h/<br/>Quellen bearbeiten"] -->|"zz.sh: gzip"| B["web_pages/<br/>gepackte Dateien"]
    B -->|mktfs| C["src/tfs_data.c<br/>C-Array"]
    C -->|"pio run"| D["firmware.bin"]
    D -->|"/update"| E["Gerät"]
```

Bearbeite nie `web_pages/` oder `src/tfs_data.c` von Hand, `zz.sh` überschreibt beides.

| Datei in `web_pages_source/h/` | Inhalt |
| --- | --- |
| `index.html` | Die gesamte Web-UI mit HTML, CSS und JavaScript, rund 4800 Zeilen |
| `stmupdate.html` | Seite für das STM32-Update |
| `*.png`, `*.ico` | Symbole |

### Unter Linux: `mktfs` einrichten

Im Repo liegt nur `mktfs.exe`. Lege diesen Ersatz einmalig als `web_pages_source/mktfs` an und mache ihn mit `chmod +x web_pages_source/mktfs` ausführbar. `zz.sh` findet ihn ohne Änderung.

```python
#!/usr/bin/env python3
# Ersatz fuer mktfs.exe: erzeugt tfs_data.c aus allen Dateien in einem Ordner
import pathlib, re, sys
src = sys.argv[1]
parts = ["#include <tfs.h>\n\nextern const TFS_DIR_ENTRY tfs_data[];\n"]
entries = []
for f in sorted(p for p in pathlib.Path(src).iterdir() if p.is_file()):
    path = f"{src}/{f.name}"
    name = "tfs_" + re.sub(r"[^a-zA-Z0-9]", "_", path)
    data = f.read_bytes()
    rows = [", ".join(f"0x{b:02x}" for b in data[i:i + 10]) for i in range(0, len(data), 10)]
    parts.append(f"static const unsigned char {name}[] = {{\n\t/* {path} */\n\t" + ",\n\t".join(rows) + "\n};\n")
    entries.append(f'\t{{ "/{f.name}", 0, (unsigned char*){name}, sizeof({name}) }},')
parts.append("const TFS_DIR_ENTRY tfs_data[] = {\n" + "\n".join(entries) + "\n\t{ 0, 0, 0, 0 }\n};\n")
pathlib.Path("tfs_data.c").write_text("\n".join(parts) + "\n")
```

Unter Windows mit Git Bash brauchst du das nicht, dort nimmt `zz.sh` die `mktfs.exe`.

### Ablauf einer Änderung

```bash
# 1. web_pages_source/h/index.html bearbeiten

# 2. Packen, muss in diesem Ordner laufen
cd software_esp32/web_pages_source
bash zz.sh

# 3. Firmware bauen
cd ..
pio run -e wt32-eth01_dev

# 4. Über http://<ip>/update hochladen
```

Diese zwei Meldungen von `zz.sh` sind harmlos: `mkdir ... existiert bereits` und `//cp: Datei oder Verzeichnis nicht gefunden`.

In Git ändern sich danach `index.html`, `web_pages/index.html` und `src/tfs_data.c`. Weil `gzip` den Zeitstempel einpackt, ändern sich die gepackten Dateien bei jedem Lauf, auch ohne inhaltliche Änderung. Committe das Ergebnis zusammen mit der Quelle, denn der Firmware-Build ruft `zz.sh` nicht selbst auf.

### Schnell prüfen ohne Flashen

Öffne `web_pages_source/h/index.html` direkt im Browser. Für `file://`-Adressen zeigt die Seite alle Reiter an (`showAllTabs`). Layout und Texte lassen sich so prüfen, aber es fehlen alle Daten, weil die JSON-Aufrufe dort ins Leere gehen. Funktionen testest du am Gerät.

### Wie die Seite aufgebaut ist

Die Seite holt Daten mit `getJson("route")` und sendet sie mit `postJson("route", json)`. Felder greift sie über die Hilfsfunktion `id("element-id")` an. Am Beispiel „User name“ sieht das so aus:

| Zweck | Stelle in `index.html` | Code |
| --- | --- | --- |
| Eingabefeld | Zeile 1089 | `<input ... id="netcfg-UserName" ...>` |
| Wert anzeigen | Zeile 4593, `getNetConfig` | `id("netcfg-UserName").value = dataNetConfig["userName"];` |
| Wert senden | Zeile 3687 | `netCfg.userName = id("netcfg-UserName").value;` |

Die Antworten kommen aus `src/web.cpp`, die Eingaben landen in den `post*`-Funktionen in `src/VdmConfig.cpp`. Die Routen stehen in `src/ServerServices.cpp`.

### Neue Einstellung über alle Schichten

1. **Struktur:** Feld in `include/VdmConfig.h` anlegen, dazu bei Bedarf einen `nvs*`-Schlüssel.
2. **Vorgabe:** In `setDefault()` oder `clearConfig()` setzen.
3. **Speichern:** In `readConfig()` und `writeConfig()` ergänzen.
4. **Eingabe:** In der passenden `post*`-Funktion ergänzen.
5. **Ausgabe:** In der passenden `get*`-Funktion in `web.cpp` ergänzen.
6. **Webseite:** Feld, Anzeige und Senden in `index.html` ergänzen, dann `zz.sh` ausführen.

Hänge neue Felder nicht an Strukturen an, die als Binärblock gespeichert werden (`valveConfig`, `valveControlConfig`, `tempConfig`, `voltsConfig`). Sonst liest die neue Firmware die Daten vorhandener Geräte falsch. Nimm einen eigenen Schlüssel oder Block, wie bei `valvesControl1Config`.

### Neue Datei einbinden

1. Datei nach `web_pages_source/h/` legen.
2. In `zz.sh` eine `gzip`-Zeile ergänzen. Ohne diese Zeile fehlt die Datei.
3. `zz.sh` ausführen.

Die Datei ist danach unter `/<name>` erreichbar, eine eigene Route braucht sie nicht. Den Content-Type legt `getContentType` in `ServerServices.cpp` fest. Es kennt nur `.html`, `.css`, `.js`, `.ico` und `.gz`, alles andere geht als `text/plain` hinaus, auch `.png`. Jede Datei belegt Platz im Firmware-Image.

## 6. Die ESP32-Update-Seite ändern

Die Seite `/update` ist ein eigenes Vue-2-Projekt. Du brauchst das nur, wenn du genau diese Seite ändern willst.

```bash
cd software_esp32/WebUpdateEsp/ui
npm install
# Quellen in src/ bearbeiten, vor allem App.vue
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

Der Build schreibt `software_esp32/include/WT32UpdateWebpage.h`. Danach baust du die Firmware wie gewohnt.

- **Node 17 oder neuer:** Der alte Webpack-Stand scheitert ohne `NODE_OPTIONS=--openssl-legacy-provider`.
- **Keine festen Versionen:** Im Repo liegt kein `package-lock.json`. Die erzeugte Datei wurde im Test deshalb rund 17 KB größer als die eingecheckte (220 statt 204 KB) und belegt entsprechend mehr Flash.
- **`npm install`:** Es meldet eventuell übersprungene Install-Skripte, der Build lief trotzdem durch.

## 7. Das Protokoll zum STM32 ändern

Befehle sind doppelt definiert, ändere deshalb immer beide Seiten:

1. `APP_PRE_*` in `software_esp32/include/stmApp.h` und `software_stm32/include/communication.h`.
2. Sendelogik und Antwort in `software_esp32/src/stmApp.cpp`, dazu die Liste `commCmds`, sonst verwirft `app_cmd` den Befehl.
3. Parser in `software_stm32/src/communication.cpp`.
4. Tabelle in `software.md`.
5. `minFirmwareSTMRequired` in der ESP32-`platformio.ini` anheben, wenn die ESP32-Firmware den neuen Befehl voraussetzt.

Sende nie direkt auf `UART_STM32`, sondern über `StmApp.app_cmd`. Die Warteschlange schickt immer nur einen Befehl und wartet auf die Antwort.

## 8. Ein Release vorbereiten

1. Version in `platformio.ini` anheben: `[common]` beim ESP32, `[version]` beim STM32, jeweils auch die `_Dev`-Variante. Die beiden Firmwares haben eigene Versionen.
2. `ChangeLog.md` der jeweiligen Firmware ergänzen, Format `## [x.y.z]` mit `Added`, `Changed`, `Fixed` und Einträgen `Bereich : Text`.
3. Nach Änderungen an der Webseite `zz.sh` ausführen.
4. Alle betroffenen Umgebungen bauen und auf der Hardware testen. Automatische Tests gibt es nicht.
5. Binärdateien nach `releases/WTH32/<version>/` und `releases/STM32/<version>/` kopieren. Die vorhandenen heißen `ESP32_firmware.bin` und `STM32_C1_firmware.bin`, `STM32_C2_firmware.bin`, `STM32F411_C1_firmware.bin`, `STM32F411_C2_firmware.bin`.

## 9. Häufige Fehler

| Meldung | Ursache | Lösung |
| --- | --- | --- |
| `#error This code is designed for WT32_ETH01` | Arduino-Core zu neu | Plattform `espressif32@6.1.0` beibehalten |
| `checkprogsize` schlägt fehl, Flash über 100 % | Image passt nicht in den App-Bereich | `min_spiffs.csv`, siehe Abschnitt 2 |
| `conflicting declaration ... Serial2` | STM32-Core zu neu | Plattform `ststm32@17.0.0` beibehalten |
| `Could not find the package ... framework-arduinoststm32` | Diese Plattform-Version ist nicht mehr beziehbar (im Test 15.6.0 und 17.6.0) | Plattform `ststm32@17.0.0` beibehalten |
| `./mktfs: Datei oder Verzeichnis nicht gefunden` | Ersatz unter Linux fehlt | Abschnitt 5 |
| `Build failed with errors` bei `npm run build` | Alter Webpack-Stand auf neuem Node | `NODE_OPTIONS=--openssl-legacy-provider` |
| Webseite zeigt nach dem Flashen den alten Stand | `zz.sh` nicht gelaufen oder Browser-Cache | `zz.sh` ausführen, neu bauen, Seite neu laden |
