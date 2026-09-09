# The Android app: xDrip OBB

**xDrip OBB** is the companion Android app of WaveshareMon. It has two jobs:

1. **Device setup** — the board has no buttons for entering settings, so Wi-Fi, Nightscout,
   thresholds and alarm settings are written to it over Bluetooth from this app. See
   [Device setup](Device-setup).
2. **Bluetooth glucose server** — it implements the server side of the *xDrip Open Bluetooth
   Broadcast* (OBB) protocol, so the device can receive readings over Bluetooth **before xDrip
   ships the feature**. It can relay the readings of an installed xDrip, or produce test values.
   See [xDrip over Bluetooth](xDrip-OBB).

![xDrip OBB main screen](images/app-main-top.png)

## Installing

Download the APK (`xDripOBB-debug.apk`) from the repository's
[Releases page](https://github.com/psonnera/WaveshareMon/releases) and open it on the phone;
allow the installation from unknown sources when Android asks. The app runs on Android 8 or
later. It is not on the Play Store.

On first start the app asks for the **Bluetooth** permissions (and, on Android 11 and older,
**Location**, which Android requires for Bluetooth scanning). Grant them, otherwise the app can
neither find the device nor act as a server.

## The main screen

| Section | What it does |
|---|---|
| **OBB server** | Switch the Bluetooth server on or off. While it is on, the app advertises the OBB service and a permanent notification shows it is running. |
| **Pairing mode (60 s)** | Opens the window during which a new device is allowed to bond. Outside the window, unknown devices are refused. |
| **Bonded devices** | Devices bonded with the phone, with **Forget** to remove one. |
| **Glucose source** | *Manual*, *Simulator* or *xDrip bridge* — where the readings pushed to the device come from. |
| **Broadcast alarms** | Push xDrip-style alarms (urgent low, low, high, …) to the device; *Send alarm* sends one for testing. |
| **Broadcast status line** | Optional free text shown on the device's bottom line (for example IOB/COB from a loop). |
| **WaveshareMon device setup** | Opens the setup screen. |
| **Log** | Everything the server does, newest first. |

## The device setup screen

**Scan** lists the WaveshareMon devices in setup mode; tapping one connects to it. The screen
then shows the **device info** (firmware, battery, link state, last reading), the whole
**configuration** as editable fields, **command** buttons (refresh, snooze, test sounds, reboot,
factory reset) and the **device log**. The settings themselves are described in
[Device setup](Device-setup).

## Once xDrip integrates the protocol

The Bluetooth server part of this app is written to be moved into xDrip. When xDrip ships its
own *Open Bluetooth Broadcast* setting, the device will connect to xDrip directly and this app
will only be needed for the device setup screen.
