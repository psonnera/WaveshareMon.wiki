# Nightscout over Wi-Fi

In this mode the device connects to your Wi-Fi network and polls your **Nightscout** site
directly, like the original M5_NightscoutMon. No phone is needed once it is configured.

## What you need

- A **2.4 GHz** Wi-Fi network (the ESP32 does not support 5 GHz). Networks with a captive
  portal (hotels, some guest networks) do not work.
- Your Nightscout **URL**, for example `https://mysite.herokuapp.com` or
  `https://nightscout.example.com` — without a trailing slash and without `/api/…`.
- A Nightscout **access token**. In Nightscout open *Admin tools* (hamburger menu), create a
  **Subject** with the **readable** role and copy the token it generates (it looks like
  `mysubject-1a2b3c4d5e6f7a8b`). The device sends it as the `token` query parameter of every
  request; the API secret itself is never entered on the device.

## Setup

Open the [device setup](Device-setup) screen and set:

| Setting | Value |
|---|---|
| **Data source** | Nightscout (Wi-Fi) |
| **Wi-Fi SSID / password** | your network |
| **Nightscout URL / token** | as above |
| **POSIX time zone** | your zone (see below) |
| **Display units** | mg/dl or mmol/l — the device converts, whatever the site's setting |

Press **Write config**. The device connects to the network (`Wi-Fi: connecting` on the bottom
line, then the reading appears). The Wi-Fi icon in the top-right corner is black while connected
and red otherwise.

## What it fetches

- `/api/v1/entries.json` — the latest readings, **every 5 minutes**, aligned a little after the
  time of the last reading so that new values are picked up quickly, and the 4-hour history for
  the graph.
- `/api/v2/properties/iob,cob,basal` — IOB, COB and the current basal, shown on the bottom
  line as `IOB 1.25U  COB 12g` (or the basal when there is no COB). This needs a Nightscout
  with the *iob*, *cob* and *basal* plugins enabled; the line stays empty otherwise.

The clock is set from **NTP** (`pool.ntp.org`) and converted with the **POSIX time zone**
string. Examples:

| Zone | String |
|---|---|
| Central Europe | `CET-1CEST,M3.5.0,M10.5.0/3` |
| UK / Ireland | `GMT0BST,M3.5.0/1,M10.5.0` |
| US Eastern | `EST5EDT,M3.2.0,M11.1.0` |
| US Pacific | `PST8PDT,M3.2.0,M11.1.0` |
| Australia East | `AEST-10AEDT,M10.1.0,M4.1.0/3` |
| Japan | `JST-9` |

The board has a real-time clock with the battery as backup, so the time survives a reboot.

## If it does not work

- **`Wi-Fi: failed`** on the bottom line: wrong password, or a 5 GHz-only network. Check the
  SSID and password in the setup screen (the password is not read back; retype it).
- **Connected but no value** (`---`): check the URL and the token in a browser:
  `https://your-site/api/v1/entries.json?count=1&token=your-token` must return a reading.
  The device log shows the HTTP status (`NS entries: HTTP 401` means the token is refused).
- The value is shown **struck through** when it is older than 15 minutes; the age in the
  trend row turns red at the same time.
