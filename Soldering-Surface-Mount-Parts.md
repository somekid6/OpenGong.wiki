# Soldering Surface Mount Parts

Most of the analog board in [Step 5](Step-5-Assemble-the-Analog-Board) is surface mount: six SOIC-8 chips, five SOT-23 diodes and about fifty 0805 resistors and capacitors. If you've only soldered through-hole parts before, this looks harder than it is. These are among the largest surface-mount packages, and you can solder all of them with an ordinary fine-tip iron. This page covers the techniques and links a good video so you can watch them first.

## Watch first

[![EEVblog #186 – Soldering Tutorial Part 3 – Surface Mount](https://img.youtube.com/vi/b9FC9fAlfQE/hqdefault.jpg)](https://www.youtube.com/watch?v=b9FC9fAlfQE)

**[EEVblog #186 – Soldering Tutorial Part 3 – Surface Mount](https://www.youtube.com/watch?v=b9FC9fAlfQE)** (Dave Jones, EEVblog). It covers tack and reflow for two-terminal parts, drag soldering for ICs, and fixing bridges with flux and braid. It also shows solder paste and hot air, which you don't need for this board. The video works on finer-pitch chips than OpenGong uses, so the SOIC-8s here will be easier.

For a short written walkthrough with photos, see Wayne and Layne's [Hand Soldering SMT](https://www.wayneandlayne.com/?p=453).

## What you need

| Item | Notes |
| --- | --- |
| Temperature-controlled iron with a fine tip | A small chisel tip (1–2 mm) is easier than a needle point. It holds more heat and suits drag soldering. About 330–350 °C for leaded solder, 350–370 °C for lead-free. The [Pinecil](https://pine64.org/devices/pinecil/) is an inexpensive option that works well. It runs from a USB-C PD power supply. Buy it from the PINE64 store or an authorised reseller, because counterfeits are common. |
| Flux | A no-clean flux pen or tacky flux in a syringe. **This matters more than anything else on the list.** Solder flows where the flux is. |
| 0.5 mm solder | Leaded (63/37 or 60/40) is the most forgiving. |
| Fine tweezers | Straight or curved, ESD-safe if you have them |
| Desoldering braid (wick) | 1.5–2 mm wide, for removing bridges and excess solder |
| Magnification | A loupe, magnifying lamp or phone camera zoom, for inspecting joints |
| Isopropyl alcohol and an old toothbrush | For cleaning off flux afterwards |

## Technique 1: Tack and reflow (resistors, capacitors, diodes)

Use this for every 0805 part, the BAV99 diodes and the ferrite bead.

1. Put a small blob of solder on **one** pad only.
2. Hold the part in the tweezers and melt that blob with the iron. Slide the part into place, flat on the board, then lift the iron away. Hold the part still for a second while the solder sets.
3. Check that the part is flat and centred across both pads. If it isn't, reheat the joint and nudge the part into place.
4. Solder the other pad(s) normally: touch the iron to the pad and the part's end together, then feed in a little solder.
5. Go back and touch up the first joint with a dab of flux, so both joints are smooth and shiny.

A good joint forms a small concave fillet from the pad up the end of the part. A ball of solder sitting on top usually means too little heat or flux.

Work one value at a time. Open one bag of resistors, fit every location that takes that value, and close the bag again. 0805 resistors are marked with tiny codes and capacitors aren't marked at all, so a mixed-up part is hard to identify later.

## Technique 2: Tack the corners, then drag solder (SOIC-8 chips)

Use this for U1–U6.

1. **Check pin 1** against the silkscreen before any solder goes down. Fixing a chip soldered on the wrong way round is the most tedious repair on the board.
2. Put a small blob of solder on **one corner pad**.
3. Place the chip with tweezers, reheat that blob to tack its corner pin, and check that **all eight pins** sit centred on their pads. Adjust until they do.
4. Tack the diagonally opposite corner pin. The chip is now fixed in place.
5. Flux the remaining pins generously.
6. Solder the other pins. Either do them one at a time (iron on pad and pin, a touch of solder), or **drag solder**: load a small bead of solder on the iron tip and draw it slowly along the row of pins. The flux pulls the solder onto each pin and off the gaps between them.
7. Add more flux and run the iron along the row again to tidy it up.

## Fixing bridges

A bridge is solder joining two neighbouring pins. They're common and easy to fix:

- **First try flux alone.** Add flux to the bridge and drag a **clean** iron tip away from the chip along the pins. Often the solder simply splits back onto the two pins.
- **If that doesn't work, use braid.** Lay the braid over the bridge, add flux, and press the iron on top of the braid for a couple of seconds. Lift the braid and iron off **together**, so the braid doesn't solder itself to the pins.

Braid can also remove solder from a pin that has too much, or clear a chip's pads if you need to remove it.

## Inspect and clean

1. Clean the flux off with isopropyl alcohol and a toothbrush. You can't see bridges properly through flux residue.
2. Inspect every joint under magnification, tilting the board so you can see between the pins.
3. Reflow any joint that looks dull, grainy or balled up, using fresh flux.
4. Then do the continuity checks in [Step 5.4](Step-5-Assemble-the-Analog-Board#54-check-before-fitting-the-heltec) before you power the board.

## Tips

- **Practise first** if you can. A cheap SMD practice kit, or an old scrap board, takes less than an hour and makes the real board go much faster.
- **Keep the tip clean and tinned.** Wipe it on brass wool and add a little fresh solder before each part. A dirty tip won't transfer heat.
- **Don't hold the iron on a joint for too long.** If the solder won't flow within a few seconds, stop, add flux and try again. Holding the iron there longer can lift a pad off the board.
- **Lost parts.** 0805 parts jump out of tweezers. Work over a light-coloured, clear surface and keep the spares from [Step 2](Step-2-Parts-and-Tools) handy.
- **Ventilation.** Flux fumes irritate the lungs. Use a fan or fume extractor that pulls the smoke away from your face, and wash your hands after handling leaded solder.

## Back to

[Accessories and Tips](Accessories-and-Tips)
