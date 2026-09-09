# Device setup

Everything is configured **from the Android app over Bluetooth** — the board has no navigation
buttons and no web page. The only control on the device is the **BOOT** button.

## Setup mode

The device accepts a setup connection only while it is in **setup mode**, during which it
advertises its name (`WaveshareMon-XXXX`, the last four digits come from the Bluetooth
address) and the bottom line of the screen reads `Setup: WaveshareMon-XXXX`. Setup mode is
active:

- **permanently** while the device has never been configured (after flashing with *Erase
  device*, or after a factory reset);
- for **10 minutes after every power-on or reboot**;
- after **holding BOOT for 3 seconds** (hold it again for 3 seconds to leave setup mode).

While the setup app is connected, the Bluetooth link to xDrip is paused: a phone cannot hold
both links at the same time. It resumes as soon as you disconnect.

## Connecting from the app

1. Open **xDrip OBB → WaveshareMon device setup** and press **Scan**. Devices in setup mode
   are listed with their name, address and signal strength.
2. Tap the device. The app connects, reads the **device info** and then the **configuration**.
3. The configuration is protected: the first time, Android asks to **pair** with the device.
   Confirm the *Pairing request* — on Android 11 it asks **twice** in a row, and both prompts
   must be confirmed within 30 seconds (see [Troubleshooting](Troubleshooting#pairing-prompts)).
   The bond is kept, later connections need no confirmation.
4. Edit the fields and press **Write config**. Only the changed settings are sent; the device
   saves and applies them at once (Wi-Fi reconnects, the display refreshes).

The Wi-Fi password and the Nightscout token are never read back from the device: an empty field
keeps the stored secret, a new value replaces it.

## The settings

| Setting | Default | Meaning |
|---|---|---|
| **Data source** | OBB (BLE from xDrip) | *OBB (BLE from xDrip)* or *Nightscout (Wi-Fi)*. See [xDrip over Bluetooth](xDrip-OBB) and [Nightscout](Nightscout). |
| **Display units** | mg/dl | mg/dl or mmol/l. Thresholds are entered in the chosen unit. |
| **Device name** | *(empty)* | Optional name replacing `WaveshareMon-XXXX` (Bluetooth name and Wi-Fi host name). |
| **Wi-Fi SSID / password** | *(empty)* | 2.4 GHz network for the Nightscout source. |
| **Nightscout URL / token** | *(empty)* | `https://your-site.example.com` and an access token with the *readable* role. |
| **POSIX time zone** | `CET-1CEST,M3.5.0,M10.5.0/3` | Time zone rule used with Nightscout (the clock then comes from NTP). With xDrip the phone sends its time and zone. |
| **Show OBB status line** | off | Subscribe to xDrip's optional status line (IOB, basal…) and show it on the bottom line. |
| **Yellow below / above** | 70 / 180 | Outside this range the value gets a **yellow** band and the graph shows yellow lines. |
| **Red below / above** | 55 / 250 | Outside this range the band and the graph dots are **red**. |
| **Alarms enabled** | on | Master switch for the sounds below. |
| **Warning low / high** | 70 / 180 | Sounds the short *warning* beeps. |
| **Alarm low / high** | 55 / 250 | Sounds the long *alarm* tone. |
| **No readings warning (min)** | 30 | Warns when no reading arrived for this long. |
| **Warning / alarm volume** | 30 / 80 | 0–100. |
| **Alarm repeat (min)** | 5 | An active alarm sounds again after this delay until snoozed or cleared. |
| **Snooze (min)** | 30 | Duration of one BOOT press; repeated presses multiply it. |
| **24-hour clock** | on | Time format of the reading time in the top-left corner. |
| **Date day.month** | on | Date format (d.m. or m/d). |

Colours and alarms are described in [Display, alarms and the BOOT button](Display-and-alarms).

## Commands

The command buttons act immediately on the device: **Refresh display**, **Snooze**, **Test
warning** and **Test alarm** (play the sounds at the configured volumes), **Setup mode off**,
**Reboot** and **Factory reset** (clears all settings and Bluetooth bonds, then reboots into
permanent setup mode).

## Device info and log

**Device info** shows the firmware version, name, battery percentage and voltage, Wi-Fi state
and address, the data source, the Bluetooth link state, the last glucose value with its age and
the uptime. The **device log** streams the same messages as the serial console (connections,
readings, alarms) — the first place to look when something does not work.

## After the setup

- **xDrip source**: leave setup mode (or wait for it to time out) and follow
  [xDrip over Bluetooth](xDrip-OBB) to pair the device with the phone's glucose server.
- **Nightscout source**: the device connects to Wi-Fi as soon as the configuration is written
  and shows the first reading within a few seconds; see [Nightscout](Nightscout).
