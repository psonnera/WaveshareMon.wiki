# Building from source

You don't need to build anything to use WaveshareMon — ready-made binaries are in the
repository's `Binaries/WS_ePaper154G/` folder and on the [Web Flasher](Web-Flasher). This page
is for those who want to compile the firmware or the Android app themselves.

## Firmware

### Requirements

- **Arduino IDE 2.x** or **arduino-cli**.
- The **esp32** board package by Espressif, version **3.3.x** (built with 3.3.11; Boards Manager
  URL `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`).
  The 2.x core no longer builds the firmware.
- Libraries (Library Manager): **NimBLE-Arduino 2.5.x** (built with 2.5.1; 2.3.x does not link
  on the ESP32-C6, 1.x does not compile), **GxEPD2** (tested with 1.6.9; accept its dependencies Adafruit GFX and Adafruit
  BusIO), **ArduinoJson 7**. **mbedTLS** (AES for the Mi Band authentication, TLS for the cloud
  sources) is part of the ESP32 core; nothing to install.

### Board settings

The board is chosen at compile time with one define, which `Scripts\build.ps1 -Target` passes
(`WSMON_BOARD_S3_4C`, the default without any define, `WSMON_BOARD_S3_BW`, `WSMON_BOARD_C6_BW`;
see `Board.h`). In the IDE, add the define for a black-and-white board at the top of
`Board.h` or in a `build_opt.h`.

For the two **ESP32-S3** boards: **Tools → Board → ESP32 Arduino → ESP32S3 Dev Module**, then:

| Option | Value |
|---|---|
| USB CDC On Boot | Enabled |
| USB Mode | Hardware CDC and JTAG |
| Flash Mode | QIO 80MHz |
| Flash Size | 8MB (64Mb) |
| Partition Scheme | 8M with spiffs (3MB APP/1.5MB SPIFFS) |
| PSRAM | OPI PSRAM |

For the **ESP32-C6** board (image built but not yet run on hardware — the author has no C6
board): **ESP32C6 Dev Module**, USB CDC On Boot enabled, Flash Mode QIO,
Flash Size 16MB, Partition Scheme *Custom* with the core's `default_16MB` table (the build script
passes `build.partitions=default_16MB`; in the IDE copy that CSV next to the sketch as
`partitions.csv` — and remove it again before an S3 build).

Get the source (`git clone https://github.com/psonnera/WaveshareMon.git` or the ZIP from the
green **Code** button; keep the folder named `WaveshareMon`), open `WaveshareMon.ino`, pick the
board's port and **Upload**. If the upload fails to find the port after the board resets, use
the `dfu` serial command or hold BOOT while plugging the board in, then upload again. A
configured board sleeps between readings and has no USB port while asleep: press **PWR** or hold
**BOOT** 3 s first, or type `set nosleep 1` on the serial console to keep it awake while you
work (`set nosleep 0` or `sleep` to go back). Compiling takes about a minute, longer than the
awake window of a PWR press: with the IDE, compile first (**Verify**), then wake the board and
upload. `Scripts\build.ps1 -Port COMx` waits for the port after compiling (up to 10 minutes)
and flashes the moment it appears. See
[Web Flasher](Web-Flasher#when-the-port-exists-timing-matters).

### Command line (Windows)

`Scripts\build.ps1` finds arduino-cli (PATH, `%USERPROFILE%\tools\arduino-cli\`, or the one
bundled with the Arduino IDE), compiles with the FQBN above and exports the binaries to
`Binaries\WS_ePaper154G\`:

```
Scripts\build.bat                  test build of the default target (four-colour S3)
Scripts\build.ps1 -Target All      the three images (S3_4C, S3_BW, C6_BW)
Scripts\build.ps1 -Port COM4       build and flash (one target)
Scripts\build.ps1 -Release         build and bump the version file read by the Web Flasher
Scripts\build.ps1 -DebugLevel debug -ExtraFlags "-DCONFIG_BT_NIMBLE_LOG_LEVEL=0"
                                   build with the NimBLE host traces (pairing debugging)
```

See `Scripts/README.md` in the repository for the prerequisites: the core and the libraries go
into `%LOCALAPPDATA%\Arduino15-v3` and `%LOCALAPPDATA%\Arduino15-v3\user`, the directories the
script prefers, so that another project's 2.x core and older libraries can stay in the default
ones (`arduino-cli core install esp32:esp32@3.3.11`, `arduino-cli lib install NimBLE-Arduino
GxEPD2 ArduinoJson`).

**Build number and updates.** `Binaries\WS_ePaper154G\update.inf` holds the build number
(`YYYYMMDDnn`). The script compiles it into the firmware as `WSMON_BUILD`; `-Release` bumps it.
The app compares a connected device's number with the `update.inf` published in the repository
(branch `master`), so a pushed release build is what devices are offered as an update. A
firmware built without the script reports build 0 and is never offered an update automatically,
but the serial `update` command still installs the published build.

### Source layout

| File | Role |
|---|---|
| `WaveshareMon.ino` | setup/loop, BOOT and PWR buttons, Bluetooth bring-up per source |
| `Board.h`, `BoardPower.*` | the three boards: pins, panel type, power switches (GPIO holds on the S3, TCA9554 expander on the C6), deep-sleep wake pins |
| `PowerCycle.*` | wake classification, radio window, deep-sleep scheduling, RTC-memory status |
| `BleObbClient.*` | OBB receiver: scan → connect → bond → Status read → Glucose/Alarm/Status-line subscriptions |
| `BleMiBand.*` | Mi Band 2 emulation: Huami GATT services, AES authentication with xDrip's key, `BG:` alert parsing |
| `BleXdrip4iOS.*` | xDrip4iOS "M5Stack" protocol: password pairing, readings, time and units pushed by the iPhone |
| `BleSetupServer.*` | configuration GATT service used by the app; its JSON builders, config apply and commands are shared with the web page |
| `WebSetup.*`, `WebPage.h` | setup access point, captive portal and the single-page configuration site served in setup mode |
| `OtaUpdate.*` | firmware update from the repository's `Binaries` folder on the app's command |
| `WifiService.*`, `NightscoutClient.*` | Wi-Fi station (cached channel/BSSID fast join) and Nightscout polling |
| `DexcomShareClient.*`, `LibreLinkUpClient.*` | Dexcom Share and LibreLinkUp polling, credential back-off |
| `HttpsClient.*`, `CaRoots.h` | one HTTPS request with the embedded root-certificate bundle (shared by the three Wi-Fi sources) |
| `SessionCache.*` | Dexcom / LibreLinkUp sessions kept in NVS across sleeps and reboots |
| `EpdUi.*` | GxEPD2 + Adafruit GFX rendering of the screen |
| `GlucoseState.*`, `Alarms.*`, `AppConfig.*`, `TimeService.*`, `Log.*`, `DebugInject.*` | glucose history, alarms, settings (NVS), clock/RTC/NTP, log, serial commands |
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

`ui/` holds the home screen (`MainActivity`) and its pages (`ConnectionActivity`,
`SourceActivity`, `DisplayActivity`/`AlarmsActivity` on `PageActivity`, `DeviceActivity`,
`BridgeActivity`), `setup/` the BLE client (`DeviceSetupClient`), the shared `DeviceSession`
and the field definitions (`ConfigFields`, `ConfigForm`), `wifi/` the SSID prefill, its consent
flow and the Nightscout test (`CurrentWifi`, `SsidAutofill`, `NightscoutTest`). In `obb/` the protocol part (`ObbProtocol`, `ObbReading`,
`ObbAlarm`, `OpenBroadcastService`) depends only on the Android framework and is meant to be
moved into xDrip as is; `XdripApi`, the three broadcast receivers, `ObbPrefs` and `BootReceiver`
are app-only plumbing. The Android emulator cannot be used for Bluetooth tests: its virtual
controller advertises but nothing can connect to it.

## Serial console

115200 baud on the USB port. Commands: `bg <mgdl> [angle]`, `demo`, `time <h> <m>`, `status`,
`cfg`, `set <key> <value>` (same keys as the BLE configuration JSON, plus `dbg`, `nosleep`,
`sc`), `setup on|off`, `refresh`, `warn`, `alarm`, `snooze`, `ns`, `dx`, `llu` (fetch now),
`sleep` (end the awake period now), `log`, `btn`, `rtc`, `unbond`, `mbforget`, `poweroff`,
`reboot`, `dfu`, `factory`. The full list with explanations is in the repository README.
