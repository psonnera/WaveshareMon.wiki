# Display, alarms and the buttons

## The screen

```
 12:34       (BT) 80%(bat)     reading time, link icon, battery % + icon
 ╭──────────────────────────╮
 │      123           ➤     │   band: value, trend pointer, delta and age; black frame =
 │  +5                4 min │   in range, yellow / red fill = colour range or alarm state
 ╰──────────────────────────╯
  ····•••••···   IOB 0.80       2 h graph with the threshold lines, information beside it
                 COB 3.7
 ─────────────────────────────
        xDrip: connected        status / alarm bar
```

- **Top line**: the time of the **last reading** (not the current time) on the left and, on the
  right, the battery percentage and icon and the link icon — **Bluetooth** for the phone sources
  (bridge, Mi Band, xDrip4iOS), **Wi-Fi** for Nightscout, Dexcom Share and LibreLinkUp — black when the
  last contact worked, red when not. A red **clock** icon appears while an alarm is snoozed. The
  percentage is left out when the line is full (12-hour time with a snoozed alarm).
- **Band**: the value with the trend pointer to its right (two stacked pointers for the double
  up / down trends), then the delta against the previous reading and the age of the reading
  (`4 min`, `1h05`, `old`). The band has a black **frame** while the value is in range, a
  **yellow** fill outside the *Yellow below/above* range or while a warning is active, and a
  **red** fill (white text) outside the *Red below/above* range or while an alarm is active.
- **Reading age**: the time at the top and the age together tell how old the value is. From
  **7 minutes** the value is **crossed out** and the age turns red; from **12 minutes** the
  value and the delta read `---`, the band and the pointer disappear and only the red age and
  the graph remain. The age is refreshed every 5 minutes even when no reading arrives, and no
  low / high alarm is raised on a value that old (the *No readings* warning covers it). A value
  flagged stale by xDrip, or restored from memory after a reboot and not yet confirmed, is
  crossed out too. `---` without an age means no reading yet.
- **Graph**: the last 2 hours (one point per 5 minutes) on a scale that follows the readings
  around the yellow range, with the yellow and red threshold lines; points outside the red range
  are drawn red. Beside it, the information line on two rows (IOB / COB from Nightscout, or the
  bridge's status line; a long line goes to the bottom line instead).
- **Bottom line**: the alarm bar when an alarm is active (yellow for warnings, red for alarms,
  with the remaining snooze `zz 25'`), otherwise the setup-mode name (`Setup: WaveshareMon-XXXX`
  during the 10 minutes after a cold boot or in setup mode), the link state or the last problem
  (`xDrip: scanning`, `xDrip: not paired`, `Wi-Fi: network not found`, `Dexcom: bad login`,
  `Libre: set ver 4.17.0`…).

The e-paper takes about **20 seconds** to refresh and flickers while doing so, which is normal
for this kind of display. The device wakes every 5 minutes to fetch the next reading (see
[Power & buttons](Power)) and redraws the screen **only when something changed** — a new
reading, an alarm, a link state change — and at most every 5 minutes for the age counter. When
nothing changed it goes back to sleep without touching the panel, and the panel keeps its image
while the device sleeps or is switched off.

## Alarms

Alarms are evaluated from the values the device receives, with the thresholds set in
[Device setup](Device-setup):

| Condition | Bar | Sound |
|---|---|---|
| value ≤ *Alarm low* or ≥ *Alarm high* | red `ALARM LOW` / `ALARM HIGH` | six long 660 Hz tones, *Alarm volume* |
| value ≤ *Warning low* or ≥ *Warning high* | yellow `WARNING LOW` / `WARNING HIGH` | three short beeps, *Warning volume* |
| no reading for *No readings warning* minutes | yellow `NO READINGS` | three short beeps |
| alert forwarded by xDrip (bridge) | red, e.g. `URGENT LOW` | alarm tone for urgent low/high, beeps otherwise |

An active alarm sounds immediately, then again every *Alarm repeat* minutes until the condition
clears or it is snoozed. Repeat and snooze are timed on the wall clock, so they are not affected
by the sleeps: the device wakes by itself when a repeat is due, and evaluates the alarms once
per wake, after the fetch. Warning and alarm can be tested from the setup screen (**Test
warning**, **Test alarm**).

## The buttons

The board has two side buttons, below the TF card slot: **BOOT** with the gear symbol (⚙, the
upper one) and **PWR** with the power symbol (⏻, the lower one). Both wake a sleeping device
(on the ESP32-C6 board only PWR does). BOOT is the one used in normal operation:

- **Short press** — **snooze** the active alarm for *Snooze* minutes (30 by default), also while
  the sound is still playing. Press again within 2 seconds to extend: 2×, 3×, 4× the snooze
  time, and once more to cancel the snooze. The red clock icon shows while snoozed, and the bar
  shows the remaining minutes. In Mi Band mode the press also snoozes xDrip's alert on the phone.
- **Hold 3 seconds** — enter **setup mode** (advertise for the Android app, stay awake) for
  10 minutes, or leave it when it is already active.

The **PWR** button:

- **Short press** — **wake up and fetch now**: the device opens a radio window at once instead
  of waiting for the next scheduled wake. Handy after changing something in xDrip or on the
  site, or to bring the USB port back before flashing.
- **Hold 2 seconds** — **power off**. The device goes to sleep for good (the e-paper keeps its
  last image, so the screen does not change) and draws almost nothing; on battery the board
  really cuts its power.
- **Short press while off** — **power on** again.

## If the device hangs

The firmware watches its own main loop and **reboots itself automatically** if it ever stops
responding for a minute, so a hang recovers on its own without opening the case. To force a
restart yourself, hold **PWR** to power off, then press it again to power on.

## Battery and power

The board runs from its LiPo battery and charges over USB-C. The battery icon has five levels
and turns red at 12 %; a plug icon replaces it while the battery is charging and the level is not
yet known. The percentage is also visible in the setup screen's device info.

A configured device spends most of its time in deep sleep and wakes for a few seconds every
5 minutes; the radio windows and the e-paper refreshes are the main consumers, the display
itself uses no power between refreshes. Setup mode, the 10 minutes after a power-on and an
unconfigured device keep it awake and drain the battery much faster. Details in
[Power & buttons](Power).

## Time

- **xDrip / AAPS through the phone**: the phone sends its time and time zone whenever the device
  connects.
- **xDrip Mi Band**: the app sets the clock every time the configuration is written; the POSIX
  time zone applies.
- **xDrip4iOS**: the phone sends its time and time zone at every connection.
- **Nightscout, Dexcom Share, LibreLinkUp**: NTP over Wi-Fi (twice a day), converted with the
  POSIX time zone string.
- The on-board real-time clock keeps the time across sleeps and reboots.
