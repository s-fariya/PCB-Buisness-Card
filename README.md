# NFC Buisness Card

A business card that is also a working NFC tag. Tap it on a phone and it opens a link. It also harvests power from the phone to light up an LED. Designed in EasyEDA.

![PCB layout](images/pcb-layout.png)
![3D view](images/3D-view-front.png)
![3D view](images/3D-view-back.png)

## How it works

The NFC chip (NT3H2111W0FHKH) stores a URL and gets its power from the phone's NFC field, so the card needs no battery. The antenna is a loop of copper traces on the PCB, which is why it isn't listed as a part below. A capacitor smooths the harvested power, and an LED with a resistor lights up when a phone is nearby.

## Bill of materials

| Ref | Qty | Part | Package | LCSC | Notes |
|---|---|---|---|---|---|
| U1 | 5 | NXP NT3H2111W0FHKH NFC chip | XQFN-8 (1.6x1.6) | [C710403](https://www.lcsc.com/product-detail/C710403.html) | Stores the URL and harvests power (Extended part; included in PCBA) |
| LED1 | 5 | KT-0805Y yellow LED (~2V) | 0805 | [C2296](https://www.lcsc.com/product-detail/C2296.html) | Lights up when a phone is nearby (included in PCBA) |
| R1 | 5 | UNI-ROYAL 0603WAF470JT5E 47Ω resistor | 0603 | [C23182](https://www.lcsc.com/product-detail/C23182.html) | Current limit for the LED (included in PCBA) |
| C1 | 5 | Samsung CL10B224KA8NNNC 220nF capacitor | 0603 | [C21120](https://www.lcsc.com/product-detail/C21120.html) | Connected between VOUT and GND (included in PCBA) |
| - | 5 | NFC antenna | - | - | Copper traces on the PCB (not an assembled part) |

The full cost breakdown is in [`BOM.csv`](BOM.csv).

### Cost summary (5 boards, assembled by JLCPCB)

| Item | Cost |
|---|---|
| Bare PCB (2 layers, black, 1.6mm, HASL with lead) | $4.00 |
| Economic PCBA (top-side assembly, parts & fees) | $16.78 |
| Shipping (estimated) | $18.30 |
| Coupon discount | -$10.00 |
| **Total** | **$29.08** |
## Schematic

![Schematic](images/schematic-nfc.png)

- The capacitor is connected between VOUT and GND.
- The antenna is connected between the LA and LB pins.
- VCC is connected to VOUT.
- The LED and resistor are connected between VOUT and GND.

## PCB

- Designed in EasyEDA as a 2-layer board.
- Board outline: rounded rectangle (88.9 mm x 50.8 mm, 4 mm corner radius).
- Silkscreen on the top layer: my name, contact info and a QR code.

## Known DRC warnings

The design rule check shows a few errors around the antenna's inner corner and end pad. They appeared with the same values before I changed anything, and someone else's hacker card board showed similar errors inside the antenna part, so I believe they come from the antenna footprint. All connections are routed. I'll update this section once I've tested the physical board.

## Files

- `Gerbers/` : Gerbers zip for manufacturing
- `hardware/` : EasyEDA source file
- `images/` : Screenshots

## Writing a URL to the card

The URL isn't part of the PCB design. It's saved in the NFC chip after the board arrives.

1. Install an NFC app that can write tags and send custom commands, such as NFC Tools (iOS or Android).
2. Initialize the chip by sending this command (needed on a fresh chip):

```
A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00
```

3. Write a URL/URI record with your link.
4. Tap the card on a phone to test it.

## Credits

Based on the [Hack Club hacker card workshop](https://jams.hackclub.com/jam/hacker-card).
