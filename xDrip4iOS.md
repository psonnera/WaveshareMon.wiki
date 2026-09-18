# xDrip4iOS (Bluetooth, no app needed)

For iPhone users. In this mode the device speaks the **"M5Stack" protocol of xDrip4iOS**
(xdripswift): the app connects to it over Bluetooth and pushes every reading, the trend, the
time and the units. No Android phone is involved at any point: the device is configured from a
computer through its [setup page](Web-setup), then the iPhone takes over. No Wi-Fi, no cloud.
It is the same implementation as in [M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon),
ported to this board.

## 1. Set the device source

From the [browser setup page](Web-setup) (or the Android app, if you have one) choose
**Data source** = *xDrip4iOS (Bluetooth, no app needed)*. No other field is needed: the time,
its zone and the units come from the phone. Save, then leave setup mode (**Setup mode off**,
hold BOOT 3 s, or wait 10 minutes).

From the next start the device calls itself **`M5Stack WaveshareMon-XXXX`** (the app looks for
a name containing *M5Stack*; with any other source the device keeps its normal name) and the
bottom line reads `xDrip4iOS: not paired`.

## 2. Add the device in xDrip4iOS

In xDrip4iOS open **Settings › Bluetooth** (the *Bluetooth devices* list), tap **+** and choose
the type **M5Stack**. Keep the app in the foreground and start the scan: it finds
`M5Stack WaveshareMon-XXXX` and connects. The device then **generates a password and hands it
to the app itself**: nothing to type. The device log says `xDrip4iOS: paired`, the bottom line
turns to `xDrip4iOS: waiting` and the first reading follows.

The password stays on both sides. It is shown on the setup page and in the Android app (the
device info), for the day you need to enter it by hand — for example after the app was
reinstalled. **Reset xDrip4iOS password** (setup page, app, or serial `x4iforget`) clears it;
remove the device in xDrip4iOS and add it again afterwards. The same applies after a factory
reset, an *Erase device* flash or `unbond`: the device then also has a new Bluetooth address,
and the app matches a known device by address.

## What the device receives

- The **value, timestamp and trend** of every reading, as soon as the phone has it.
- The **time and time zone** of the phone: the device clock follows the phone, including
  daylight-saving changes.
- The **units** chosen in xDrip4iOS.
- If you filled them in on the app's M5Stack settings screen: the **Nightscout address and
  token** and the **Wi-Fi network**. They are stored, so switching the source to Nightscout
  later, or a [firmware update](Web-Flasher#updating-later-from-the-app-over-wi-fi), needs no
  typing. The device never uses Wi-Fi in this mode by itself.
- Brightness, rotation and colours the app offers for a real M5Stack are ignored; the
  **power off** command of the app switches the device off (press PWR to start it again).

The device raises its own alarms from its thresholds, snoozed with **BOOT**.

## How it fits the sleep cycle

As with the [Mi Band](Mi-Band-2) mode the device advertises briefly around each expected
reading: it wakes 12 seconds before the next one, the phone connects (iOS keeps a pending
connection open for a known device and reconnects within seconds), authenticates, sends the
reading, and the device sleeps again. Between readings it is not reachable, which is expected.
While the device is awake (setup mode, USB bench) the link stays up; if the phone goes silent
for more than 6 minutes the device nudges it, after 11 minutes it drops the link so that the
phone reconnects cleanly.

## Troubleshooting

- **The app does not find the device.** The device must be awake and advertising: put it in
  setup mode (hold BOOT 3 s) while adding it, and keep xDrip4iOS in the foreground during the
  scan (iOS does not scan for unknown devices in the background).
- **`xDrip4iOS auth FAILED` in the log.** The app holds a different password (reinstalled app,
  another iPhone). Reset the password on the device and add the device again in the app.
- **`xDrip4iOS: waiting` but no reading.** The phone had no new reading to send: xDrip4iOS pushes
  when it receives one from the sensor. Check the app itself has data. (Builds before
  2026-09-18 also stopped advertising while the Android setup app was connected, which kept the
  iPhone out; update the firmware if you see this with the app open.)
- The device shows up as `M5Stack WaveshareMon-XXXX` in every Bluetooth scanner in this mode,
  including the Android app; that is expected.
