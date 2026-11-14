# Build Guide

This guide takes you from a bare AR500 plate and a parts order to a calibrated target reporting hits to your phone. It pulls the build-relevant steps from the project's design documents into one sequence. Where a step needs the reasoning behind a choice, it links to the relevant section of the [system design](https://github.com/somekid6/OpenGong/blob/main/docs/System-Design.md).

> [!WARNING]
> OpenGong has not yet been fully built or live-fire tested. Expect to find rough edges, and treat every figure for accuracy, range and holding strength as an estimate until your own tests confirm it.

![System wiring: five piezo sensors, analog board, Heltec V3, LoRa, receiver, web app](https://raw.githubusercontent.com/somekid6/OpenGong/main/docs/images/system-wiring.svg)

## What you are building

Two assemblies:

- **The target end**, behind the plate. Five piezo discs glued to the back of the plate, each in a magnetic cover pod, wired to a custom analog board. A Heltec WiFi LoRa 32 V3 plugs into that board, timestamps the five comparator outputs in hardware, solves the impact position and sends it over LoRa. The board sits in a sealed box hung from the plate's hanger hardware. The antenna and USB power bank sit on a fixed post to one side.
- **The receiver**, at the firing line. A second, stock Heltec V3 with a dipole antenna. It acknowledges each shot, plots it on its OLED, and runs its own Wi-Fi network with a web app that draws your plate to scale with every hit.

## The eleven steps

| Step | What you do | Waiting on |
| --- | --- | --- |
| [1. Get the Project Files](Step-1-Get-the-Project-Files) | Download or clone the repository: board files, print models and firmware | |
| [2. Parts and Tools](Step-2-Parts-and-Tools) | Order everything, and check you have the tools | |
| [3. Order the Analog Board](Step-3-Order-the-Analog-Board) | Upload the gerbers to a board house | Part delivery (1–3 weeks) |
| [4. Print the Jig and Covers](Step-4-Print-the-Jig-and-Covers) | Set the OpenSCAD parameters to your parts, print, assemble the jig, fit magnets to the pods | Can run while you wait for boards |
| [5. Assemble the Analog Board](Step-5-Assemble-the-Analog-Board) | Solder the board, check for shorts, set the threshold | Boards and parts |
| [6. Flash the Firmware](Step-6-Flash-the-Firmware) | Install PlatformIO, flash target and receiver, check them against each other with a synthetic shot | Two Heltec boards |
| [7. Glue and Wire the Sensors](Step-7-Glue-and-Wire-the-Sensors) | Sand the plate, seat the jig, glue the discs, solder and pot the leads, wire to the board | Jig, plate, discs |
| [8. Bench Bring-Up](Step-8-Bench-Bring-Up) | Timer sync, threshold, tap test | Everything above |
| [9. Calibrate](Step-9-Calibrate) | Punch taps through the jig, fit wave speed and channel delays, check against held-out points | |
| [10. Enclosure and Mounting](Step-10-Enclosure-and-Mounting) | Box the electronics, hang it from the plate, fit the pods and clips, mount antenna and power bank | Calibrated target |
| [11. Range Setup and First Shots](Step-11-Range-Setup-and-First-Shots) | Signal range test, plate angle and shield, first live fire, web app | |

Steps 3 and 4 are independent and can start the day you order parts. Step 6 only needs the two Heltec boards, so you can flash and check the radio link before the analog board arrives.

## Skills and tools you need

- **Surface-mount soldering.** The analog board uses 0805 passives and SOIC-8 ICs, which are the easiest sizes of surface-mount parts. A fine-tip iron, flux and 0.5 mm solder are enough. No stencil or reflow is needed.
- **3D printing** in PETG, on a bed of at least 220 mm for the rectangular-plate bar. Every other part fits a 130 mm bed. If you have no printer, a print service can make the parts from the exported STL files.
- **OpenSCAD**, a free program, to set the models to your parts (piezo disc diameter, punch nose diameter, cable diameter, plate size) and export STLs.
- **PlatformIO**, free, to build and flash the firmware. No programming is needed unless you change a setting such as the LoRa band.
- **A multimeter.** A cheap USB oscilloscope is optional but very helpful for seeing the sensor signals during bring-up.
- **An automatic (spring-loaded) centre punch** for calibration, and calipers for measuring the parts the models depend on.

## Cost

Parts are roughly US$130–195 plus the power bank, steel shield and antenna mast. The two Heltec boards are the biggest item. [Step 2](Step-2-Parts-and-Tools) has the full list.

## Coordinates and names used throughout

A few conventions appear on every page, so learn them once:

- **Sensors S1–S5** sit on a 120 mm radius pentagon. S1 and S2 are at the top, S4 is straight down, S3 and S5 are at the sides. Channel *n* of the analog board carries sensor S*n*.
- **Punch guides P0–P5** are the calibration fitting points: P0 at the ring centre, P1–P5 at 60 mm radius on the spokes. **H1, H2 and H4** are held-out check points at 92 mm. The firmware knows these names, so you can type `cal at P2` instead of coordinates.
- **Coordinates** are in millimetres from the ring centre, +y up as the plate hangs, with x as the shooter sees it (the front view). The jig is drawn from the back, so the OpenSCAD console prints front-view values for you.
- **The back face** is where the sensors and the jig sit. Calibration taps land on the back face. Bullets land on the front face.

## Safety, in brief

- The plate maker's rating for your round takes precedence over everything in this guide.
- No steel-core or penetrator ammunition, ever.
- Everything electronic, including every cable, stays fully behind the plate under a steel shield. Bullet splash sprays along the plate face.
- The shield protects against splash from your own plate only. On a range with other steel nearby, splash from a target beside or in front of yours can come in from the side or the front and reach the back of the plate. Place the OpenGong target well clear of other steel, out of line with it, and never directly behind or beside another plate's splash zone. If you can't, shield the box and cables on every side that faces other targets.
- Keep the LiPo off the swinging assembly; a USB power bank in its own box on a fixed post is the design.

[Step 11](Step-11-Range-Setup-and-First-Shots) has the full ammunition table and range rules. Read it before you shoot.
