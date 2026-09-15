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
| **Wi-Fi SSID / password** | your network — **Phone's network** copies the one the phone is on, **Device scan** lists what the device sees |
| **Nightscout URL / token** | as above — press **Test Nightscout** to check them from the phone first |
| **Verify TLS certificates** | leave **on** (see below) |
| **POSIX time zone** | your zone (see below) |
| **Display units** | mg/dl or mmol/l — the device converts, whatever the site's setting |

Press **Save to device**. The device connects to the network (`Wi-Fi: connecting` on the bottom line,
then the reading appears). The Wi-Fi icon in the top-right corner is black while connected and
red otherwise.

**Verify TLS certificates** checks the site's HTTPS certificate against a root bundle embedded
in the firmware (Google Trust Services, GlobalSign, Let's Encrypt / ISRG, DigiCert, Amazon,
USERTrust, Starfield), which covers the usual Nightscout hosts. If your site uses a certificate
from another authority the device log shows a TLS error and no reading arrives; only then turn
the switch off (the connection stays encrypted, but the server is no longer authenticated).

## What it fetches

- `/api/v1/entries.json` — the latest readings, **every 5 minutes**, aligned a little after the
  time of the last reading so that new values are picked up quickly, and the 2-hour history for
  the graph.
- `/api/v2/properties/iob,cob,basal` — IOB, COB and the current basal, shown on the bottom
  line as `IOB 1.25U  COB 12g` (or the basal when there is no COB). This needs a Nightscout
  with the *iob*, *cob* and *basal* plugins enabled; the line stays empty otherwise.

Between two polls the device sleeps; it wakes about 15 seconds after the expected next reading,
joins the Wi-Fi (on the remembered channel, so the join is quick), fetches, and sleeps again. See
[Power & buttons](Power).

The clock is set from **NTP** (`pool.ntp.org`, twice a day) and converted with the **POSIX time
zone** string. Examples:

| Zone | String |
|---|---|
| Central Europe | `CET-1CEST,M3.5.0,M10.5.0/3` |
| UK / Ireland | `GMT0BST,M3.5.0/1,M10.5.0` |
| US Eastern | `EST5EDT,M3.2.0,M11.1.0` |
| US Pacific | `PST8PDT,M3.2.0,M11.1.0` |
| Australia East | `AEST-10AEDT,M10.1.0,M4.1.0/3` |
| Japan | `JST-9` |

The board has a real-time clock with the battery as backup, so the time survives a reboot and
the sleeps.

## If it does not work

- **`Wi-Fi: network not found`** on the bottom line: the device does not see that network name.
  A typo in the SSID (the phone keyboard drops or swaps characters easily), or a 5 GHz-only
  network — the device only has a 2.4 GHz radio. Use **Device scan** in the app: it lists the
  networks the device can actually join.
- **`Wi-Fi: wrong password`**: retype it (the password is not read back).
- **`Wi-Fi: failed (n)`**: another reason, `n` is the ESP32 disconnect reason code.
- **Connected but no value** (`---`): check the URL and the token in a browser:
  `https://your-site/api/v1/entries.json?count=1&token=your-token` must return a reading.
  The device log shows the HTTP status (`NS entries: HTTP 401` means the token is refused); a
  TLS error means the certificate could not be verified (see above).
- The value is shown **struck through** when it is older than 15 minutes; the age in the
  trend row turns red at the same time.
