# Building from source

You don't need to build anything to use WaveshareMon — ready-made binaries are in the
repository's `Binaries/WS_ePaper154G/` folder and on the [Web Flasher](Web-Flasher). This page
is for those who want to compile the firmware or the Android app themselves.

## Firmware

### Requirements

- **Arduino IDE 2.x** or **arduino-cli**.
- The **esp32** board package by Espressif, version **2.0.16** (Boards Manager URL
  `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`).
  The 3.x core is not used yet.
- Libraries (Library Manager): **NimBLE-Arduino 2.x** (tested with 2.3.2 — 1.x does not
  compile), **GxEPD2** (tested with 1.6.9; accept its dependencies Adafruit GFX and Adafruit
  BusIO), **ArduinoJson 7**.

### Board settings

**Tools → Board → ESP32 Arduino → ESP32S3 Dev Module**, then:

| Option | Value |
|---|---|
| USB CDC On Boot | Enabled |
| USB Mode | Hardware CDC and JTAG |
| Flash Mode | QIO 80MHz |
| Flash Size | 8MB (64Mb) |
| Partition Scheme | 8M with spiffs (3MB APP/1.5MB SPIFFS) |
| PSRAM | OPI PSRAM |

Get the source (`git clone https://github.com/psonnera/WaveshareMon.git` or the ZIP from the
green **Code** button; keep the folder named `WaveshareMon`), open `WaveshareMon.ino`, pick the
board's port and **Upload**. If the upload fails to find the port after the board resets, use
the `dfu` serial command or hold BOOT while plugging the board in, then upload again.

### Command line (Windows)

`Scripts\build.ps1` finds arduino-cli (PATH, `%USERPROFILE%\tools\arduino-cli\`, or the one
bundled with the Arduino IDE), compiles with the FQBN above and exports the binaries to
`Binaries\WS_ePaper154G\`:

```
Scripts\build.bat                  test build
Scripts\build.ps1 -Port COM4       build and flash
Scripts\build.ps1 -Release         build and bump the version file read by the Web Flasher
Scripts\build.ps1 -DebugLevel debug -ExtraFlags "-DCONFIG_BT_NIMBLE_LOG_LEVEL=0"
                                   build with the NimBLE host traces (pairing debugging)
```

See `Scripts/README.md` in the repository for the prerequisites (`arduino-cli core install
esp32:esp32@2.0.16`, `arduino-cli lib install NimBLE-Arduino GxEPD2 ArduinoJson`).

### Source layout

| File | Role |
|---|---|
| `WaveshareMon.ino` | setup/loop, BOOT button, setup-mode window |
| `BleObbClient.*` | OBB receiver: scan → connect → bond → Status read → Glucose/Alarm/Status-line subscriptions |
| `BleSetupServer.*` | configuration GATT service used by the app |
| `WifiService.*`, `NightscoutClient.*` | Wi-Fi station and Nightscout polling |
| `EpdUi.*` | GxEPD2 + Adafruit GFX rendering of the screen |
| `GlucoseState.*`, `Alarms.*`, `AppConfig.*`, `TimeService.*`, `Log.*`, `DebugInject.*` | glucose history, alarms, settings (NVS), clock/RTC, log, serial commands |
| `Audio.*`, `Battery.*` | ES8311 codec + I2S tones, LiPo voltage |
| `docs/xdrip-open-bluetooth-broadcast.md` | the OBB protocol specification |

## Android app

`Android/xDripOBB` is a plain Java Android project (minSdk 26, compileSdk 36, Gradle 8.14,
AGP 8.13). It needs the Android SDK and a JDK 17 or newer; `gradle.properties` pins
`org.gradle.java.home` to a local JDK 21 path — adjust or remove that line.

```
cd Android/xDripOBB
gradlew.bat assembleDebug testDebugUnitTest
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The OBB server code (`obb/` package: `ObbProtocol`, `ObbReading`, `ObbAlarm`,
`OpenBroadcastService`) depends only on the Android framework and has JUnit tests; it is meant
to be moved into xDrip as is. The Android emulator cannot be used for Bluetooth tests: its
virtual controller advertises but nothing can connect to it.

## Serial console

115200 baud on the USB port. Commands: `status`, `cfg`, `set <key> <value>` (same keys as the
BLE configuration JSON), `bg <mgdl> [angle]`, `demo`, `time <h> <m>`, `setup on|off`,
`refresh`, `warn`, `alarm`, `snooze`, `ns`, `log`, `reboot`, `dfu`, `factory`.
