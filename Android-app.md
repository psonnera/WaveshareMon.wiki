# The Android app: WaveShareMon

**WaveShareMon** is the companion Android app of WaveshareMon. It has one job: **configuring
the device** — the board has no buttons for entering settings, so the data source, Wi-Fi, cloud
accounts, thresholds and alarm settings are written to it over Bluetooth from this app. The app
opens directly on the setup screen; see [Device setup](Device-setup). The app is in English,
French and Italian and follows the phone's language (on Android 13 and newer you can also pick
a language for this app alone in the system settings).

For one data source, *xDrip / AAPS through this phone (Bluetooth)*, the app also runs a silent
**Bluetooth bridge** in the background: it is the server side of the *xDrip Open Bluetooth
Broadcast* (OBB) protocol and pushes the readings of xDrip or AndroidAPS to the device. Nothing
on that screen needs attention once the device is paired. See
[xDrip over Bluetooth](xDrip-OBB). For the other four sources the app is only needed for the
setup.

## Installing

Download the APK from the repository's
[Releases page](https://github.com/psonnera/WaveshareMon/releases) and open it on the phone;
allow the installation from unknown sources when Android asks. The app runs on Android 8 or
later. It is not on the Play Store.

On first start the app asks for the **Bluetooth** permissions (and, on Android 11 and older,
**Location**, which Android requires for Bluetooth scanning). Grant them, otherwise the app can
neither find the device nor act as a bridge. When you pick a Wi-Fi source the app offers to
fill in the network name from the network the phone is on; Android treats that name as location
data, so this too needs the **Location** permission. The app explains this once and remembers
your answer; it never reads a position, and the network name only goes to the device over
Bluetooth. Declining just means typing the name, or picking it from **Device scan**, which
asks the device itself to list the 2.4 GHz networks it sees. The bridge also asks for the notification
permission on Android 13 and later: its permanent notification shows the latest reading.

## The home screen and its pages

The home screen has five cards, each with a one-line summary of the device's current state and
a button to its page. One Bluetooth link is shared by all pages and stays up while you move
between them; every page sends only the settings you changed with **Save to device**.

| Page | What it does |
|---|---|
| **Connection** | **Scan** lists the devices in setup mode (`WaveshareMon-XXXX`, or `MI Band 2` in Mi Band mode); tapping one connects to it. Shows the device info (firmware, battery, source status, last reading, Bluetooth address); **Refresh** reads it again. |
| **Data source** | The **Data source** spinner shows only the fields the chosen source uses, with a hint per source. For the Wi-Fi sources: **Phone's network**, **Device scan** and (Nightscout) **Test Nightscout**, see [Device setup](Device-setup). For *through this phone*: the bridge switch, **Pairing mode (60 s)**, the phone-side inputs and the bridge's latest reading; **Bridge details and log** opens the bridge screen. For Mi Band: the device's address and pairing state. |
| **Display** | Units, colour thresholds, clock and date format. |
| **Alarms** | Alarms on/off, warning and alarm thresholds, no-readings warning, volumes, repeat and snooze. |
| **Install firmware (USB)** | First programming without a computer: plug the board into the phone with a USB-OTG cable, choose the panel (four-colour or black-and-white), **Install**. The app resets the board into its bootloader, identifies the chip, downloads the images the Web Flasher uses and writes them (MD5-verified); *Erase settings and pairing* (on by default) blanks the settings for a first install. The board then restarts in setup mode: **Connection**, scan, connect. See [Web Flasher](Web-Flasher#from-an-android-phone). |
| **Device settings** | Device name, POSIX time zone, the commands (Refresh display, Snooze, Test warning, Test alarm, Setup mode off, Forget Mi Band key, Reset xDrip4iOS password, Update firmware, Reboot, Factory reset), the raw device info and the device log streamed live while connected. |

**Check for update** on the device card asks the repository for the newest firmware of the
device's board. A newer one shows as *Firmware update available: build …* with an **Update
firmware** button; nothing is checked or installed without a tap. See
[Web Flasher → Updating later](Web-Flasher#updating-later-from-the-app-over-wi-fi).

## The Bluetooth bridge screen

| Section | What it does |
|---|---|
| **Bluetooth bridge (OBB server)** | Switch the bridge on or off. While it is on, the phone advertises the OBB service, a permanent notification shows the latest reading, and the bridge restarts by itself after a phone reboot. |
| **Pairing mode (60 s)** | Opens the window during which a new device is allowed to bond. Outside the window, unknown devices are refused. |
| **Bonded devices** | Devices bonded with the phone, with **Forget** to remove one. |
| **Readings from** | The three inputs, any combination: **xDrip+ Broadcast Service API** (xDrip: *Settings › Inter-app settings › Broadcast Service API*), **AndroidAPS status broadcast** (AAPS: *Config Builder › Synchronization › Samsung Tizen*) and **xDrip+ Compatible Broadcast** (xDrip: *Settings › Inter-app settings › Broadcast locally*; add `com.psonnera.xdripobb` if *Identify receiver* is set). Readings arriving through several inputs are de-duplicated on their timestamp. **Ask xDrip now** requests the latest reading. |
| **Forward xDrip alerts to the device** | xDrip's alerts (urgent low, low, high, …) are pushed to the device and shown on its bottom line. |
| **Forward the IOB / COB status line** | The IOB/COB line of xDrip or AAPS is pushed to the device's bottom line (needs *Show OBB status line* on the device). |
| **Log** | Everything the bridge does, newest first. |

## Once xDrip integrates the protocol

The bridge is written to be moved into xDrip. When xDrip ships its own *Open Bluetooth
Broadcast* setting, the device will connect to xDrip directly and this app will only be needed
for the setup screen.
