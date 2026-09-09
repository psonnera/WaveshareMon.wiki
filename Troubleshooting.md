# Troubleshooting

## The board does not show up as a serial port

- Use a USB-C **data** cable; many cables are charge-only.
- Unplug the board, **hold BOOT while plugging the cable in**, then release: this forces the
  download mode and the port appears. Flash from there.
- Close any program that could be using the port (Arduino IDE, a serial monitor, another
  browser tab with the flasher).

## Pairing prompts

Android asks for the pairing consent with a **"Pairing request" notification**; opening it shows
a dialog with **Pair**. On **Android 11** the consent is asked **twice**: right after the first
*Pair*, a second *Pairing request* notification appears and must be confirmed as well. Both
must be done within **30 seconds** of the device connecting — the device shows `pairing failed`
in its log and retries 30 seconds later, and the app shows `bond state … not bonded`.

If you keep missing the window: open the notification shade before pressing **Pairing mode**,
so that the notifications are one tap away.

## The device never connects to the app

- The device only looks for the server when its source is *OBB* **and** it is not in setup
  mode with the app connected: disconnect the setup screen.
- The **OBB server** must be on (permanent notification on the phone) and, for a first
  contact, **Pairing mode** open: outside the window the app drops unknown devices
  (`connect from unbonded … outside pairing window -> dropped` in its log).
- Bluetooth must be on and the app must have the Bluetooth (and, on older Android versions,
  Location) permissions.

## The two sides disagree about the bond

If the phone forgot the device (you pressed **Forget**, cleared Bluetooth data, changed phone)
the device's stored bond is stale: every connection ends with `pairing failed` after 30 s. The
device drops its stale bond after such a failure and pairs afresh at the next **Pairing mode**.
Conversely, if the device was factory-reset while the phone still lists it, **Forget** it in the
app (or in the phone's Bluetooth settings) before pairing again, otherwise Android silently
refuses the new pairing and removes the old bond only after a timeout.

## `---`, struck-through value, red age

- `---`: no reading received yet.
- Struck through: the reading is older than 15 minutes, flagged stale by xDrip, or was restored
  from memory after a reboot. It clears with the next fresh reading.
- `xDrip: scanning` on the bottom line means the phone's server is not reachable: app stopped,
  Bluetooth off, phone out of range.

## Wi-Fi / Nightscout

See the last section of [Nightscout](Nightscout): `Wi-Fi: failed` (wrong password or 5 GHz
network), HTTP status in the device log (401 = token refused), URL without trailing slash.

## Ghost image on the e-paper

Four-colour e-paper can keep a faint ghost of the previous image. Press **Refresh display** in
the setup screen (or wait for the next reading): each refresh clears the panel first.

## Starting over

- **Factory reset** from the setup screen (or the serial command `factory`) clears the settings
  and the device's Bluetooth bonds and reboots into permanent setup mode.
- The Web Flasher's **Erase device** option does the same at flashing time.
- Then **Forget** the device in the app's bonded devices list.

## The serial console

For anything else, the USB port is a serial console at **115200 baud** (any terminal, or the
Arduino IDE serial monitor) showing the same log as the app's device log. Useful commands:
`status`, `cfg`, `log`, `refresh`, `reboot`, `factory`, `set <key> <value>` (same keys as the
configuration JSON, e.g. `set units 1`), `bg 123 45` (inject a test reading), `demo`.
