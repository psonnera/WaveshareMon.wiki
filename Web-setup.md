# Setup from a browser (no Android needed)

Every setting of the device can be entered **from any browser** — a computer, an iPhone, a
tablet — without the Android app. While the device is in [setup mode](Device-setup#setup-mode)
it runs a small **Wi-Fi access point** and a configuration page.

> The Android app is still needed for one source: *xDrip / AAPS through the phone*, whose
> Bluetooth bridge lives in the app. Nightscout, Dexcom Share, LibreLinkUp, xDrip Mi Band and
> [xDrip4iOS](xDrip4iOS) work fully from the browser.

## Opening the page

1. Put the device in setup mode: it is there **permanently while unconfigured** (after
   flashing with *Erase device* or a factory reset), for **10 minutes after every power-on**,
   or after **holding BOOT for 3 s**. The screen's yellow box shows the network name and the
   address.
2. On the computer or phone, join the Wi-Fi network named like the device
   (`WaveshareMon-XXXX`, or the name you gave it). It is an open network, no password.
3. Most systems pop the page up by themselves (the *sign in to network* notice). If not, open
   **http://192.168.4.1** in a browser.

A device that is already joined to your home Wi-Fi as a source serves the same page on its LAN
address too, during setup mode: the address is in the device log (`wifi: 192.168.…`) and in the
app's device info. Setup mode ends 10 minutes after the last thing you did on the page, and the
access point disappears with it (**Setup mode off** ends it at once).

## What the page offers

The page is the app's four settings pages on one screen, talking to the very same configuration
inside the device, so the app and the page can be used interchangeably.

- **Data source** with only the fields the chosen source uses; **Scan** lists the 2.4 GHz
  networks the device sees; stored passwords and tokens are never shown, leave the field empty
  to keep them.
- **Display** (units, colour thresholds in the chosen units, clock and date format),
  **Alarms**, **Device** (name, POSIX time zone with a list of common zones).
- **Save to device** writes only what you changed, plus the browser's clock. The header then
  shows the device joining Wi-Fi (`Wi-Fi: connecting … connected 192.168.1.23`) and the source
  status, the same words as on the e-paper.
- **Commands**: refresh display, snooze, test warning / alarm, **Update firmware** (see
  [Web Flasher → Updating later](Web-Flasher#updating-later-from-the-app-over-wi-fi)),
  reboot, factory reset, setup mode off.
- The **device log**, refreshed every few seconds.

## Notes

- The page is plain HTTP on an open network and has no login: it is meant for the few minutes
  of setup mode in your own home. Passwords and tokens travel to the device once; the device
  never sends them back.
- The device keeps its Bluetooth setup service running at the same time, so the Android app can
  still connect during the same window.
- The access point costs battery; setup mode is not meant to stay on. A configured device leaves
  it on schedule.
- Firefox and some Android phones do not open the captive page automatically: type the address.
- Windows can take a minute to list a network that has just appeared (its list is a cache):
  open the Wi-Fi list again, or turn Wi-Fi off and on, and the device's network shows up.
  If the phone leaves the network because it "has no Internet", tell it to stay connected.
