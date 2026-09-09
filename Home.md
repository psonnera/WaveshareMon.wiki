# WaveshareMon

A small **e-paper glucose monitor** for the bedside table or the desk, built on the
**Waveshare ESP32-S3-ePaper-1.54G** (ESP32-S3, 1.54" four-colour e-paper, 200×200 pixels,
LiPo battery). It shows the current glucose, trend arrow, delta, reading age, a 4-hour graph and
raises high/low alarms.

![WaveshareMon main screen](images/waveshare-main.jpg)

> **Based on [M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon) by Martin
> Lukasek and [M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon).** The colour
> rules, alarm tones and snooze behaviour come from those projects; the screen was redesigned
> for a slow, four-colour e-paper.

## What it does

- **Big value** with a yellow band (warning range) or red band (alarm range), struck through
  when the reading is stale.
- **Trend arrow, delta and age**, a **4-hour graph** with the threshold lines.
- **Alarms** for low/high/no readings on the built-in speaker, with increasing snooze on the
  **BOOT** button.
- **Battery powered**: the e-paper keeps its image without power, so the screen is only
  refreshed when something changes.

## Data sources

Chosen from the Android app during [Device setup](Device-setup):

| Source | How | Page |
|---|---|---|
| **xDrip (Bluetooth)** | The phone is a Bluetooth LE server (*xDrip Open Bluetooth Broadcast*); the device connects to it, bonds once and receives every reading as a push. No Wi-Fi, no cloud. | [xDrip over Bluetooth](xDrip-OBB) |
| **Nightscout (Wi-Fi)** | The device polls your Nightscout site every 5 minutes, and shows IOB/COB on the bottom line. | [Nightscout](Nightscout) |

## What you need

- A **Waveshare ESP32-S3-ePaper-1.54G** board (with or without the optional battery/case).
- A computer with **Chrome or Edge** to flash the firmware from the [Web Flasher](Web-Flasher).
- An **Android phone** with the companion **xDrip OBB** app ([Android app](Android-app)) — it
  is used to configure the device (the board has no buttons for that) and, until xDrip ships
  the Open Bluetooth Broadcast feature, to serve readings from xDrip to the device.
- For Nightscout: a **2.4 GHz Wi-Fi** network and a Nightscout site with an access token.

## Pages

- **[Installing the firmware (Web Flasher)](Web-Flasher)**
- **[The Android app](Android-app)**
- **[Device setup](Device-setup)**
- **[xDrip over Bluetooth](xDrip-OBB)**
- **[Nightscout over Wi-Fi](Nightscout)**
- **[Display, alarms and the BOOT button](Display-and-alarms)**
- **[Troubleshooting](Troubleshooting)**
- **[Building from source](Building-from-source)**

## License & credits

Copyright © 2026 Patrick Sonnerat, released under the **GNU GPL v3**
([full text](https://github.com/psonnera/WaveshareMon/blob/main/LICENSE)).
**Not a medical device** — never rely on it for treatment decisions.

WaveshareMon builds on other free software:

- **[M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon)** by Martin Lukasek
  (GPL v3) — Nightscout data path, alarm tone patterns and snooze behaviour.
- **[M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon)** (GPL v3) — glucose
  state, alarms, configuration and time handling.
- **[xDrip+](https://github.com/NightscoutFoundation/xDrip)** (Nightscout Foundation,
  GPL v3) — the Open Bluetooth Broadcast protocol is designed for it; the trend enum follows
  its conventions.
- **IoT Icon Set 16x16** by Artur Funk (GPL v3) — status-bar icons.

Libraries: [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (Apache-2.0),
[GxEPD2](https://github.com/ZinggJM/GxEPD2) by Jean-Marc Zingg (GPL v3),
[Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) (BSD),
[ArduinoJson](https://arduinojson.org/) (MIT),
[ESP Web Tools](https://esphome.github.io/esp-web-tools/) (Apache-2.0).

The full source code is available at
[github.com/psonnera/WaveshareMon](https://github.com/psonnera/WaveshareMon).
