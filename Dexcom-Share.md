# Dexcom Share (Wi-Fi)

In this mode the device logs into **Dexcom Share** — the service behind the Dexcom Follow app —
and polls the latest values over Wi-Fi, the way share2nightscout-bridge, pydexcom or Loop do.
No phone is needed once it is configured, but the sensor user's phone must keep uploading to
Dexcom.

## What you need

- A **2.4 GHz** Wi-Fi network (no 5 GHz, no captive portal).
- The **sensor user's own Dexcom account** (the login of the Dexcom app on the phone, username
  = email or phone number) — **not** a follower's account.
- **Share switched on in the Dexcom app with at least one follower.** Dexcom's servers only
  serve the Share data of accounts that have a follower; without one the device gets nothing
  (`Dexcom: no data`). Any follower will do, for example a family member's Dexcom Follow.

## Setup

Open the [device setup](Device-setup) screen and set:

| Setting | Value |
|---|---|
| **Data source** | Dexcom Share (Wi-Fi) |
| **Wi-Fi SSID / password** | your network |
| **Dexcom account / password** | as above |
| **Dexcom region** | *USA* (`share2.dexcom.com`), *Outside USA* (`shareous1.dexcom.com`) or *Japan* (`share.dexcom.jp`) |
| **Verify TLS certificates** | leave **on** |
| **POSIX time zone** | your zone (see the table in [Nightscout](Nightscout)) |
| **Display units** | mg/dl or mmol/l |

Press **Save to device** and leave setup mode. The device joins the network, logs in and shows the first
reading; the Wi-Fi icon in the top-right corner is black while the last contact worked.

## What it fetches

- Every 5 minutes, about 15 seconds after the next reading is expected, the **latest values**:
  the current value with Dexcom's trend arrow, the delta, and the history for the 2-hour graph.
- No IOB/COB: the bottom line only shows the link state.
- The clock comes from **NTP** with the POSIX time zone.

The login session is **cached** in the device and only renewed when the server rejects it, so
the device does not log in at every wake. Changing the account, password or region in the setup
screen clears the session. Wrong credentials are not retried for **15 minutes** (`Dexcom: bad
login` on the bottom line), so that the account never gets locked by retries; writing the
credentials again lifts the pause at once.

Between two polls the device sleeps; see [Power & buttons](Power).

## If it does not work

| Bottom line | Meaning |
|---|---|
| `Wi-Fi: network not found` | mistyped SSID or a 5 GHz-only network (**Device scan** in the app lists what the device sees) |
| `Wi-Fi: wrong password` / `Wi-Fi: no link` | retype the password / out of range |
| `Dexcom: bad login` | account, password or region refused; check them in the Dexcom app, then write them again (the device waits 15 minutes otherwise) |
| `Dexcom: login blocked` | the 15-minute pause after a bad login is running |
| `Dexcom: no data` / `Dexcom: no value` | logged in but nothing returned: no follower set up, Share switched off, or the sensor is not uploading |
| `Dexcom: no reply` | the server could not be reached (network, DNS, TLS — check the device log) |

The device log (setup screen or serial console) shows the HTTP status and Dexcom's error code
of every request.
