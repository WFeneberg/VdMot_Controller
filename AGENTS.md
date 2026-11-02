# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Firmware for a controller driving up to 12 HmIP-VdMot actuators (or other DC motor valves) on custom hardware, offline with no cloud. Two MCUs, each a separate PlatformIO project: `software_stm32/` (BlackPill, motors and sensors) and `software_esp32/` (WT32-ETH01, network and UI). User-facing interfaces (JSON, MQTT, STM32 commands) are documented in `software.md`; flashing in `assembly_kit/installation.md`.

## Commands

Run `pio` from inside the respective project directory. Both are also used through the VS Code PlatformIO extension.

```bash
# ESP32: no default_envs, so without -e both envs build
cd software_esp32
pio run -e wt32-eth01_dev        # or wt32-eth01_release
pio run -e wt32-eth01_dev -t upload --upload-port <port>   # ini hardcodes COM4; needs jumper X22 and a USB-UART adapter

# STM32: default_envs builds STM32_release_C1 and STM32_release_C2
cd software_stm32
pio run
pio run -e STM32_development_C2  # other envs: STM32_{development,release}_C{1,2}, STM32F411_development_C{1,2}
pio run -e STM32_development_C2 -t upload   # upload_protocol = jlink
```

There are no unit tests or lint config for the firmware (`software_esp32/test/` holds only the PlatformIO README, `test/test_logs.txt` is captured motor logs). Verification means building every affected env, then testing on hardware.

Both `platform` versions are pinned on purpose (`espressif32@6.1.0`, `ststm32@17.0.0`); newer ones break the build. The ESP32 image currently exceeds the 1280 KB app partition, so `pio run` fails at `checkprogsize` after linking. For local builds, uncomment `board_build.partitions = min_spiffs.csv`, but do not commit it, because it changes the flash layout (see `docs/entwickleranleitung.md`).

### Generated web assets

Do not hand-edit these; change the source and regenerate.

- **Main web UI**: edit `software_esp32/web_pages_source/h/`, then run `./zz.sh` from `web_pages_source/`. It gzips into `web_pages/` and packs them into `src/tfs_data.c` (compiled into the firmware, served with `Content-Encoding: gzip`). It calls `mktfs`, and only `mktfs.exe` is checked in, so it needs Windows or an equivalent shell. New files must be added to the gzip list in `zz.sh`.
- **ESP32 OTA page**: edit `software_esp32/WebUpdateEsp/ui/src/` (Vue 2), then `npm run build` in `ui/`, which writes `include/WT32UpdateWebpage.h`. `WebUpdateEsp/` is a modified copy of ElegantOTA.

## Architecture

```
MQTT / JSON HTTP / Web UI
          |
   ESP32 (WT32-ETH01)  -- config in NVS, PI control, OTA, syslog, Pushover/mail
          |  UART, 115200 8N1, line-based text commands
   STM32 (BlackPill)   -- motors, current and back-EMF, 1-wire, EEPROM
          |
   valves, DS18B20 / DS2438 sensors
```

### ESP32-to-STM32 protocol

Commands are 5-character mnemonics plus space-separated arguments, and answers echo the mnemonic. They are defined twice: `APP_PRE_*` in `software_stm32/include/communication.h` and `software_esp32/include/stmApp.h`. Changing a command means changing both, plus `software_stm32/src/communication.cpp`, `software_esp32/src/stmApp.cpp`, and the table in `software.md`.

On the ESP32, `StmApp` queues outgoing commands (`app_cmd` pushes to `Queue`) and `app_loop` sends one at a time, clearing `cmd_buffer` once the matching answer has been parsed in `app_check_data`. Do not write to `UART_STM32` directly.

The firmwares are versioned independently. `minFirmwareSTMRequired` in the ESP32 `platformio.ini` is compared with the STM32's `gvers` answer, so a protocol change needing newer STM32 firmware must raise it.

### ESP32 firmware (`software_esp32`)

Single-threaded cooperative: `loop()` only calls `taskManager.runLoop()`, and all periodic work is scheduled in `VdmTask` (network check 1 s, app loop 100 ms, MQTT at the configured interval, services 60 s, one PI task per valve). Avoid blocking in tasks. Modules are global singletons (`VdmConfig`, `VdmNet`, `StmApp`, `VdmTask`, `Services`, `Stm32`, `Web`, `PiControl[]`).

- `VdmConfig`: `configFlash` struct persisted to NVS via `Preferences`. New settings need a default, read, write, and JSON handling.
- `VdmNet`: Ethernet/WiFi selection and bring-up, and it drives the MQTT broker connection.
- `ServerServices.cpp`: HTTP routes; `/cmd` dispatches actions through a name/function-pointer table. `web.cpp` builds the JSON responses by string concatenation.
- `mqtt.cpp`: topics and Home Assistant discovery.
- `PIControl`: optional per-valve temperature control that sets valve targets.
- `stm32.cpp` / `stm32ota.cpp`: STM32 flashing. `startStm32Ota` disables the app and MQTT tasks because OTA takes over the shared UART.

### STM32 firmware (`software_stm32`)

`BootLoop()` (`otasupport.cpp`) runs first, then `loop_system()` in `main.cpp` polls 1 s, 100 ms and 10 ms slots based on `millis()`. `valve_loop` (`motor.cpp`) is different: it runs from a 10 ms hardware timer interrupt (`ITimer1`), so state it shares with the main loop is touched from ISR context.

- `motor.cpp`: valve state machine, learning cycle, endstop detection by current, position by back-EMF revolution counting (`isr_count`). `VLV_STATE_*` values travel over the protocol to the ESP32.
- `app.cpp`: per-valve logic between commands and motor actions.
- `communication.cpp`: command parser. `terminal.cpp`: debug terminal on `Serial6`.
- `eeprom.cpp`: persists the `eeprom_layout` struct from `hardware.h`; its layout defines what is stored, so changing fields affects existing devices.
- `owDevices.cpp` / `DS2438.cpp`: 1-wire. `lib/` contains vendored, possibly modified libraries.

Hardware revisions are selected by build flag: `HARDWARE_REVISION_C1` (relay) vs `HARDWARE_REVISION_C2` (FETs, inverted MUX logic) in `hardware.h`. C3 boards are also referred to in the docs as relay-free.

### STM32 OTA handshake

The ESP32 cannot reach BOOT0 on the BlackPill. It resets the STM32 and switches the UART to 8E1, sends `DEADBEEF` within the STM32's startup window, gets `BEEFIT`, and the STM32 jumps to its internal bootloader. `software.md` says 9600 baud, but the code uses 115200 8E1 (`otasupport.cpp`), so trust the code. Both sides must stay in sync: `software_esp32/src/stm32.cpp` and `software_stm32/src/otasupport.cpp`.

## Releasing

- Versions live in each `platformio.ini` (`[common]` on ESP32, `[version]` on STM32), with a `_Dev` variant used by development envs.
- Each firmware has its own `ChangeLog.md`, using `## [x.y.z]` with `Added/Changed/Fixed` entries in the form `Area : text`.
- Built binaries are committed under `releases/WTH32/<version>/` and `releases/STM32/<version>/`.
- Web UI changes need `tfs_data.c` regenerated before the build.
