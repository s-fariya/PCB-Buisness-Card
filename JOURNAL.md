---
title: "https://github.com/s-fariya/PCB-Buisness-Card"
github: "https://github.com/s-fariya/PCB-Buisness-Card"
description: "NFC business card: a PCB that sends your link to any phone that taps it! "
created_at: "2026-12-18"
total_time: "42m"
---

# December 18, 2026: Finished the NFC business card schematic in EasyEDA
<!-- fabricate:entry 6736 -->

Today I finished the schematic for my NFC business card (the Hack Club hacker card) in EasyEDA. I followed the Hack Club workshop guide step by step. I made an account, started a new project, searched the parts library, and placed each component with JLCPCB Assembled selected so the parts can be manufactured.

The card uses four parts: an NT3H2111W0FHKH NFC chip, a 2V LED, a 47Ω resistor, and a 220nF capacitor. I also added an NFC antenna, which isn't a real part but a loop of copper traces on the PCB. To find it, I searched for 25X48MM_NFC_ANTENNA in the library and switched the filter from JLCPCB Assembled to User Contributed, since it doesn't get soldered onto the board.

Then I connected everything with the wire tool as the guide showed. The capacitor goes between VOUT and GND, the antenna connects to the LA and LB pins, VCC connects to VOUT, and the LED and resistor go between VOUT and GND. This lets the chip take power from a phone and light up the LED when you tap it.

Next I'll convert the schematic to a PCB, place the parts inside the board outline, route the traces, and add my name and a QR code on the silkscreen.

![](https://fabricate.hackclub-assets.com/b09052741c14c15452f2de3b8a4edb5dc18d1afbc0b45b890fb04aa1bfad3d9f/image-png/image.png)

**Total time spent: 42m**
