# Power & buttons

A configured device does not run continuously. It **deep-sleeps** between readings and wakes
every 5 minutes for a short **radio window**: it fetches the latest reading, redraws the
e-paper only if something changed, and sleeps again. The e-paper keeps its image without power,
so a sleeping device looks exactly like a running one.

## The cycle

| Source | Radio window | Wakes |
|---|---|---|
| xDrip / AAPS through the phone (bridge) | about 30 s: scan, connect, first notification | 15 s after the next reading is expected |
| xDrip Mi Band, xDrip4iOS | about 50 s: it must already be advertising when the phone pushes | 12 s **before** the next reading is expected |
| Nightscout, Dexcom Share, LibreLinkUp | about 40 s: Wi-Fi join and HTTPS fetch | 15 s after the next reading is expected |

The window ends as soon as the source has answered, so a normal wake is much shorter than the
maximum. The next wake is **re-anchored on the timestamp of the latest reading**, so the device
follows the sensor's own 5-minute rhythm rather than a fixed timer. When no reading comes, it
looks again five times a minute apart, then goes back to the 5-minute grid; the bottom line
shows why the last contact failed (`xDrip: not found`, `Wi-Fi: no link`, `Nightscout: HTTP 401`,
`Dexcom: bad login`, `Libre: no data`…).

Radios: the Bluetooth sources turn Wi-Fi on only for a [firmware update](Web-Flasher#updating-later-from-the-app-over-wi-fi)
you start, and the Wi-Fi sources start Bluetooth only in setup mode. Setup mode also runs the
open setup access point of the [browser setup page](Web-setup), which costs about as much as a
Wi-Fi source's radio window for as long as it lasts. The Wi-Fi join uses the remembered channel and access point, so it is quick; NTP
syncs twice a day, the real-time clock keeps the time in between.

Alarms are evaluated once per wake, after the fetch. Repeat and snooze are timed on the wall
clock and the device **wakes by itself** when a repeat is due, so the sleeps do not silence an
alarm.

## When the device stays awake

The classic always-on loop, with the setup service advertising, runs:

- for **10 minutes after a power-on or reboot** (a cold boot — the wakes in between do not count);
- **permanently while the device is unconfigured**;
- in **setup mode** (BOOT held 3 s), and every read or write from the app keeps it awake a
  minute longer;
- with the serial debug flag **`set nosleep 1`** (bench work; `set nosleep 0` to return to the
  cycle).

The serial command `sleep` ends the awake period at once. Awake, the device draws far more than
in the cycle: do not leave it in setup mode on battery.

## The buttons

![The two side buttons: BOOT (gear symbol) above, POWER (power symbol) below](images/buttons.png)

The two buttons sit on the side of the case, below the TF card slot: **BOOT** carries a gear
symbol (⚙), **PWR** the power symbol (⏻). Waveshare documents two hardware functions — hold BOOT
while powering on to enter the download mode, and PWR as the software-controlled power switch
on battery — and the firmware builds on them. Both buttons wake a sleeping device; the response
is immediate, before the radios start.

| Button | Press | Action |
|---|---|---|
| **BOOT** ⚙ | short | **snooze** the active alarm (also while the sound plays; repeated presses extend it) |
| **BOOT** ⚙ | hold 3 s | **setup mode** on / off |
| **BOOT** ⚙ | held while plugging the USB cable in | **download mode** of the chip, for flashing when no port shows up (hardware, see [Web Flasher](Web-Flasher)) |
| **PWR** ⏻ | short | **wake up and fetch now** — a radio window opens at once; when the device is off, **power on** |
| **PWR** ⏻ | hold 2 s | **power off** |

On the ESP32-C6 board only **PWR** can wake the chip from deep sleep (BOOT is not on a wake-capable
pin there): use PWR to wake it, then hold BOOT for setup mode. (The C6 image has not been tried
on hardware yet.)

**Power off** is a deeper state than the sleep of the cycle: nothing wakes the device but a
press on PWR, the USB port is released, and on battery the board really cuts its power. The
e-paper keeps its last image, so the screen does not change. Press **PWR** to start again — the
device boots, shows the splash screen and stays awake 10 minutes.

## USB and flashing

While the device sleeps its USB port **disappears** from the computer. To flash or to open the
serial console, wake it first: press **PWR** (one window, about half a minute) or hold **BOOT**
for 3 s (setup mode, awake 10 minutes), or hold BOOT while plugging the cable in for the
download mode. For longer bench work type `set nosleep 1` on the serial console; the serial
command `dfu` reboots into the download mode.

The device log (setup screen or serial `log`) survives the sleeps; every line carries the local
time, and each wake logs its cause (`wake 42 (timer)`, `wake 43 (PWR)`) and how long it will
sleep (`sleep 287s (ok, new)`).

## What to expect from the battery

(Which cell fits, and the connector polarity to check before plugging one in: see [Battery](Battery).)

No figures here — they depend on the source, the signal quality and how often the screen
changes — but qualitatively:

- The device is asleep almost all the time; the consumption is dominated by the radio windows
  and the e-paper refreshes (about 20 s each). A screen that changes with every reading costs
  more than one that mostly shows the same value.
- The **Mi Band** and **xDrip4iOS** windows are the longest, and the **Wi-Fi** sources pay for a join plus a TLS
  handshake at every wake; the **bridge** window is the shortest when the phone answers quickly.
- Failed contacts cost: a phone out of range or a site that does not answer keeps the radio on
  for the whole window and adds the retries.
- **Setup mode**, the 10 minutes after a power-on, an unconfigured device and `nosleep` keep
  everything on and drain the battery many times faster.
- The panel and the audio codec rails stay powered while sleeping (the real-time clock shares
  the codec's I2C bus), which costs a little but keeps the clock readable at every wake.

The battery icon in the top-right corner has five levels and turns red at 12 %; the percentage
is in the setup screen's device info.
