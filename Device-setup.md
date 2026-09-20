# Device setup

Everything is configured **from the Android app over Bluetooth**, or from any browser through
the device's own Wi-Fi setup page ([Setup from a browser](Web-setup)) — the board has no
navigation buttons. The only controls on the device are the **BOOT** and **PWR** buttons. This
page describes the app; the browser page offers the same settings.

## Setup mode

The device accepts a setup connection only while it is in **setup mode**, during which it
advertises its name (`WaveshareMon-XXXX`, the last four digits come from the Bluetooth
address; `MI Band 2` in Mi Band mode), runs its Wi-Fi setup access point, and the bottom line of
the screen reads `Setup: WaveshareMon-XXXX`. Setup mode is active:

- **permanently** while the device has never been configured (after flashing with *Erase
  device*, or after a factory reset);
- for **10 minutes after every power-on or reboot** (a cold boot, not a wake from sleep);
- after **holding BOOT for 3 seconds** (hold it again for 3 seconds to leave setup mode).

In setup mode the device stays awake instead of sleeping between readings (see
[Power & buttons](Power)); every read or write from the app keeps it awake a minute longer. The
10-minute window closes on schedule even if the phone still holds an idle Bluetooth link (Android
opens one to every bonded device after a phone reboot); only the app's reads and writes extend it. While
the setup app is connected, the Bluetooth link to the bridge is paused: a phone cannot hold both
links at the same time. It resumes as soon as you disconnect.

## Connecting from the app

1. Open **WaveShareMon** and press **Scan**. Devices in setup mode are listed with their name,
   address and signal strength.
2. Tap the device. The app connects, reads the **device info** and then the **configuration**.
3. The configuration is protected: the first time, Android asks to **pair** with the device.
   Confirm the *Pairing request*; a device set to the *xDrip / AAPS through the phone* source
   (the default) then asks for the **6-digit PIN shown on its screen** (`PIN 123456` under the
   setup box), other sources ask a plain consent (twice on Android 11). Both steps within
   30 seconds (see [Troubleshooting](Troubleshooting#pairing-prompts)). The bond is kept, later
   connections need no confirmation.
4. Choose the **Data source**: the screen keeps only the fields that source uses and shows a
   hint for it. Edit the fields and press **Save to device**. Only the changed settings are sent; the
   device saves and applies them at once (Wi-Fi reconnects, the display refreshes).

Passwords and tokens are never read back from the device: the field says *(stored, leave empty
to keep)* when one is saved, an empty field keeps it, a new value replaces it.

Every save also sends the **phone's clock** to the device. This is the only time source
in Mi Band mode (the on-board real-time clock keeps it afterwards); the other sources set the
clock themselves.

## The settings

| Setting | Default | Shown for | Meaning |
|---|---|---|---|
| **Data source** | xDrip / AAPS through this phone | all | *xDrip / AAPS through this phone (Bluetooth)*, *Nightscout (Wi-Fi)*, *xDrip Mi Band (Bluetooth, no app needed)*, *Dexcom Share (Wi-Fi)*, *LibreLinkUp (Wi-Fi)* or *xDrip4iOS (Bluetooth, no app needed)*. See [xDrip over Bluetooth](xDrip-OBB), [Nightscout](Nightscout), [xDrip Mi Band](Mi-Band-2), [Dexcom Share](Dexcom-Share), [LibreLinkUp](LibreLinkUp), [xDrip4iOS](xDrip4iOS). |
| **Display units** | mg/dl | all | mg/dl or mmol/l. Thresholds are entered in the chosen unit. |
| **Device name** | *(empty)* | all | Optional name replacing `WaveshareMon-XXXX` (Bluetooth name and Wi-Fi host name). |
| **Wi-Fi SSID / password** | *(empty)* | Wi-Fi sources | 2.4 GHz network. **Phone's network** fills in the network the phone is on (Android asks for the location permission for that, see [Android app](Android-app)); **Device scan** lists the networks the device itself sees, so a 5 GHz-only network or a typo shows up before anything is written. The password must be 8–63 characters (or empty for an open network). |
| **Nightscout URL / token** | *(empty)* | Nightscout | `https://your-site.example.com` and an access token with the *readable* role (empty when the site needs none). **Test Nightscout** fetches the latest reading from the phone with what you typed, so a wrong address or token is caught before the device tries. The app strips spaces from the address (phone keyboards like to turn a dot into a space). |
| **Dexcom account / password** | *(empty)* | Dexcom Share | The sensor user's own Dexcom login (email or phone number), not a follower's. |
| **Dexcom region** | Outside USA | Dexcom Share | *USA*, *Outside USA* or *Japan* — which Share server the device logs into. |
| **LibreLinkUp email / password** | *(empty)* | LibreLinkUp | A LibreLinkUp **follower** account invited from the patient's LibreLink app. |
| **LibreLinkUp region** | *(empty)* | LibreLinkUp | Empty = found automatically from the login; otherwise `eu`, `us`, `de`, `fr`, `jp`, `ap`, `au`, `ae`, `la`, `ca` or `ru`. |
| **LibreLinkUp app version header** | `4.16.0` | LibreLinkUp | The app version Abbott's servers demand. Raise it when the device shows `Libre: set ver X.Y.Z`. |
| **Verify TLS certificates** | on | Wi-Fi sources | Check the server's certificate against the embedded root bundle (Google Trust Services, GlobalSign, Let's Encrypt, DigiCert, Amazon, USERTrust, Starfield). Turn off only as a last resort. |
| **POSIX time zone** | `CET-1CEST,M3.5.0,M10.5.0/3` | all | Time zone rule for the Wi-Fi sources (the clock comes from NTP) and for Mi Band (the clock comes from the phone at each write). With the Bluetooth bridge and with xDrip4iOS the phone sends its time and zone. |
| **Show OBB status line** | off | through this phone | Subscribe to the bridge's optional status line (IOB/COB) and show it on the bottom line. |
| **Yellow below / above** | 70 / 180 | all | Outside this range the value gets a **yellow** band and the graph shows yellow lines. |
| **Red below / above** | 55 / 250 | all | Outside this range the band and the graph dots are **red**. |
| **Alarms enabled** | on | all | Master switch for the sounds below. |
| **Warning low / high** | 70 / 180 | all | Sounds the short *warning* beeps. |
| **Alarm low / high** | 55 / 250 | all | Sounds the long *alarm* tone. |
| **No readings warning (min)** | 15 | all | Warns when no reading arrived for this long (the value reads `---` from 12 minutes). |
| **Warning / alarm volume** | 30 / 80 | all | 0–100. |
| **Alarm repeat (min)** | 5 | all | An active alarm sounds again after this delay until snoozed or cleared (the device wakes for it). |
| **Snooze (min)** | 30 | all | Duration of one BOOT press; repeated presses multiply it. |
| **24-hour clock** | on | all | Time format of the reading time in the top-left corner. |
| **Date day.month** | on | all | Date format (d.m. or m/d). |

Colours and alarms are described in [Display, alarms and the buttons](Display-and-alarms).

## Commands

The command buttons act immediately on the device: **Refresh display**, **Snooze**, **Test
warning** and **Test alarm** (play the sounds at the configured volumes), **Setup mode off**,
**Forget Mi Band key** (drops the key xDrip handed over; clear the MAC in xDrip too, see
[xDrip Mi Band](Mi-Band-2)), **Reset xDrip4iOS password** (the next iPhone gets a fresh one, see
[xDrip4iOS](xDrip4iOS)), **Update firmware** (see
[Web Flasher → Updating later](Web-Flasher#updating-later-from-the-app-over-wi-fi)), **Reboot**
and **Factory reset** (clears all settings and Bluetooth bonds, gives the device a new Bluetooth address so phones pair afresh, then reboots into permanent
setup mode).

## Device info and log

**Device info** shows the firmware version, name, battery percentage and voltage, Wi-Fi state
and address, the data source, the Bluetooth link state, the last glucose value with its age, the
uptime, the number of wakes since the last power-on and what caused the current one (boot, timer,
BOOT or PWR button), the Bluetooth address, the firmware build number and the state of a firmware
update, in Mi Band mode whether xDrip's key is stored and the link state (*not paired*,
*waiting*, *auth*, *connected*), and in xDrip4iOS mode the link state and the password the
device handed to the app. The **device log** streams the
same messages as the serial console (wakes, connections, readings, alarms), stamped with the
local time — the first place to look when something does not work.

## After the setup

Leave setup mode (**Setup mode off**, hold BOOT 3 s, or wait 10 minutes): the device then starts
its sleep/wake cycle. Then:

- **xDrip / AAPS through this phone**: press **Bluetooth bridge** and follow
  [xDrip over Bluetooth](xDrip-OBB) to pair the device with the phone.
- **xDrip Mi Band**: set up xDrip's Mi Band feature as described in [xDrip Mi Band](Mi-Band-2).
- **xDrip4iOS**: add the device in xDrip4iOS as described in [xDrip4iOS](xDrip4iOS).
- **Nightscout, Dexcom Share, LibreLinkUp**: the device connects to Wi-Fi as soon as the
  configuration is written and shows the first reading after the login; see
  [Nightscout](Nightscout), [Dexcom Share](Dexcom-Share), [LibreLinkUp](LibreLinkUp).
