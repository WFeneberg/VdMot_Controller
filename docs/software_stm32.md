# VdMot Controller – STM32-Firmware (software_stm32)

Stand: 2. November 2026

## Überblick

`software_stm32` ist die Hardware-Firmware des VdMot Controllers, Stand Version 1.4.9. Sie läuft auf einem BlackPill (STM32F401CC oder STM32F411CE, Arduino-Framework) und treibt bis zu 12 Ventilmotoren und die 1-Wire-Sensoren.

Die Firmware entscheidet nicht, wie weit ein Ventil öffnen soll. Die Sollposition kommt per UART vom ESP32 ([software_esp32.md](software_esp32.md)). Der STM32 fährt die Motoren, erkennt die Endanschläge am Strom, misst die Position über Umdrehungsimpulse und liest die Sensoren. Bauen und Flashen beschreibt die [Entwickleranleitung](entwickleranleitung.md).

## Projektstruktur

| Pfad | Inhalt |
| --- | --- |
| `src/`, `include/` | Firmware-Module |
| `lib/OneWire/` | Eingebundene OneWire-Bibliothek |
| `lib/Arduino-Temperature-Control-Library/` | Eingebundene DallasTemperature-Bibliothek |
| `lib/DS2482_OneWire/` | Bibliothek für den I2C-Busmaster DS2482, wird nicht eingebunden |
| `bin/v1.0.5/` | Alte Binärdateien |
| `ChangeLog.md` | Änderungshistorie |

## Build

| Umgebung | Board | Hardware | Version |
| --- | --- | --- | --- |
| `STM32_release_C1`, `STM32_release_C2` | `blackpill_f401cc` | C1 oder C2 | `1.4.9`, Build `1` |
| `STM32_development_C1`, `STM32_development_C2` | `blackpill_f401cc` | C1 oder C2 | `1.4.9_Dev`, Build ist die Kompilierzeit |
| `STM32F411_development_C1`, `STM32F411_development_C2` | `blackpill_f411ce` | C1 oder C2 | `1.4.9_Dev` |

`pio run` baut die beiden Release-Umgebungen, alle sechs bauen mit `ststm32@17.0.0`. Eine Release-Umgebung für den F411 gibt es nicht, obwohl unter `releases/STM32/` F411-Dateien liegen.

| Build-Flag | Wirkung |
| --- | --- |
| `HARDWARE_REVISION_C1` | Relais als Multiplexer, `MUX_ON` setzt den Pin auf High |
| `HARDWARE_REVISION_C2` | FETs als Multiplexer, `MUX_ON` setzt den Pin auf Low |
| `commDebug`, `appDebug` | Debug-Ausgaben von Protokoll und Ablauf, auch in den Release-Umgebungen aktiv |
| `motDebug`, `tempDebug` | Debug-Ausgaben von Motor und Sensoren, standardmäßig aus |

## Hardware

Der ESP32 ist über `Serial1` angebunden, die Debug-Konsole über `Serial6`.

| Funktion | Pin | Hinweis |
| --- | --- | --- |
| UART zum ESP32 | PA9 (TX), PA10 (RX) | USART1, im Betrieb 115200 8N1 |
| Debug-Terminal | PA11 (TX), PA12 (RX) | USART6, 115200 |
| Motor-Enable | PA5, PA6, PA7, PB0, PA15, PB3 | L293, je Ausgang ein Ventilpaar |
| Drehrichtung | PA8 | Für alle Motoren gemeinsam |
| Multiplexer | PB1 | Wählt das gerade oder ungerade Ventil des Paars |
| Motornetzteil | PB9 | Open Drain, Low schaltet ein |
| Umdrehungsimpulse | PA4 | Externer Interrupt, steigende Flanke |
| Motorstrom, Referenz | PA0, PA1 | ADC, 138 µA je Digit |
| I2C (EEPROM) | PB6 (SCL), PB7 (SDA) | 24LC64 auf Adresse 0x50 |
| 1-Wire | PB10 | DS18B20 und DS2438 |
| RS485 | PA2, PA3, PB4, PB5 | Nur Testcode, nicht aktiv |
| Status-LED | PC13 | Blinkt im Betrieb etwa alle 3 s kurz |

Ein Ventil wird aus zwei Signalen ausgewählt: Der Enable-Ausgang bestimmt das Paar (Ventile 0/1, 2/3 und so weiter), der Multiplexer das Ventil darin. Deshalb läuft immer nur ein Motor gleichzeitig.

## Architektur

```mermaid
flowchart TD
    ESP["ESP32<br/>Sollwerte, Abfragen"]

    subgraph Haupt["Hauptschleife loop_system"]
        Comm["communication.cpp<br/>Befehle parsen, alle 10 ms"]
        App["app.cpp<br/>Aufgaben je Ventil wählen, alle 10 ms"]
        Temp["owDevices.cpp<br/>1-Wire lesen, alle 10 ms"]
        Eep["eeprom.cpp<br/>verzögert speichern, jede Sekunde"]
        Term["terminal.cpp<br/>Debug-Konsole, alle 100 ms"]
    end

    subgraph ISR["Interrupts"]
        Valve["valve_loop<br/>Ventil-Zustandsautomat, TIM2 alle 10 ms"]
        Cur["TimerHandler0<br/>Strom messen, TIM1 jede ms"]
        Rev["isr_count<br/>Impulse zählen, PA4"]
    end

    Motor["Motoren"]
    Sens["DS18B20, DS2438"]
    Rom["EEPROM 24LC64"]

    ESP <-->|"UART 115200 8N1"| Comm
    Comm --> App
    Comm --> Eep
    App -->|appsetaction| Valve
    Valve --> Motor
    Cur -->|"Endanschlag"| Valve
    Motor -->|Impulse| Rev
    Rev -->|"Ziel erreicht"| Valve
    Valve -->|"Sperre beim Fahren"| Temp
    Temp <--> Sens
    Eep <--> Rom
```

Der entscheidende Punkt ist die Trennung in zwei Ebenen: Die Hauptschleife plant, die Motorsteuerung läuft vollständig in Interrupts. Daten, die beide Ebenen nutzen, werden aus Interrupt-Kontext gelesen und geschrieben.

### Startablauf

1. `setup()` ruft `BootSetup()` auf und öffnet die UART mit 115200 8E1.
2. `BootLoop()` wartet etwa 3 s auf `DEADBEEF`. Kommt es, antwortet die Firmware mit `BEEFIT` und springt in den internen Bootloader bei `0x1FFF0000`.
3. Sonst startet `setup_system()`: Netzteil aus, Terminal, UART mit 8N1, EEPROM lesen, 1-Wire-Suche, `app_setup()`, `valve_setup()`.
4. Die Timer laufen an, dann läuft `loop_system()` endlos.

Der ESP32 erreicht den STM32 erst nach diesen rund 3 s, weil die UART bis dahin mit gerader Parität läuft.

### Takte

| Stelle | Takt | Kontext | Aufgabe |
| --- | --- | --- | --- |
| `TimerHandler0` | 1 ms | TIM1-Interrupt | Strom messen und filtern, Überstrom erkennen |
| `valve_loop` | 10 ms | TIM2-Interrupt | Ventil- und Motor-Zustandsautomat |
| `isr_count` | je Impuls | EXTI-Interrupt | Impulse zählen, bei Ziel stoppen |
| `app_loop`, `communication_loop`, `temperature_loop` | 10 ms | Hauptschleife | Aufgaben, Protokoll, Sensoren |
| `Terminal_Serve` | 100 ms | Hauptschleife | Debug-Konsole |
| `eepromloop` | 1 s | Hauptschleife | Geänderte Daten speichern |
| `app_10s_loop` | etwa 11 s | Hauptschleife | Kalibrierung planen |

## Motorsteuerung

`motor.cpp` hat zwei geschachtelte Automaten. `valve_loop` (Zustände `A_*`) führt eine Aufgabe aus, etwa „öffne Ventil 3 um 20 %“. `motorcycle` (Zustände `M_*`) steuert dafür den Motor und meldet das Ergebnis.

### Position

Der Motor erzeugt Impulse auf PA4, die `isr_count` zählt. Eine Position ist ein Vielfaches davon:

```math
\mathrm{Impulse} = \mathrm{scaler} \cdot \Delta\mathrm{Position}\ (\%)
```

`scaler` ist die Impulszahl je Prozent und kommt aus der Kalibrierung, die Vorgabe ist 89. Beim Erreichen des Ziels stoppt der Interrupt den Motor sofort. Die Fahrten auf 0 % und 100 % laufen immer bis zum Endanschlag, das gleicht aufgelaufene Fehler aus.

### Strom und Endanschlag

Der Strom wird jede Millisekunde gemessen und gefiltert (2 % neuer Wert) und in 1/10 mA geführt. Die ersten 250 ms einer Fahrt zählen nicht, um den Anlaufstrom auszublenden.

| Ereignis | Bedingung | Ergebnis |
| --- | --- | --- |
| Endanschlag | Strom über `mittlerer Strom × Faktor / 10`, Vorgabe Faktor 17 | Motor stoppt sofort, Position 0 oder 100 |
| Überstrom, hart | Über 100 mA | Motor stoppt sofort |
| Überstrom, gezählt | Insgesamt mehr als 10 ms über 60 mA | Motor stoppt sofort |
| Kein Ventil | Länger als 2 s unter 2 mA | Zustand 6 (kein Ventil) |
| Zeitüberschreitung | 120 s Fahrt ohne Ende | Zustand 4 (Fehler) |

`currentbound_low_fac` und `currentbound_high_fac` gelten für die beiden Stromrichtungen. Den mittleren Strom lernt die Firmware bei der Kalibrierung, die Vorgabe sind 20 mA.

### Zustände eines Ventils

Dieser Wert geht im Protokoll an den ESP32. Bit 7 zeigt zusätzlich eine laufende Kalibrierung an.

| Wert | Name | Bedeutung |
| --- | --- | --- |
| 1 | `VLV_STATE_IDLE` | Bereit |
| 2, 3 | `VLV_STATE_OPENING`, `VLV_STATE_CLOSING` | Fährt |
| 4 | `VLV_STATE_FAILED` | Zeitüberschreitung |
| 5 | `VLV_STATE_UNKNOWN` | Noch nicht geprüft |
| 6 | `VLV_STATE_OPENCIR` | Kein Ventil angeschlossen |
| 7 | `VLV_STATE_FULLOPEN` | Soll voll öffnen, etwa zur Montage |
| 8 | `VLV_STATE_PRESENT` | Angeschlossen, Kalibrierung steht an |
| 9 | `VLV_STATE_BLOCKS` | Zu wenige Impulse bei der Kalibrierung |

### Kalibrierung (Lernzyklus)

```mermaid
stateDiagram-v2
    [*] --> Schliessen: staln, Bewegungs- oder Zeitgrenze
    Schliessen --> Oeffnen: Endanschlag
    Oeffnen --> Zurueck: Endanschlag, opening_count merken
    Zurueck --> Pruefen: Endanschlag, closing_count merken
    Pruefen --> Schliessen: Impulse zu wenig, Wiederholung frei
    Pruefen --> Sollposition: sonst
    Sollposition --> [*]
    Schliessen --> [*]: kein Strom oder Timeout
    Oeffnen --> [*]: kein Strom oder Timeout
    Zurueck --> [*]: kein Strom oder Timeout
```

Das Ergebnis sind drei Werte: `scaler = opening_count / 100`, `deadzone_count = closing_count - opening_count` und der gemittelte Strom. Liegt eine Impulszahl unter `noOfMinCounts` (Vorgabe 3000), wiederholt die Firmware den Zyklus bis zu `maxCalibRetries`-mal (Vorgabe 0, beim Start auf 2 begrenzt) und setzt danach den Zustand `VLV_STATE_BLOCKS`.

Die gelernten Werte liegen nur im RAM. Nach jedem Neustart gelten wieder die Vorgaben, bis die erste Kalibrierung gelaufen ist.

Eine Kalibrierung löst aus:

- **Befehl `staln`:** direkt vom ESP32, auch nach Zeitplan aus der Web-UI.
- **Erste Sollwertänderung nach dem Start:** Danach kalibriert die Firmware alle Ventile im Zustand 8. So bleibt der Controller nach dem Einschalten ruhig.
- **Bewegungszahl:** Nach `learning_movements` Fahrten, Vorgabe 2000, einstellbar mit `stlnm`.
- **Zeit:** Nach 7 Tagen, verteilt über die Ventile. Der ESP32 kann das nicht einstellen, `stlnt` nutzt er nicht.

### Ablauf einer Sollwertänderung

`app_loop` prüft bei freiem Automaten immer nur ein Ventil und gibt die erste gefundene Aufgabe an `appsetaction`:

1. Zustand 5: Ventil prüfen (`A_TEST`).
2. Zustand 7: Voll öffnen.
3. Zustand 8 nach der ersten Sollwertänderung: Kalibrieren.
4. Ist und Soll weichen ab: Fahren, bei 0 % und 100 % bis zum Endanschlag. In den Zuständen 4 und 9 fährt das Ventil nicht, die Abweichung wird nur gelöscht.

Das Netzteil geht vor einer Fahrt an, und nach 1 s beginnt die Bewegung. Nach 15 s Leerlauf schaltet die Firmware es wieder ab.

## Sensoren

`owDevices.cpp` nutzt einen Bus an PB10 und trennt die Geräte nach Familiencode. Der Code 0x26 ist ein DS2438 (Spannung), bekannte DS18xxx-Familien sind Temperatursensoren.

| Größe | Maximum | Einheit |
| --- | --- | --- |
| Temperatursensoren | 34 (`MAXONEWIRECNT`) | 1/10 °C |
| Spannungssensoren | 8 (`MAXDS2438CNT`) | 10 mV |

Der Automat fordert fortlaufend Messungen an, wartet die Wandlungszeit plus 200 ms ab und liest dann je Durchlauf einen Sensor. Während ein Motor fährt und 500 ms danach pausiert die Messung, um Störungen zu vermeiden. Ein Ventil ohne Sensor meldet `-500`.

Jedem Ventil lassen sich zwei Sensoren zuordnen. Ihre Adressen liegen im EEPROM. `app_match_sensors` sucht beim Start zu jeder Adresse den Bus-Index. Eine neue Zuordnung per `stvls` wirkt deshalb erst nach `masns` oder einem Neustart auf die gemeldeten Temperaturen.

## EEPROM

`eeprom.cpp` hält eine Kopie in `eep_content`. Nach `eeprom_changed()` schreibt `eepromloop` sie etwa 3 s später. `eepst` meldet dem ESP32, ob alles gespeichert ist, er wartet darauf vor einem Neustart.

Die Daten werden Feld für Feld geschrieben, nicht als Block. Die Adressen ergeben sich aus der Reihenfolge in `eeprom_write_layout`:

| Adresse | Bytes | Inhalt |
| --- | --- | --- |
| 0x0000 | 7 | Marke und Version, nur vom Terminal-Befehl `seteep` genutzt |
| 0x0007 | 1 | `b_slave` |
| 0x0008 | 25 | `descr` |
| 0x0021 | 3 | `OneWireCfg` |
| 0x0024 | 1 + 1 | `currentbound_low_fac`, `currentbound_high_fac` |
| 0x0026 | 2 | `numberOfMovements` |
| 0x0028 | 96 | Erste Sensoren der 12 Ventile, je 8 Byte |
| 0x0088 | 96 | Zweite Sensoren |
| 0x00E8 | 80 | 10 weitere Sensoren |
| 0x0138 | 1 | `startOnPower` |
| 0x0139 | 2 | `noOfMinCounts` |
| 0x013B | 1 | `maxCalibRetries` |

Die Firmware prüft die Marke beim Lesen nicht. Ein leeres EEPROM wird über die Grenzwerte abgefangen:

| Wert | Gültig | Sonst |
| --- | --- | --- |
| `currentbound_*_fac` | 10 bis 40 | 17 |
| `startOnPower` | 0 bis 100 | 30 |
| `numberOfMovements` | 50 bis 65534 | 2000 |
| `noOfMinCounts` | 0 bis 60000 | 3000 |
| `maxCalibRetries` | 0 bis 2 | 2 |

**Neues Feld ergänzen:** Hänge es in `eeprom_write_layout` und `eeprom_read_layout` ans Ende an und ergänze es in `eeprom_layout` (`hardware.h`). So bleiben die Daten vorhandener Geräte lesbar. Das neue Feld liest beim ersten Start 0xFF, sieh deshalb eine Prüfung wie oben vor.

## Protokoll zum ESP32

Die Verbindung läuft mit 115200 8N1. Ein Befehl endet mit `\n` oder `\r\n`, Antworten enden mit `\r\n`.

**Jedes Wort muss mit einem Leerzeichen enden.** Der Parser trennt nur an Leerzeichen, ein Wort ohne folgendes Leerzeichen geht verloren. Richtig ist also `stgtp 3 50 ` und `gvers `.

Die Ventilnummer `x` zählt ab 0. Es gibt höchstens 5 Argumente mit je 29 Zeichen. Befehle mit ungültigen Werten und unbekannte Befehle bekommen keine Antwort.

| Befehl | Zweck | Antwort |
| --- | --- | --- |
| `stgtp x y` | Sollposition 0 bis 100 setzen, wird bei laufender Kalibrierung verworfen | `stgtp` |
| `gtgtp x` | Sollposition lesen | `gtgtp x y` |
| `gvlvd x` | Ventildaten lesen | `gvlvd x pos strom zustand t1 t2 moves open close deadzone retries` |
| `gvlst` | Zustand aller Ventile, ohne Kalibrier-Bit | `gvlst 12 z1,z2,...` |
| `staop x` | Voll öffnen, 255 für alle | `staop` |
| `staln x` | Kalibrieren, 255 für alle angeschlossenen | `staln` |
| `stlnm n`, `gtlnm` | Fahrten bis zur Kalibrierung setzen, lesen | `stlnm`, `gtlnm n` |
| `stlnt n` | Zeit bis zur Kalibrierung in Sekunden, wird nicht gespeichert | `stlnt` |
| `stdet 255` | Alle Ventile neu prüfen | `stdet` |
| `smotc low high start min max` | Motorkennwerte setzen, `low` und `high` 5 bis 50 | `smotc` |
| `gmotc` | Motorkennwerte lesen | `gmotc low high start min max` |
| `stons` | 1-Wire-Suche starten | `stons` |
| `gonec`, `gonec 255` | Anzahl der Temperatursensoren, mit 255 auch die Adressen | `gonec n`, `gonec n id1,id2,...` |
| `goned i` | Temperatursensor lesen | `goned id wert` |
| `gowvc`, `gowvc 255`, `gowvd i` | Dasselbe für Spannungssensoren | Wie oben |
| `gvlon x`, `gvlon 255` | Sensoren eines oder aller Ventile lesen | `gvlon x id1 id2`, `gvlon 12 id,id,...` |
| `stvls x id1 id2` | Sensoren per Adresse zuordnen, Nullen löschen | `stvls x` |
| `stsnx x i`, `stsny x i` | Sensoren per Index zuordnen, nutzt der ESP32 nicht | `stsnx`, `stsny` |
| `masns` | Adressen neu zuordnen | `masns` |
| `gvers` | Version | `gvers 1.4.9_C2 1` |
| `ghwin` | Geräte-ID des Chips | `ghwin id` |
| `eepst` | EEPROM-Zustand | `eepst 1` (frei) oder `eepst 0` |
| `reset` | Neustart, sobald das EEPROM frei ist, nutzt der ESP32 nicht | `reset` |

Sensoradressen haben die Form `28-84-37-94-97-ff-03-23`, also 8 Hex-Bytes in Kleinschreibung.

Die Befehle sind auch in `software_esp32/include/stmApp.h` definiert. Eine Änderung betrifft immer beide Seiten, die Schritte stehen in der [Entwickleranleitung](entwickleranleitung.md).

## Firmware-Update

Das Update steuert der ESP32, den Ablauf aus seiner Sicht beschreibt [software_esp32.md](software_esp32.md). Der STM32 trägt nur den Start bei: Er lauscht nach jedem Reset etwa 3 s mit 115200 8E1 auf `DEADBEEF`, antwortet `BEEFIT` und springt in den ROM-Bootloader. Diese Logik steht in `otasupport.cpp` und `software_esp32/src/stm32.cpp`, beide müssen zusammenpassen.

Ein leerer Chip hat diese Logik noch nicht. Dann muss beim ersten Flashen die Taste BOOT0 gedrückt werden.

## Debug-Terminal

Die Konsole läuft auf USART6 (PA11, PA12) mit 115200 Baud und zeigt die Debug-Ausgaben. Sie nimmt auch Befehle an, darunter viele aus dem Protokoll.

| Befehl | Wirkung |
| --- | --- |
| `learn x` | Ventil kalibrieren |
| `open x y`, `close x y` | Ventil um `y` Prozent fahren |
| `settar x y` | Sollposition setzen, auch während einer Kalibrierung |
| `smux`, `sdir`, `sena` | Multiplexer, Richtung und Enable direkt setzen |
| `stm` | Testmodus ein oder aus |
| `getone` | Sensoren als JSON ausgeben |
| `saveep` | EEPROM speichern lassen |
| `seteep` | Schreibt die EEPROM-Marke und ein Grundlayout, vorsichtig verwenden |

`help` gibt nur eine Überschrift aus, eine Befehlsliste gibt es nicht. Die vollständige Liste steht in `Terminal_Serve` in `terminal.cpp`.

## Auffälligkeiten

Der Build aller sechs Umgebungen ist am 2. November 2026 unter Linux geprüft. Alle übrigen Punkte stammen aus dem Lesen des Codes und sind nicht auf Hardware getestet.

### Fehler im Verhalten

| Stelle | Problem | Folge |
| --- | --- | --- |
| `communication.cpp:268`, ESP32 `stmApp.cpp:1025` | `stgtp` wird bei laufender Kalibrierung verworfen, aber bestätigt. Der ESP32 merkt sich den Wert als gesendet | Das Ventil fährt nach der Kalibrierung auf den alten Wert, bis sich der Sollwert erneut ändert |
| `app.cpp:113`, `communication.cpp:268` | `staln` setzt `calibration`, die Kalibrierung startet aber erst nach der ersten Sollwertänderung, und die wird dann verworfen | Kommt `staln` vor jeder Sollwertänderung nach dem Start, startet sie vermutlich nie und das Ventil nimmt bis zum Neustart keine Sollwerte an. Eine Änderung an einem anderen Ventil löst die Sperre |
| `motor.cpp:645`, `:723` | Nach einer fehlgeschlagenen Kalibrierung läuft `A_SET` weiter und setzt den Zustand auf 1 | `VLV_STATE_BLOCKS` ist nur rund 1 s sichtbar, wenn die Sollposition über 0 liegt. Der ESP32 kann die Meldung verpassen, und das Ventil fährt mit falschem `scaler` weiter |
| `motor.cpp:169`, `communication.cpp:884` | `smotc` nimmt 5 bis 50 an und speichert es, beim Start gelten nur 10 bis 40 | Werte außerhalb wirken bis zum Neustart, danach gilt 17 |
| `owDevices.cpp:204`, `app.cpp:365` | Beide nutzen den Bus-Index aller Geräte, `tempsensors[]` zählt aber nur DS18xxx | Liegt ein DS2438 in der Suchreihenfolge vor einem DS18B20, verschieben sich Temperaturen und Zuordnung |
| `owDevices.cpp:89`, `:98` | Keine Grenzprüfung beim Eintragen | Mehr als 8 DS2438 oder 34 DS18xxx schreiben über das Array-Ende |
| `app.cpp:209` | Der Timeout läuft nur für `calibInProgress` und `connected`. Fällt ein Ventil bei der Kalibrierung aus, bleibt `calibration` gesetzt | Das Ventil nimmt keine Sollwerte an, bis es wieder als angeschlossen erkannt wird oder die Firmware neu startet |
| `app.cpp:210` | Der Timeout beträgt 10 Durchläufe von `app_10s_loop`, rund 110 s | Eine lange Kalibrierung verliert ihr Flag noch während der Fahrt |
| `communication.cpp:525`, `:534` | Fehlerantwort von `gvlon` nutzt das Kürzel `goned` | Der ESP32 wertet sie als Sensordaten |
| `main.cpp:210` | Die Bedingung prüft die Taste auf High, das ist bei `INPUT_PULLUP` der Ruhezustand | Das Terminal zeigt ohne Tastendruck rund 5-mal je Sekunde „Button pressed“ |

### Interrupts

Der Motorautomat läuft im Interrupt, das macht diese Stellen heikel.

| Stelle | Problem | Folge |
| --- | --- | --- |
| `motor.cpp:1156` | `set_motor` ruft `delay(100)` im 10-ms-Interrupt auf | Bei jedem Motorstart blockiert der Interrupt 100 ms und hält die Hauptschleife an |
| `motor.cpp:1206-1207` | `command` wird vor `poschangecmd` gesetzt | Schlägt der Interrupt dazwischen zu, fährt das Ventil mit dem alten Wert. Tauschen der Zeilen behebt das |
| `motor.cpp:1192` | `callback_motorstop` ruft `motorcycle` aus dem EXTI-Interrupt auf, während es auch in `valve_loop` laufen kann | Mögliche Überlagerung, abhängig von den Interrupt-Prioritäten |
| `motor.cpp`, `app.cpp`, `communication.cpp` | Zustand und Position von `myvalvemots` werden von beiden Ebenen ohne Schutz geschrieben, und das Feld ist nicht `volatile` | Mögliche Wettläufe, besonders beim Zustand |

### Speicher

| Stelle | Problem | Folge |
| --- | --- | --- |
| `communication.cpp:188-194` | `availcnt` ist je Aufruf begrenzt, `buflen` aber nicht. Die Prüfung läuft erst nach dem Kopieren | Lange Daten ohne `\n` überschreiben `buffer[1000]` |
| `communication.cpp:178` | `sendbuffer[60]` für `gvlvd` | Bei großen Zählerständen und zwei fehlenden Sensoren wird es knapp, die maximale Antwort braucht rund 61 Byte |
| `communication.cpp:225-233` | Argumente sind lokal und uninitialisiert, `strncpy` schließt zu lange Wörter nicht ab | Überlange Argumente lesen über das Wortende hinaus |

### Zu prüfen

- **UART-Puffer:** `main.cpp` erwähnt einen im Arduino-Core lokal erhöhten TX-Puffer von 1024 Byte, der fehlt in einem frischen Build. Die Defines in `communication.cpp:31` wirken nur in dieser Quelldatei und passen dann nicht zum kompilierten Core. Antworten wie `gvlon 255` mit rund 590 Zeichen blockieren so länger die Hauptschleife.
- **Build-Flags:** Die `build_flags` der Umgebungen ersetzen die aus `[env]`, `-O2` und die Map-Datei greifen also nicht.
- **Debug im Release:** Die Release-Umgebungen setzen `commDebug` und `appDebug`. Die Ausgaben auf `Serial6` kosten Rechenzeit.
- **Kalibrierung nach Zeit:** Sie setzt alle Ventile auf Zustand 8, auch fehlende, blockierte und fehlerhafte. Das ist als erneuter Versuch sinnvoll, wirkt aber wohl eher zufällig.
- **Ungenutzter Code:** `rs485.cpp` ist immer dabei, wird aber nie aufgerufen. `useCan` verweist auf ein fehlendes `mycan.h`, und `ArduinoMenu` wird nirgends eingebunden. `rs485.cpp` nennt außerdem eine lokal geänderte Modbus-Bibliothek.

### Veraltete Dokumentation

**`software.md`:**

- Der Handshake läuft mit 115200 8E1 und etwa 3 s Fenster, nicht mit 9600 und 2 s.
- `gvlvd` hat mehr Felder, und `smotc` mehr Argumente.
- Es fehlen `gvlst`, `gtlnm`, `gowvc`, `gowvd`, `ghwin`, `stdet`, `masns`, `reset` und `eepst`.
- `stsnx` und `stsny` stehen dort als Standard, der ESP32 nutzt aber `stvls`.

**`AGENTS.md`:** Die Beschreibung von `eeprom.cpp` nennt das Struct als maßgeblich. Tatsächlich legt die Schreibreihenfolge in `eeprom_write_layout` das Format fest.
