# xDrip over Bluetooth (Open Bluetooth Broadcast)

In this mode the **phone is the server**: it advertises a small Bluetooth LE service, the device
connects to it, bonds once, and from then on receives every new reading as a push — no Wi-Fi,
no cloud, and the phone needs no per-device code. The protocol is called *xDrip Open Bluetooth
Broadcast* (OBB); its specification is in the repository
([docs/xdrip-open-bluetooth-broadcast.md](https://github.com/psonnera/WaveshareMon/blob/main/docs/xdrip-open-bluetooth-broadcast.md)).

> **Status:** xDrip does not ship the OBB server yet. Until it does, the
> [xDrip OBB app](Android-app) provides it, either with real readings relayed from the xDrip
> installed on the same phone (*xDrip bridge*), or with manual / simulated values for testing.
> The pairing procedure below will be the same with xDrip.

## 1. Set the device source

In [Device setup](Device-setup) leave **Data source** on *OBB (BLE from xDrip)* (the default),
write the configuration and disconnect. While the setup app is connected the device does not
look for the glucose server, so also leave setup mode (**Setup mode off** command, hold BOOT
3 s, or wait 10 minutes). The bottom line reads `xDrip: scanning`.

## 2. Choose the glucose source in the app

On the app's main screen, under **Glucose source**:

- **xDrip bridge** — real readings from xDrip+. In xDrip+ enable **Settings › Inter-app
  settings › Broadcast locally**, and in the same screen enter `com.psonnera.xdripobb` in
  **Identify receiver**. The second step is mandatory: since Android 8 xDrip must address the
  receiving app explicitly. The app then re-broadcasts every xDrip reading to the device, with
  the delta and trend arrow computed by xDrip.
- **Simulator** — a random walk around 120 mg/dl, one reading every *Interval* seconds
  (300 by default; the **10 s** button makes it fast). Handy to see the screen react.
- **Manual** — type a value, a delta and a trend and press **Send now**.

## 3. Pair the device with the phone

The bond is created only while the app's **pairing window** is open, and Android asks you to
confirm it. With the device powered on and within a few metres:

1. Switch the **OBB server** on.
2. Press **Pairing mode (60 s)**. The device finds the phone within a few seconds and asks to
   pair.
3. Android shows a **Pairing request** notification (on some phones a dialog directly). Open
   it and tap **Pair**.

   ![Pairing request notification](images/pair-notification.png)
   ![First pairing dialog](images/pair-dialog-1.png)

4. **Android 11 asks a second time.** A new *Pairing request* notification appears right after
   the first *Pair*; open it and tap **Pair** again. The first prompt is Android's consent to
   the incoming request, the second is the pairing confirmation itself — the bond only
   completes after both.

   ![Second pairing dialog](images/pair-dialog-2.png)

5. Both prompts must be confirmed within **30 seconds** of the device connecting (both sides
   time out after 30 s); if you were too slow, press **Pairing mode** again and repeat — the
   device retries every 30 seconds.

When it works, the app's log shows `bond state … BONDED`, `subscribe 0002` and the reading it
pushed, the device log shows `time set by phone` and `xDrip connected`, the Bluetooth icon in
the top-right corner turns black and the screen shows the current value within a few seconds
(the server always pushes the latest reading right after a subscription — no need to wait for
the next 5-minute cycle).

The bond is stored on both sides. Later connections need no pairing window: when the app
restarts or Bluetooth is toggled, the device reconnects on its own and the phone lists it as
`WaveshareMon-XXXX` in its Bluetooth settings.

> If a reconnection ever ends in `pairing failed` and the phone shows a fresh *Pairing request*,
> the two sides have fallen out of sync — see
> [Troubleshooting → the two sides disagree](Troubleshooting#the-two-sides-disagree-about-the-bond).

## What the device receives

- **Glucose** with delta, trend and age, every reading (about every 5 minutes).
- **Time**: the phone's clock and time zone, read once per connection, so no time zone
  setting is needed in this mode.
- **Alarms** raised by the server (*Broadcast alarms* switch): urgent low/high sound like a
  local alarm, the others like a warning, and the label is shown on the bottom line for
  30 minutes or until the server sends *All clear*.
- **Status line** (optional, *Broadcast status line* in the app, *Show OBB status line* on the
  device): a free text such as `IOB 1.25U  COB 12g`, shown on the bottom line.

The device also keeps its own low/high thresholds and sounds its own alarms from the values it
receives, whether or not the server broadcasts alarms.

## Removing the bond

To pair the device with another phone, or to start over: **Forget** the device in the app (or
in the phone's Bluetooth settings) **and** reset the device's side — either the **Factory
reset** command in the setup screen (this clears the settings too) or, when the phone refuses it
long enough, the device drops its stale bond by itself and pairs afresh at the next pairing
window. See [Troubleshooting](Troubleshooting) if the two sides disagree.
