# NFC Hacker Card

A business card that is also a working NFC tag. Tap it on a phone and it opens a link. It also harvests power from the phone to light up an LED. Designed in EasyEDA for the Hack Club hacker card workshop.

![PCB layout](images/pcb-layout.png)
![3D view](images/3D-view-front.png)
![3D view](images/3D-view-back.png)

## How it works

The NFC chip (NT3H2111W0FHKH) stores a URL and gets its power from the phone's NFC field, so the card needs no battery. The antenna is a loop of copper traces on the PCB, which is why it isn't listed as a part below. A capacitor smooths the harvested power, and an LED with a resistor lights up when a phone is nearby.

## Bill of materials

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1 | 1 | NT3H2111W0FHKH NFC chip | Stores the URL and harvests power |
| LED1 | 1 | ~2V LED | |
| R1 | 1 | 47Ω resistor | Current limit for the LED |
| C1 | 1 | 220nF capacitor | Connected between VOUT and GND |
| - | 1 | NFC antenna | Not a part: copper traces on the PCB |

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

- `gerber/` : Gerber zip for manufacturing
- `hardware/` : EasyEDA source file
- `images/` : screenshots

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
