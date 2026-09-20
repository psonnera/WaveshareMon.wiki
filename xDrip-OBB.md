# xDrip / AAPS over Bluetooth (Open Bluetooth Broadcast)

In this mode the **phone is the server**: it advertises a small Bluetooth LE service, the device
connects to it, bonds once, and from then on receives every new reading as a push — no Wi-Fi,
no cloud, and the phone needs no per-device code. The protocol is called *xDrip Open Bluetooth
Broadcast* (OBB); its specification is in the repository
([docs/xdrip-open-bluetooth-broadcast.md](https://github.com/psonnera/WaveshareMon/blob/master/docs/xdrip-open-bluetooth-broadcast.md)).

> **Status:** xDrip does not ship the OBB server yet. Until it does, the **Bluetooth bridge**
> of the [WaveShareMon app](Android-app) provides it, relaying the readings of the xDrip+ or
> AndroidAPS installed on the same phone. The pairing procedure below will be the same with
> xDrip. If you do not want an extra app on the phone, look at [xDrip Mi Band](Mi-Band-2).

## 1. Set the device source

In [Device setup](Device-setup) leave **Data source** on *xDrip / AAPS through this phone
(Bluetooth)* (the default), write the configuration and disconnect. While the setup app is
connected the device does not look for the bridge, so also leave setup mode (**Setup mode off**
command, hold BOOT 3 s, or wait 10 minutes). The bottom line reads `xDrip: scanning`.

## 2. Choose the inputs of the bridge

Press **Bluetooth bridge** on the setup screen and tick, under **Readings from**, where the
readings come from (any combination — duplicates are removed on their timestamp):

| Input | Enable in the other app |
|---|---|
| **xDrip+ Broadcast Service API** | xDrip: **Settings › Inter-app settings › Broadcast Service API**. The bridge registers itself with xDrip; there is no package name to enter. Also carries xDrip's alerts and its status line. **Ask xDrip now** requests the latest reading. |
| **AndroidAPS status broadcast** | AAPS: **Config Builder › Synchronization › Samsung Tizen**. Carries glucose, trend, delta and the IOB/COB line. |
| **xDrip+ Compatible Broadcast** (older API) | xDrip: **Settings › Inter-app settings › Broadcast locally**; if **Identify receiver** is used, add `com.psonnera.xdripobb` to it. |

Two more switches: **Forward xDrip alerts to the device** and **Forward the IOB / COB status
line** (the device needs *Show OBB status line* on to display it).

## 3. Pair the device with the phone

The bond is created only while the bridge's **pairing window** is open, and Android asks you to
confirm it. With the device awake (press **PWR** shortly if it sleeps) and within a few metres:

1. Switch the **Bluetooth bridge** on.
2. Press **Pairing mode (60 s)**. The device finds the phone within a few seconds and asks to
   pair.
3. Android shows a **Pairing request** notification (on some phones a dialog directly). Open
   it and tap **Pair**.

   ![Pairing request notification](images/pair-notification.png)
   ![First pairing dialog](images/pair-dialog-1.png)

4. **The phone then asks for the PIN.** A second *Pairing request* notification appears right
   after the first *Pair*; open it and type the **6-digit code shown on the device's screen** —
   `PIN 123456` in the setup box of the status page, or a *Pairing code* page if the device was
   already showing readings — then tap **OK**. The first prompt is Android's consent to the
   incoming request; the PIN makes the bond *authenticated*, which is what lets the device
   reconnect silently after every sleep (see
   [Troubleshooting](Troubleshooting#reconnecting-asks-to-pair-again)).

   ![PIN dialog](images/pair-dialog-pin.png)

5. Both steps must be done within **30 seconds** of the device connecting (both sides time out
   after 30 s); if you were too slow, press **Pairing mode** again and repeat — the device
   retries every 30 seconds while it is awake.

When it works, the bridge's log shows `bond state … BONDED`, `subscribe 0002` and the reading it
pushed, the device log shows `time set by phone` and `xDrip connected`, the Bluetooth icon in
the top-right corner turns black and the screen shows the current value within a few seconds
(the server always pushes the latest reading right after a subscription — no need to wait for
the next 5-minute cycle).

The bond is stored on both sides and the phone lists the device as `WaveshareMon-XXXX` in its
Bluetooth settings. From now on the device connects on its own at every wake (see
[Power & buttons](Power)): it starts the encryption with the stored key as soon as the link is
up, before Android's own security request, so a reconnection after a wake or a reboot is silent
and takes about two seconds — no pairing window, no prompt.

> If the phone has forgotten the device (Bluetooth settings › **Forget**, a cleared Bluetooth
> cache, a new phone), open **Pairing mode** on the bridge screen again: the device notices the
> lost bond and pairs afresh by itself within a minute. See
> [Troubleshooting → the two sides disagree](Troubleshooting#the-two-sides-disagree-about-the-bond).

## What the device receives

- **Glucose** with delta, trend and age, every reading (about every 5 minutes).
- **Time**: the phone's clock and time zone, read once per connection, so no time zone
  setting is needed in this mode.
- **Alerts** forwarded from xDrip (*Forward xDrip alerts* switch): urgent low/high sound like a
  local alarm, the others like a warning, and the label is shown on the bottom line for
  30 minutes or until xDrip clears the alert.
- **Status line** (optional, *Forward the IOB / COB status line* in the bridge, *Show OBB
  status line* on the device): the IOB/COB line of xDrip or AAPS, such as `IOB 1.25U  COB 12g`,
  shown on the bottom line.

The device also keeps its own low/high thresholds and sounds its own alarms from the values it
receives, whether or not the bridge forwards alerts.

## Removing the bond

To pair the device with another phone, or to start over: **Forget** the device in the bridge
screen (or in the phone's Bluetooth settings) **and** reset the device's side — the serial
command `unbond` (keeps the settings), the **Factory reset** command in the setup screen (clears
the settings too), or simply open **Pairing mode** again: the device drops its stale bond by
itself and pairs afresh. See [Troubleshooting](Troubleshooting) if the two sides disagree.
