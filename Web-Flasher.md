# Installing the firmware from your web browser

Nothing to download or install: the firmware is written to the board from a web page.

## What you need

The Web Flasher runs on **any desktop or laptop computer** — the operating system does not
matter, only the browser does:

- **Works**: Google Chrome or Microsoft Edge, on Windows, Mac, Linux or ChromeOS. Other
  Chromium-based browsers generally work too (in Brave you must first enable Web Serial in the
  browser settings).
- **Does not work**: Firefox and Safari (they do not support the Web Serial technology the
  flasher relies on), and phones or tablets.

A USB-C **data** cable (some cables are charge-only and will not work).

## No driver needed

The ESP32-S3 on this board has its own USB port, so no serial driver has to be installed on
Windows, Mac or Linux. Plug the board in and, on Windows, check in the device manager (right
click on the Start button > Device Manager) that a **USB Serial Device (COMx)** appears under
**Ports (COM & LPT)**.

> If nothing appears, unplug the board, **hold the BOOT button while plugging the cable in**,
> then release it: the chip starts in download mode and shows up as a serial port. Try another
> cable or USB port if it still does not appear.

## When the port exists: timing matters

The board's USB port **only exists while the firmware is awake**. A configured device sleeps
between readings and its port disappears with it, so a flash prepared while the device is
awake can find **no port any more when the transfer starts**. Flash in one of these situations
and start the transfer as soon as the port appears:

- **right after a cold boot** (plugging in, or the restart after a flash): the device stays
  awake for **10 minutes** and shows `Setup: WaveshareMon-XXXX` on the bottom line meanwhile;
- **right after a short press on PWR** (awake for about half a minute, so be quick) or after
  holding **BOOT for 3 seconds** (setup mode, 10 minutes);
- **in download mode** (BOOT held while plugging in): the port stays until the board is reset.

Once the transfer runs the chip is out of the firmware and cannot fall asleep. A board whose
transfer was interrupted has no valid firmware but keeps its port (the ROM bootloader stays
up): simply flash again.

## Flash the firmware

1. Open the Web Flasher page: **https://psonnera.github.io/WaveshareMon/Flasher/**

2. Pick the card for your panel: **four-colour** (ESP32-S3-ePaper-1.54G) or **black-and-white**
   (ESP32-S3-ePaper-1.54 and ESP32-C6-ePaper-1.54 share one card; the flasher reads the chip and
   picks the matching image). The card shows the firmware version that will be installed. Click
   **Install**. The two S3 boards have the same pins, so the wrong panel image does no harm: the
   device then shows garbage and says *wrong firmware image* in its log and device info — flash the
   other card. The **ESP32-C6 image has not been tried on a C6 board yet** (the author only has
   the two S3 boards): expect rough edges and please report what you see.

3. A popup lists the serial ports of your computer. Select the board's port and click
   **Connect**.

4. On a first installation, choose **Erase device**: this clears any previous settings and
   Bluetooth bonds, and the device starts under a new Bluetooth address so that a phone which
   still remembers it pairs afresh. When re-flashing a newer version later you can keep them:
   address, settings and pairings survive.

5. Confirm and wait — flashing takes about a minute. Do not unplug the board.

6. The board restarts, shows a splash screen with its name (`WaveshareMon-XXXX`) and waits for
   its configuration.

Continue with the **[Android app](Android-app)** and **[Device setup](Device-setup)**, or, without
an Android phone, with **[Setup from a browser](Web-setup)**.

## From an Android phone

No computer at hand? The Android app has **Install firmware (USB)** on its home screen: plug the
board into the phone with a **USB-OTG** cable or adapter (the board's native USB port appears to
the phone as a serial device; Android may offer to open the app when it is plugged in), choose
the panel of the board — four-colour, or black-and-white for either the S3 or the C6 board (the
app reads the chip and picks the right image) — and press **Install**. It downloads the same
images as this page, writes them and verifies them, blanks the settings on a first install
(*Erase settings and pairing*, ticked by default) and restarts the board in setup mode, ready for
**Connection › Scan** in the same app. Do not unplug the cable while the progress bar moves.

## Updating later: from the app, over Wi-Fi

The cable is only needed once. Afterwards the device updates itself from this repository, but
**only when you ask**: the device never downloads anything on its own.

1. With the app connected, tap **Check for update** on the home screen: the phone reads the
   newest build number from the repository (for the device's own board) and compares it with the
   device's. A newer build shows as *Firmware update available: build …* with an **Update
   firmware** button (the same command is on the **Device settings** page); otherwise the home
   screen says *Firmware up to date*. Nothing is checked or installed without a tap.
2. Tap it. A device that reads its glucose over **Bluetooth** (xDrip through the phone, Mi Band)
   asks for a **Wi-Fi network** first: it joins it for the download only and is back on
   Bluetooth after the restart. The network stays stored, so the next update needs no typing. A
   Wi-Fi source uses its own network.
3. The app follows the device: *waiting for Wi-Fi*, *checking*, *updating 40 %* … and reports
   the result. The download takes about half a minute; the device then restarts (setup mode stays
   on for 10 minutes, as after any restart) with its settings and pairing untouched.

On battery the device needs **30 % or more** to install; below that, plug the USB cable in first.
The update keeps the previous firmware in a second flash slot, so a failed download changes
nothing. See [Troubleshooting](Troubleshooting#firmware-update) for the failure messages.

## Flashing from the command line (esptool)

If you prefer the command line, or the browser cannot see the board, use **esptool 5.x**
(`pip install esptool`) with the binaries from the repository's `Binaries/WS_ePaper154G`
folder. The `--before usb-reset` option matters: the board re-enumerates on the native USB port
when it enters download mode, and older esptool versions lose it.

```
python -m esptool --chip esp32s3 --port COM4 --baud 460800 --before usb-reset write-flash -z --flash-mode dio --flash-freq 80m --flash-size 8MB ^
  0x0     WaveshareMon.ino.bootloader.bin ^
  0x8000  WaveshareMon.ino.partitions.bin ^
  0xe000  boot_app0.bin ^
  0x10000 WaveshareMon.ino.bin
```

Replace `COM4` with your port (`/dev/ttyACM0` on Linux, `/dev/cu.usbmodem…` on a Mac). A
board that already runs WaveshareMon also accepts the serial command `dfu` (115200 baud) to
reboot into download mode without touching the BOOT button. To wipe everything first, run
`python -m esptool --chip esp32s3 --port COM4 --before usb-reset erase-flash`.

*The web flasher is powered by [ESP Web Tools](https://esphome.github.io/esp-web-tools/)
(Apache 2.0). The firmware it installs is [WaveshareMon](https://github.com/psonnera/WaveshareMon),
free software under the GNU GPL v3.*
