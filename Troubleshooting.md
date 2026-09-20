# Troubleshooting

## The board does not show up as a serial port

- A configured device **sleeps between readings and has no USB port while asleep**. Wake it
  first: press **PWR** shortly (awake for about half a minute) or hold **BOOT** for 3 seconds
  (setup mode, awake for 10 minutes), then connect. On the serial console `set nosleep 1` keeps
  it awake for as long as you work (`set nosleep 0` or `sleep` to resume the cycle). See
  [Power & buttons](Power).
- Use a USB-C **data** cable; many cables are charge-only.
- Unplug the board, **hold BOOT while plugging the cable in**, then release: this forces the
  download mode and the port appears. Flash from there.
- Close any program that could be using the port (Arduino IDE, a serial monitor, another
  browser tab with the flasher).

## The port vanished before the flash started, or the flash stopped half-way

The port only exists while the device is awake, and a short PWR press keeps it awake for about
half a minute. Start the transfer as soon as the port shows up, ideally in the 10 minutes after
a cold boot or after holding BOOT for 3 seconds (see
[Web Flasher](Web-Flasher#when-the-port-exists-timing-matters)). `Scripts\build.ps1 -Port COMx`
waits for the port after compiling and flashes the moment it appears, so wake the board only
once the build says it is waiting. A board whose transfer was interrupted keeps its port (the
ROM bootloader stays up): flash again.

## Pairing prompts

Android asks for the pairing with a **"Pairing request" notification**; opening it shows a
dialog with **Pair**. For the Bluetooth bridge source a second *Pairing request* follows at once
and asks for the **PIN shown on the device's screen**: `PIN 123456` in the setup box of the
status page, or a *Pairing code* page when the device was already showing readings (the code
changes at every boot). The other sources pair with a plain consent, which **Android 11** asks
**twice**. Everything must be done within **30 seconds** of the device connecting — the device
shows `pairing failed` in its log and retries 30 seconds later, and the bridge shows
`bond state … not bonded`.

If you keep missing the window: open the notification shade before pressing **Pairing mode**,
so that the notifications are one tap away.

## The device never connects to the bridge

- The device only looks for the bridge when its source is *xDrip / AAPS through this phone*
  **and** it is not in setup mode with the app connected: disconnect the setup screen.
- The **Bluetooth bridge** must be on (permanent notification on the phone) and, for a first
  contact, **Pairing mode** open: outside the window the bridge drops unknown devices
  (`connect from unbonded … outside pairing window -> dropped` in its log).
- A configured device only scans during its radio window, every 5 minutes. Press **PWR**
  shortly to open one at once.
- Bluetooth must be on and the app must have the Bluetooth (and, on older Android versions,
  Location) permissions.

## Reconnecting asks to pair again

It should not: the bond made with the PIN is authenticated, so the security request Android
sends at every reconnect is answered by encrypting the link with the stored key, and the link is
up within a couple of seconds without any prompt. (A Just Works bond cannot do that: Android asks
for an authenticated link, the device would start a fresh pairing and the phone would drop it
after 30 seconds together with the bond. That is why a device paired by a firmware older than
the passkey pairing drops its old bond at boot and asks to pair once more: put it in setup mode
and pair again.) If a fresh *Pairing request* appears anyway later, the phone has lost the bond —
see the next section.

## The two sides disagree about the bond

If the phone forgot the device (you pressed **Forget**, cleared the Bluetooth data, changed
phone) the device's stored bond is stale: the connection ends with `pairing failed`. Open
**Pairing mode** on the bridge screen again: the device drops the stale bond by itself and
pairs afresh within a minute. The other way round used to be the awkward case: a device that
was factory-reset, flashed with **Erase device** or `unbond`ed had lost its keys while the phone
still held the old bond, and Android silently refused the new pairing until you pressed
**Forget** in its Bluetooth settings. The firmware now avoids it: **after any of those the device
takes a new Bluetooth address** (its name does not change), so the phone sees a new device and
pairs afresh. The old entry stays in the phone's Bluetooth list as a harmless leftover; remove it
whenever you like. The bridge screen's bonded list and the saved device address in the app are
refreshed by scanning and connecting again. Re-flashing *without* Erase device keeps the address
and the bonds, so nothing changes for the phone.

The serial command `unbond` forgets the phone on the device's side without touching the
settings, and reboots the device under a new address.

## xDrip Mi Band: `xDrip: not paired`, `auth FAILED`, `no reading`

- **`xDrip: not paired`** on the bottom line: xDrip has not handed over its key yet. In xDrip,
  *Settings › Smart Watch Features › MiBand* must have **Use MiBand Band** and **Send
  Readings** on and the **Mac address** empty (auto search); then press **Update BG manually**
  once while the device is awake (press **PWR** shortly). The device log shows
  `xDrip: pairing key received`.
- **`xDrip auth FAILED`** in the device log: xDrip's key and the stored one differ (xDrip was
  reinstalled or moved). Press **Forget Mi Band key** in the setup screen (or `mbforget` on the
  serial console), **clear the Mac address in xDrip**, then *Update BG manually* again.
- **`xDrip: no reading`**: the key is stored but xDrip did not push during the last radio
  window. Check that xDrip has a current reading and Bluetooth on; the device retries a minute
  later. If xDrip cannot find the band, its auto search may be looking for the wrong address:
  the device uses a separate address in this mode (see [xDrip Mi Band](Mi-Band-2)); type the
  address from the setup screen's device info into xDrip's **Mac address** field.
- The setup app lists the device as `MI Band 2` in this mode; that is normal.

## Dexcom Share: `bad login`, `no data`

- **`Dexcom: bad login`**: the account, password or region is refused. Use the **sensor user's
  own** Dexcom login (email or phone number), not a follower's, and the right region. The device
  waits 15 minutes before trying again; writing the credentials again lifts the pause.
- **`Dexcom: no data`** although the login works: Dexcom only serves accounts that have **at
  least one follower** — set one up in the Dexcom app (Share on, invite a follower) — or the
  sensor is not uploading. See [Dexcom Share](Dexcom-Share).

## LibreLinkUp: `set ver`, `bad login`, `no patient`

- **`Libre: set ver X.Y.Z`**: Abbott raised the minimum app version. Type `X.Y.Z` into
  **LibreLinkUp app version header** in the setup screen and write.
- **`Libre: bad login`**: the email or password is refused. Use the **follower** account (the
  one of the LibreLinkUp app), not the patient's LibreView login. The device waits 15 minutes
  before trying again.
- **`Libre: no patient`** / **`no patient shares data`**: the follower has no accepted
  connection, or the patient stopped sharing. See [LibreLinkUp](LibreLinkUp).

## `---`, struck-through value, red age

- `---`: no reading received yet.
- Struck through: the reading is older than 15 minutes, flagged stale by xDrip, or was restored
  from memory after a reboot. It clears with the next fresh reading.
- `xDrip: scanning` / `xDrip: not found` on the bottom line means the phone's bridge was not
  reachable: bridge off, Bluetooth off, phone out of range.

## Wi-Fi / Nightscout

See the last section of [Nightscout](Nightscout): `Wi-Fi: network not found` (mistyped SSID or
a 5 GHz-only network — **Device scan** in the app shows what the device sees), `Wi-Fi: wrong
password`, HTTP status in the device log (401 = token refused), URL without trailing slash. A
TLS error in the log means the site's certificate is not signed by one of the embedded root
authorities: switch **Verify TLS certificates** off only as a last resort.

## Firmware update

The app's result dialog and the device log (`update: …`) say why an update stopped:

- **no Wi-Fi configured** — a Bluetooth-source device has no network yet; start the update
  again and fill in the Wi-Fi dialog.
- **network not found**, **wrong password** — as for the Wi-Fi sources: mistyped name, a
  5 GHz-only network, or a wrong password. The app's Wi-Fi dialog accepts a new SSID and password.
- **battery too low, plug USB in** — the install needs 30 % or more on battery.
- **server says 404**, **no connection**, **timeout**, a TLS error — the device could not reach
  GitHub; check that the network has Internet access. A TLS error with **Verify TLS
  certificates** on means a captive portal or a proxy in the way.
- The app's "no result after 6 minutes" or a dropped link: the device carries on by itself.
  Reconnect and check the build number in the device info; a device that restarted is in setup
  mode for 10 minutes and shows up in the **Connection** scan.

A failed download never touches the running firmware: the new image goes to a second flash slot
and the device only switches to it once it is complete.

## Ghost image on the e-paper

Four-colour e-paper can keep a faint ghost of the previous image. Press **Refresh display** in
the setup screen (or wait for the next reading): each refresh clears the panel first.

## Starting over

- **Factory reset** from the setup screen (or the serial command `factory`) clears the settings,
  the device's Bluetooth bonds and the Mi Band key, and reboots into permanent setup mode.
- The Web Flasher's **Erase device** option does the same at flashing time.
- Then **Forget** the device in the bridge's bonded devices list, and clear the Mac address in
  xDrip's Mi Band settings if you used that mode.

## The serial console

For anything else, the USB port is a serial console at **115200 baud** (any terminal, or the
Arduino IDE serial monitor) showing the same log as the app's device log — wake the device
first (see the top of this page). Useful commands: `status` (wake cause, link states, bonds),
`cfg`, `log`, `refresh`, `reboot`, `factory`, `set <key> <value>` (same keys as the
configuration JSON, e.g. `set units 1`), `set nosleep 1` (stay awake) and `sleep` (sleep now),
`unbond` (forget the phone), `mbforget` (forget xDrip's Mi Band key), `x4iforget` (reset the
xDrip4iOS password), `update` / `update check` (firmware update), `ns` / `dx` / `llu` (fetch
now), `bg 123 45` (inject a test reading), `demo`. The full list is in the repository README.
