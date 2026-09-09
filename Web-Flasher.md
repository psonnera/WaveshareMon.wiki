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

## Flash the firmware

1. Open the Web Flasher page: **https://psonnera.github.io/WaveshareMon/Flasher/**

2. The page shows the firmware version that will be installed. Click **Install**.

3. A popup lists the serial ports of your computer. Select the board's port and click
   **Connect**.

4. On a first installation, choose **Erase device**: this clears any previous settings and
   Bluetooth bonds. When re-flashing a newer version later you can keep them.

5. Confirm and wait — flashing takes about a minute. Do not unplug the board.

6. The board restarts, shows a splash screen with its name (`WaveshareMon-XXXX`) and waits for
   its configuration.

Continue with the **[Android app](Android-app)** and **[Device setup](Device-setup)**.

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
