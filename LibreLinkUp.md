# LibreLinkUp (Wi-Fi)

In this mode the device logs into **LibreLinkUp** — Abbott's follower service for the
FreeStyle Libre — with a follower account and polls the latest value over Wi-Fi, the way
nightscout-librelink-up, xdripswift or GlucoseDirect do. No phone is needed once it is
configured, but the patient's phone must keep uploading to LibreView.

> **Best effort.** This uses Abbott's unofficial "LLU v4" API, which Abbott changes now and then
> and may retire. When the required app version changes the device tells you what to type (see
> below); anything beyond that needs a firmware update.

## What you need

- A **2.4 GHz** Wi-Fi network (no 5 GHz, no captive portal).
- A **LibreLinkUp follower account**: in the patient's LibreLink app, share the data with a
  LibreLinkUp connection; create the follower account in the LibreLinkUp app and accept the
  invitation there. The device logs in with that follower's email and password — **not** with
  the patient's own LibreView / LibreLink login.

## Setup

Open the [device setup](Device-setup) screen and set:

| Setting | Value |
|---|---|
| **Data source** | LibreLinkUp (Wi-Fi) |
| **Wi-Fi SSID / password** | your network |
| **LibreLinkUp email / password** | the follower account |
| **LibreLinkUp region** | leave **empty**: the device finds the region from the login. Set it only if the automatic choice fails: `eu`, `us`, `de`, `fr`, `jp`, `ap`, `au`, `ae`, `la`, `ca` or `ru`. |
| **LibreLinkUp app version header** | leave `4.16.0` unless the device asks for another (see below) |
| **Verify TLS certificates** | leave **on** |
| **POSIX time zone** | your zone (see the table in [Nightscout](Nightscout)) |
| **Display units** | mg/dl or mmol/l |

Press **Save to device** and leave setup mode. The device joins the network, logs in and shows the first
reading; the Wi-Fi icon in the top-right corner is black while the last contact worked.

## What it fetches

- Every 5 minutes, about 15 seconds after the next reading is expected, the **connection's
  latest measurement**: the current value with the trend arrow, and the graph history for the
  2-hour graph and the delta.
- No IOB/COB: the bottom line only shows the link state.
- The clock comes from **NTP** with the POSIX time zone.

The login token lasts months and is **cached** in the device, so the device does not log in at
every wake; changing the account, password or region clears it. When Abbott asks the follower
to accept new terms of use, the device accepts them by itself. Wrong credentials are not retried
for **15 minutes** (`Libre: bad login`), an account lock-out for an hour.

Between two polls the device sleeps; see [Power & buttons](Power).

## The app version header

Abbott's servers refuse clients that claim an app version below a minimum they raise from time
to time. The device then shows **`Libre: set ver X.Y.Z`** on the bottom line (and `Libre: needs
version X.Y.Z` in the log): type that version into **LibreLinkUp app version header** in the
setup screen and write. Nothing else changes.

## If it does not work

| Bottom line | Meaning |
|---|---|
| `Wi-Fi: network not found` | mistyped SSID or a 5 GHz-only network (**Device scan** in the app lists what the device sees) |
| `Wi-Fi: wrong password` / `Wi-Fi: no link` | retype the password / out of range |
| `Libre: bad login` | email or password refused; check them in the LibreLinkUp app, then write them again (the device waits 15 minutes otherwise) |
| `Libre: login blocked` / `Libre: locked out` | the pause after a bad login (15 minutes) or after Abbott locked the account (one hour) is running |
| `Libre: set ver X.Y.Z` | raise the app version header to `X.Y.Z` (above) |
| `Libre: accept terms` | new terms of use could not be accepted automatically: log into the LibreLinkUp app once and accept them there |
| `Libre: no patient` / `Libre: no patient shares data` | the follower account has no accepted connection, or the patient stopped sharing |
| `Libre: no value` | the connection exists but has no current reading (sensor warming up, patient's phone offline) |
| `Libre: rate limited` / `Libre: no reply` | the server refused or could not be reached; the device tries again at the next wake |

The device log (setup screen or serial console) shows the HTTP status and Abbott's status code
of every request.
