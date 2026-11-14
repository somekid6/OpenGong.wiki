# Step 3: Order the Analog Board

The analog board is a 100 × 100 mm, 2-layer PCB carrying the five sensor channels. The target's Heltec V3 plugs straight into it. The receiver needs no custom board.

![Top of the analog board](images/opengong-analog-top.png)

| | |
| --- | --- |
| Size | 100 × 100 mm, 2 layers, 1.6 mm FR-4, 1 oz copper |
| Smallest feature | 0.25 mm track, 0.2 mm clearance, 0.3 mm drill. Any budget fab can make it. |
| Parts | Hand-solderable: 0805 passives, SOIC-8 ICs, SOT-23 diodes, through-hole connectors and trimmer |

## 3.1 Check the Heltec row spacing first

The board's two 18-pin sockets are **22.86 mm (0.9 in) apart, centre to centre**. Heltec's datasheet does not print this distance, so measure your module with calipers before you order. Measure from the centre of a pin in one row to the centre of the facing pin in the other row.

If your module differs, change `HELTEC_ROW_SPACING` in [tools/gen_board.py](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/tools/gen_board.py) and regenerate the board with KiCad 10's Python as described in the [analog board README](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/README.md#6-changing-the-board). Otherwise, order as-is.

## 3.2 Upload the gerbers

1. Download [opengong-analog-gerbers.zip](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/fab/opengong-analog-gerbers.zip) from the repository. It holds the copper, mask, silkscreen, paste and outline layers plus the Excellon drill files.
2. Go to any PCB service (JLCPCB, PCBWay, OSH Park, Aisler and others) and upload the zip. The site reads the size and layer count from the files.
3. Keep the defaults: 1.6 mm thickness, 1 oz copper, HASL or ENIG finish, any solder-mask colour.
4. Order the minimum quantity, usually 5. Spares are handy.
5. Don't order a stencil or assembly. You will solder the parts by hand in [Step 5](Step-5-Assemble-the-Analog-Board).

At the large budget fabs, 100 × 100 mm is the largest size in the cheapest price tier, so five boards cost a few dollars plus shipping.

## 3.3 Order the parts

If you haven't already, order the board parts from [Step 2, section 2.2](Step-2-Parts-and-Tools#22-analog-board-parts). The [BOM CSV](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/fab/opengong-analog-bom.csv) can be uploaded directly to most distributors' BOM tools.

Two parts are easy to get wrong:

- **The comparators must be TLV3502** or another push-pull dual comparator in the same SOIC-8 pinout. The board has no pull-up resistors, so an open-drain part such as the LMV393 will not work.
- **The five 1 nF capacitors must be C0G/NP0.** They set the 48 kHz high-pass corner on each channel, and an X7R part drifts with temperature and voltage.

## 3.4 While you wait

Download the two drawings you will want at the bench:

- [Schematic (PDF)](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/docs/opengong-analog-schematic.pdf)
- [Assembly drawing (PDF)](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/docs/opengong-analog-assembly.pdf), which shows where each reference designator sits on the board.

## Next

[Step 4: Print the Jig and Covers](Step-4-Print-the-Jig-and-Covers), which you can do while the boards are in transit.
