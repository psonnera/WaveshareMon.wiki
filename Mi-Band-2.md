# xDrip Mi Band (Bluetooth, no app needed)

In this mode the device **poses as a Mi Band 2** and xDrip's built-in Mi Band support pushes
every reading to it. Nothing else runs on the phone: the WaveShareMon app is only needed once,
for the [device setup](Device-setup). No Wi-Fi, no cloud. It is the same emulation as in
[M5Stack_xDripMon](https://github.com/psonnera/M5Stack_xDripMon), ported to this board.

## 1. Set the device source

In [Device setup](Device-setup) choose **Data source** = *xDrip Mi Band (Bluetooth, no app
needed)*; no other field is needed. Check the **POSIX time zone**: in this mode the clock comes
from the phone every time you press **Save to device** (the on-board real-time clock keeps it), and the
zone string converts it. Write, then leave setup mode (**Setup mode off**, hold BOOT 3 s, or
wait 10 minutes).

The device now advertises as **`MI Band 2`** whenever its radio is on (while awake, and during
every radio window once it sleeps between readings), and the bottom line reads
`xDrip: not paired` until xDrip has handed over its key.

## 2. Set up xDrip

In xDrip open **Settings › Smart Watch Features › MiBand** and set:

| Setting | Value |
|---|---|
| **Use MiBand Band** | on |
| **Mac address** | leave **empty** — the auto search finds `MI Band 2`. If it does not, type the Bluetooth address shown in the setup screen's device info. |
| **Send Readings** | on |

Then press **Update BG manually** once (same screen). xDrip connects, hands over its
authentication key (`xDrip: pairing key received` in the device log — the device stores it),
and pushes the current value. From then on xDrip connects a few seconds after every new reading
and writes it as a text alert (`BG: 123 →`); the device shows it within a few seconds. The
device log line is `xDrip: BG: …`.

## What the device receives

- The **value and the trend arrow** of every reading. xDrip does not send the delta or the
  history: the delta and the 2-hour graph build up on the device from the values it receives,
  so the graph fills over the first hours.
- Nothing else: no alerts from xDrip, no status line. The device raises its own alarms from
  its thresholds. A short press on **BOOT** snoozes the alarm on the device **and** tells xDrip
  to snooze its own alert (the Mi Band "call reject" event).

## How it fits the sleep cycle

The device wakes about **12 seconds before** the next reading is expected and stays awake for
about 50 seconds, advertising as `MI Band 2`, so it is reachable when xDrip pushes the reading;
then it sleeps again (see [Power & buttons](Power)). If xDrip does not connect during the
window, the bottom line reads `xDrip: no reading`, the device retries a minute later three
times, then returns to the 5-minute grid. A short press on **PWR** opens a window at once.

## The Bluetooth address

In this mode the device uses a **separate Bluetooth address** (a static random address of its
own, distinct from the one it uses for the setup service and the bridge). Phones cache the
service table of a bonded address, and the table of the other modes would hide the Mi Band
services from xDrip. The [setup app](Android-app) still finds the device by its service UUID
and lists it as `MI Band 2`. The address shown in the device info is the one to give xDrip if
the automatic search does not find the band. A factory reset, an *Erase device* flash or
`unbond` change the address: clear the **Mac address** field in xDrip afterwards so that it
searches again.

## Forgetting the key

xDrip's key is stored in the device. It must be forgotten when xDrip was reinstalled or moved to
another phone, or when the device log shows `xDrip auth FAILED`:

1. In the setup screen press **Forget Mi Band key** (or type `mbforget` on the serial console).
2. In xDrip clear the **Mac address** field, so that xDrip pairs afresh.
3. Press **Update BG manually** again.

A **Factory reset** forgets the key too.
