# Display, alarms and the BOOT button

## The screen

```
 12:34            (BT)(bat)     reading time, link + battery icons
 ┌──────────────────────────┐
 │           123            │   big value; yellow band = warning, red band = alarm,
 └──────────────────────────┘   strike-through = stale
  ↗        +5          4 min    trend, delta, age
  ······•••••••••·····         4 h graph with the threshold lines
 ─────────────────────────────
        xDrip: connected        status / status line / alarm bar
```

- **Top line**: the time of the last reading (left) and, on the right, the battery icon and the
  link icon — **Bluetooth** for the xDrip source, **Wi-Fi** for Nightscout — black when
  connected, red when not. A red **clock** icon appears while an alarm is snoozed.
- **Value**: on a **yellow** band when outside the *Yellow below/above* range, on a **red** band
  when outside the *Red below/above* range. It is **struck through** when it can no longer be
  trusted: older than 15 minutes, flagged stale by xDrip, or restored from memory after a reboot
  and not yet confirmed by a fresh reading. `---` means no reading yet.
- **Trend row**: the arrow (hidden when unknown or stale), the delta against the previous
  reading, and the age (`4 min`, `1h05`, `old`), which turns red after 15 minutes.
- **Graph**: the last 4 hours (one point per 5 minutes), between 40 and 300 mg/dl, with the
  yellow and red threshold lines; points outside the red range are drawn red.
- **Bottom line**: the alarm bar when an alarm is active (yellow for warnings, red for alarms,
  with the remaining snooze `zz 25'`), otherwise the setup-mode name, the link state
  (`xDrip: scanning`, `Wi-Fi: connecting`…) or the information line (IOB/COB from Nightscout or
  the xDrip status line).

The e-paper takes about **20 seconds** to refresh and flickers while doing so, which is normal
for this kind of display. The screen is only redrawn when something changed — a new reading, an
alarm, a link state change — and at most every 5 minutes for the age counter. It keeps its
image when the device is switched off.

## Alarms

Alarms are evaluated from the values the device receives, with the thresholds set in
[Device setup](Device-setup):

| Condition | Bar | Sound |
|---|---|---|
| value ≤ *Alarm low* or ≥ *Alarm high* | red `ALARM LOW` / `ALARM HIGH` | six long 660 Hz tones, *Alarm volume* |
| value ≤ *Warning low* or ≥ *Warning high* | yellow `WARNING LOW` / `WARNING HIGH` | three short beeps, *Warning volume* |
| no reading for *No readings warning* minutes | yellow `NO READINGS` | three short beeps |
| alarm pushed by xDrip (OBB) | red, e.g. `URGENT LOW` | alarm tone for urgent low/high, beeps otherwise |

An active alarm sounds immediately, then again every *Alarm repeat* minutes until the condition
clears or it is snoozed. Warning and alarm can be tested from the setup screen (**Test
warning**, **Test alarm**).

## The buttons

The board has two buttons. The **BOOT** button (labelled BOOT, next to the USB port) is the one
used in normal operation:

- **Short press** — **snooze** the active alarm for *Snooze* minutes (30 by default). Press
  again within 2 seconds to extend: 2×, 3×, 4× the snooze time, and once more to cancel the
  snooze. The red clock icon shows while snoozed, and the bar shows the remaining minutes.
- **Hold 3 seconds** — enter **setup mode** (advertise for the Android app) for 10 minutes, or
  leave it when it is already active.

The **PWR** button:

- **Hold 2 seconds** — **power off**. The device goes to sleep (the e-paper keeps its last
  image, so the screen does not change) and draws almost nothing.
- **Short press while off** — **power on** again.

A short press of PWR while the device is running does nothing, to avoid switching it off by
accident.

## If the device hangs

The firmware watches its own main loop and **reboots itself automatically** if it ever stops
responding for a minute, so a hang recovers on its own without opening the case. To force a
restart yourself, hold **PWR** to power off, then press it again to power on.

## Battery and power

The board runs from its LiPo battery and charges over USB-C. The battery icon has five levels
and turns red at 12 %; a plug icon replaces it while the battery is charging and the level is not
yet known. The percentage is also visible in the setup screen's device info.

The Bluetooth radio, the Wi-Fi radio (Nightscout mode) and the e-paper refreshes are the main
consumers; the display itself uses no power between refreshes.

## Time

- **xDrip source**: the phone sends its time and time zone whenever the device connects.
- **Nightscout source**: NTP over Wi-Fi, converted with the POSIX time zone string.
- The on-board real-time clock keeps the time across reboots.
