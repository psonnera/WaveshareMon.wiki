# Battery

The boards run from a single-cell **3.7 V lithium-polymer battery** plugged into the **BAT**
socket next to the USB-C port, and charge it over USB-C.

**The connector is the 2-pin, 1.25 mm pitch type** — sold as **"JST 1.25 mm"**, **MX1.25** or
Molex PicoBlade (51021). That is what to look for when buying a cell: the common **JST PH (2.0 mm)**
and **JST XH (2.5 mm)** plugs found on many hobby cells do **not** fit, and neither do the
1.0 mm ones. Adapter leads between these families exist if you already own a cell with another
plug; check the polarity again after adapting. Waveshare sells the board with or without a cell; its own cell is a **502535** (5.0 × 25 ×
35 mm, 400–500 mAh). The connector and the bay are the same on the three boards.

![BAT connector polarity and the MX1.25 plug](images/battery.png)

## Polarity — check before you plug

**The plug is keyed, but the wires are not standardised.** Batteries sold with an MX1.25 plug
come with either wire order, and a reversed cell can damage the charger. Before plugging one in,
hold the plug next to the socket and check:

- the **red** wire (+) goes to the pin marked **+** — the pin nearest the corner screw and the
  USB-C port;
- the **black** wire (–) goes to the pin marked **–**, the one towards the speaker connector.

If your cell has them the other way round, do not force it into the socket the wrong way. Lift
the small metal tab of each contact inside the plug housing with a needle, pull the two contacts
out and swap them, then push them back until they click.

## Inserting the plug

The plug only fits one way: the side with the two small latch bumps (the *front* in the picture)
faces up, away from the board, and the flat side (*back*) faces the board. Push it straight in
until it seats; do not push it in at an angle. To remove it, pull on the plug housing, never on
the wires.

## Which cell fits

Use a cell **with a protection board** (over-discharge / over-charge protection, which nearly
all small LiPo cells have), 2 wires and the **1.25 mm ("JST 1.25" / MX1.25) plug** described
above; a 3-wire cell (with a temperature sensor) works too if
the third wire is left unconnected. The bay inside the case is about **28 × 43 mm and 6 mm
deep**, so cells larger than the vendor's fit:

| Model | Size (T × W × L, mm) | Capacity | Notes |
|---|---|---|---|
| **602540** | 6.0 × 25 × 40 | 550–600 mAh | Best fit. Rated 550 mAh at 6.0 × 25 × 40 including the protection board by some sellers, 600 mAh by others. |
| 602535 | 6.0 × 25 × 35 | 500 mAh | 5 mm shorter, leaving room for the wires. |
| 502540 | 5.0 × 25 × 40 | 500 mAh | Leaves 1 mm of room in thickness. Also sold as a 3-wire version with a temperature sensor. |
| 502535 | 5.0 × 25 × 35 | 400 mAh | The vendor's cell; it fits, obviously. |
| 582728 | 5.8 × 27 × 28 | 400 mAh | 3-wire version with sensor. Short and wide; only worth it if length is tight. |
| 502040 / 402040 | 5 or 4 × 20 × 40 | 280–450 mAh | Less capacity than the options above. |

Model numbers encode the size: the first digit is the thickness in millimetres, the next two the
width and the last two the length. Check the seller's dimensions *including* the protection
board and the wire exit, which add a millimetre or two.

## Charging and what to expect

- The board charges the cell over USB-C; the battery icon on the top line shows the level and
  the percentage. On USB with no cell the icon becomes a plug.
- Runtime depends far more on the radio windows and screen refreshes than on the cell: see
  [Power & buttons](Power#what-to-expect-from-the-battery).
- A firmware update on battery needs **30 % or more**; below that, plug the USB cable in first.
- Holding **PWR** for 2 s powers the device off; on battery this really cuts the power (the
  e-paper keeps its image). Press PWR to start again.
