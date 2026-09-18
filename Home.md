# WaveshareMon

A small **e-paper glucose monitor** for the bedside table or the desk, built on the Waveshare
1.54" e-paper boards (200×200 pixels, LiPo battery): the **ESP32-S3-ePaper-1.54G** (four-colour
panel), the **ESP32-S3-ePaper-1.54** (black and white) and the **ESP32-C6-ePaper-1.54** (black
and white, ESP32-C6). It shows the current glucose, trend arrow, delta, reading age, a 2-hour
graph and raises high/low alarms. One firmware image per board, same features on all three; on
the black-and-white panels the yellow warning band becomes a light dot pattern and the red alarm
band white-on-black, and the screen refreshes in 2 s instead of 20.

> **Board status.** The two ESP32-S3 boards are the ones the firmware is developed and tested
> on. The **ESP32-C6 image is built from the same code but has not run on a C6 board yet** (the
> author has none): it is published for early adopters, and reports are welcome on the
> [issue tracker](https://github.com/psonnera/WaveshareMon/issues).

![WaveshareMon main screen](images/waveshare-main.jpg)

> **Based on [M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon) by Martin
> Lukasek and [M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon).** The colour
> rules, alarm tones and snooze behaviour come from those projects; the screen was redesigned
> for a slow, four-colour e-paper.

## What it does

- **Big value** with a yellow band (warning range) or red band (alarm range), struck through
  when the reading is stale.
- **Trend arrow, delta and age**, a **2-hour graph** with the threshold lines.
- **Alarms** for low/high/no readings on the built-in speaker, with increasing snooze on the
  **BOOT** button.
- **Battery powered**: the device sleeps between readings and wakes every 5 minutes for a few
  seconds to fetch the next one; the e-paper keeps its image without power, so the screen is
  only refreshed when something changes. See [Power & buttons](Power).

## Data sources

Chosen from the Android app during [Device setup](Device-setup):

| Source | How | Page |
|---|---|---|
| **xDrip / AAPS through the phone (Bluetooth)** | The phone is a Bluetooth LE server (*xDrip Open Bluetooth Broadcast*: the app's *Bluetooth bridge*, fed by xDrip or AndroidAPS); the device connects to it, bonds once and receives every reading as a push. No Wi-Fi, no cloud. | [xDrip over Bluetooth](xDrip-OBB) |
| **Nightscout (Wi-Fi)** | The device polls your Nightscout site every 5 minutes, and shows IOB/COB on the bottom line. | [Nightscout](Nightscout) |
| **xDrip Mi Band (Bluetooth, no app needed)** | The device poses as a *Mi Band 2*; xDrip's built-in Mi Band support pushes every reading to it. Nothing but xDrip runs on the phone. | [xDrip Mi Band](Mi-Band-2) |
| **Dexcom Share (Wi-Fi)** | The device logs into Dexcom Share with the sensor user's own account and polls the latest values. | [Dexcom Share](Dexcom-Share) |
| **LibreLinkUp (Wi-Fi)** | The device logs into LibreLinkUp with a follower account and polls the latest value. | [LibreLinkUp](LibreLinkUp) |
| **xDrip4iOS (Bluetooth, no app needed)** | For iPhones: the device speaks the *M5Stack* protocol of xDrip4iOS, which pushes every reading to it. Set up from a computer, no Android phone at all. | [xDrip4iOS](xDrip4iOS) |

## What you need

- One of the three **Waveshare 1.54" e-paper boards** above (with or without the optional battery/case; see [Battery](Battery) before plugging a cell in).
- A computer with **Chrome or Edge** to flash the firmware from the [Web Flasher](Web-Flasher),
  or an Android phone with a USB-OTG cable: the app's **Install firmware (USB)** flashes the
  board too ([Web Flasher → From an Android phone](Web-Flasher#from-an-android-phone)).
- To configure it (the board has no buttons for that): either an **Android phone** with the
  companion **WaveShareMon** app ([Android app](Android-app)), or **any browser** — the device
  opens a Wi-Fi setup page while in setup mode ([Setup from a browser](Web-setup)). The
  *through the phone* source needs the Android app in any case: its Bluetooth bridge relays the
  readings of xDrip or AndroidAPS. iPhone users take the [xDrip4iOS](xDrip4iOS) source.
- For the Wi-Fi sources: a **2.4 GHz Wi-Fi** network and a Nightscout site with an access
  token, a Dexcom account with at least one follower, or a LibreLinkUp follower account.

## Pages

- **[Installing the firmware (Web Flasher)](Web-Flasher)**
- **[The Android app](Android-app)**
- **[Setup from a browser](Web-setup)**
- **[Device setup](Device-setup)**
- **[xDrip over Bluetooth](xDrip-OBB)**
- **[xDrip Mi Band](Mi-Band-2)**
- **[Nightscout over Wi-Fi](Nightscout)**
- **[Dexcom Share](Dexcom-Share)**
- **[LibreLinkUp](LibreLinkUp)**
- **[xDrip4iOS](xDrip4iOS)**
- **[Display, alarms and the buttons](Display-and-alarms)**
- **[Power & buttons](Power)**
- **[Battery](Battery)** (polarity, which cell fits)
- **[Troubleshooting](Troubleshooting)**
- **[Building from source](Building-from-source)**

## License & credits

Copyright © 2026 Patrick Sonnerat, released under the **GNU GPL v3**
([full text](https://github.com/psonnera/WaveshareMon/blob/master/LICENSE)).
**Not a medical device** — never rely on it for treatment decisions.

WaveshareMon builds on other free software:

- **[M5_NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon)** by Martin Lukasek
  (GPL v3) — Nightscout data path, alarm tone patterns and snooze behaviour.
- **[M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon)** (GPL v3) — glucose
  state, alarms, configuration, time handling and the Mi Band 2 emulation.
- **[xDrip+](https://github.com/NightscoutFoundation/xDrip)** (Nightscout Foundation,
  GPL v3) — the Open Bluetooth Broadcast protocol is designed for it; the trend enum follows
  its conventions; the Mi Band protocol follows its Mi Band code (the Huami protocol was
  reverse-engineered by the [Gadgetbridge](https://gadgetbridge.org/) project).
- **IoT Icon Set 16x16** by Artur Funk (GPL v3) — status-bar icons.
- The Dexcom Share and LibreLinkUp clients follow the endpoints used by
  [pydexcom](https://github.com/gagebenne/pydexcom), share2nightscout-bridge and
  [nightscout-librelink-up](https://github.com/timoschlueter/nightscout-librelink-up).

Libraries: [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (Apache-2.0),
[GxEPD2](https://github.com/ZinggJM/GxEPD2) by Jean-Marc Zingg (GPL v3),
[Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) (BSD),
[ArduinoJson](https://arduinojson.org/) (MIT), mbedTLS (Apache-2.0, part of ESP-IDF),
[ESP Web Tools](https://esphome.github.io/esp-web-tools/) (Apache-2.0).

The full source code is available at
[github.com/psonnera/WaveshareMon](https://github.com/psonnera/WaveshareMon).
