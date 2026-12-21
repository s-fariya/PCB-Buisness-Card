---
title: "https://github.com/s-fariya/PCB-Buisness-Card"
github: "https://github.com/s-fariya/PCB-Buisness-Card"
description: "NFC business card: a PCB that sends your link to any phone that taps it! "
created_at: "2026-12-18"
total_time: "7h 12m"
---

# December 18, 2026: Finished the NFC business card schematic in EasyEDA
<!-- fabricate:entry 6736 -->

Today I finished the schematic for my NFC business card (the Hack Club hacker card) in EasyEDA. I followed the Hack Club workshop guide step by step. I made an account, started a new project, searched the parts library, and placed each component with JLCPCB Assembled selected so the parts can be manufactured.

The card uses four parts: an NT3H2111W0FHKH NFC chip, a 2V LED, a 47Ω resistor, and a 220nF capacitor. I also added an NFC antenna, which isn't a real part but a loop of copper traces on the PCB. To find it, I searched for 25X48MM_NFC_ANTENNA in the library and switched the filter from JLCPCB Assembled to User Contributed, since it doesn't get soldered onto the board.

Then I connected everything with the wire tool as the guide showed. The capacitor goes between VOUT and GND, the antenna connects to the LA and LB pins, VCC connects to VOUT, and the LED and resistor go between VOUT and GND. This lets the chip take power from a phone and light up the LED when you tap it.

Next I'll convert the schematic to a PCB, place the parts inside the board outline, route the traces, and add my name and a QR code on the silkscreen.

![](https://fabricate.hackclub-assets.com/b09052741c14c15452f2de3b8a4edb5dc18d1afbc0b45b890fb04aa1bfad3d9f/image-png/image.png)

**Total time spent: 42m**

# December 20, 2026: Finished my NFC hacker card PCB: layout, DRC and silkscreen
<!-- fabricate:entry 7062 -->

Today I finished the PCB for my NFC business card in EasyEDA, following the Hack Club workshop guide. I converted the schematic to a PCB, set a rounded-rectangle board outline, placed the LED, resistor, capacitor and NFC chip, and routed the traces so every connection was made.

This was my first time using EasyEDA, so I ran into a lot of problems. When I ran the Design Rule Check, I got 12 errors. Some had negative numbers, which means copper was overlapping, so I couldn't ignore them. The worst were from a trace that crossed over the antenna turns and could have shorted the coil. I deleted it and redrew that connection on the bottom layer instead.

Deleting it left one pin (U1_8) unconnected, and redrawing it made new errors. Each time I moved a trace to fix one error, another appeared, because the chip's pads are very close together. In the end I got the list down to 7 errors and every connection was complete.

The errors that wouldn't go away had the same numbers every time, even before I changed anything. They were all around the antenna's own corner and end pad, so I think it's a known issue with the antenna footprint. On Slack, someone posted the same kind of errors from their own board in KiCad, all inside the antenna part. That made me more confident they're harmless.

After that I moved on to the design. I switched to the TopSilkLayer and used the Text tool to add my name and contact info, then generated a QR code and imported it as an image so it prints on the board. I checked everything in the 3D view to make sure the text and the QR code are the right way round and sit clear of the pads.

What I learned: how PCB layers work (copper, soldermask and silkscreen), how to read the DRC list, that a negative number means overlapping copper, and that a short, straight trace is better than a long loop around the chip. Also, the URL isn't put in the PCB design. It's written into the NFC chip with a phone app after the board arrives.

Next I'll export the Gerber files and update github.


![](https://fabricate.hackclub-assets.com/7e86ce50df26920a20048f216b113273ac26514eba01eed75d7a7b0072a06ed4/image-png/image.png)
![](https://fabricate.hackclub-assets.com/cb8e24ca882422203a4af917879414b357a2177b28f47134b15f9090fedf0f15/image-png/image.png)
![](https://fabricate.hackclub-assets.com/3a8dbe2aed6f15d67cba6e2cb5728e0a1864af72491d1c93419ee11285014096/image-png/image.png)
![](https://fabricate.hackclub-assets.com/8216a4da54ea241790d506f81f2e97ada7a2f1d556e4608f5f1d6c4f22f6ef3c/image-png/image.png)

![](https://fabricate.hackclub-assets.com/0984e880d5bd35bdf42e0b49df0d1626a9ad3ea84c3f4958683754e22c47ec25/image-png/image.png)

![](https://fabricate.hackclub-assets.com/40d8a81e3e1d22659bad0222a0123685d2042961931b8513c019aac73711658e/image-png/image.png)


![](https://fabricate.hackclub-assets.com/71a066dd613ac7e68e45437223f47c735c582e80e8ede16284f5460db68ecda8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/64d818d8cd4f6d65165dbfbcbb3aa7ea3f8f8ffce920255bafc8265bea81c96e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9201ea303919fdc62676f7478e1c622efc7b93b569c1fe55f124b287ac156a34/image-png/image.png)
![](https://fabricate.hackclub-assets.com/f2324fa3c98f79d145ee7f5620ee1133f31f2efc8d010e2820aa6bf0501af54e/image-png/image.png)

**Total time spent: 4h 30m**

# December 21, 2026: BOM, JLCPCB order and GitHub repo for my NFC card
<!-- fabricate:entry 7165 -->

Today I finished the last stage of my NFC business card: getting it ready to be manufactured and publishing the project on GitHub.

First I built a bill of materials with the exact parts (NFC chip, LED, 47Ω resistor and 220nF capacitor), their LCSC part numbers and links, and the costs. Then I set up my order on JLCPCB with assembly, so they solder the parts on for me. The NFC chip is only 1.6 x 1.6 mm, so I couldn't realistically solder it by hand.

My first quote was $46, because it was on JLCPCB's Standard assembly tier, which has big setup and stencil fees. I found that the Economic tier is much cheaper, but it only allows certain board options. After I switched the surface finish to HASL with lead, the quote dropped to $20.78 before shipping. With $19 shipping and a discount, my total is $29.00.

I also learned a few ordering details: JLCPCB adds the edge rails, the antenna isn't a part so I told it not to place anything for it, and the customs description should honestly match the board (DIY hobby circuit board).

Then I exported my EasyEDA project files and the Gerbers, and put them on GitHub with my screenshots, a BOM.csv, and a README that explains how the card works, the parts, the cost, and how to write a URL to the chip after it arrives.

I still have some DRC warnings around the antenna footprint. Someone else's board for the same card showed similar ones, so I think they're a known footprint issue, but I won't know for sure until I test the physical card.

Next, when the board arrives, I'll write my URL to the chip with an NFC app, test it with a phone, and update the README with the result.

![](https://fabricate.hackclub-assets.com/aa91afec7955cdeea14ed913e26ffa2e4ab765bfe70bb0258e7e92f52f7e652d/image-png/image.png)
![](https://fabricate.hackclub-assets.com/30ddec447337f50073f194550e28822c7f2614ed167a42d134279624a610bf31/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9a51f673867ecb96443e6fe2185adeb4fd75a0ff669ee207c4e6b63c230937d8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/e30d70225865035b579c8f3dc879aba34b90de657aa5629ea0cd81cd285142ec/image-png/1797825236616_image.png)

**Total time spent: 2h**

