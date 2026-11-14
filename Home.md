# OpenGong wiki

OpenGong is an open-source electronic steel target. Five piezo sensors glued to the back of an AR500 plate time the shock wave from each impact, and an ESP32-S3 locates the hit to about 5 mm by time-difference-of-arrival multilateration. A LoRa radio sends each hit to a receiver at the firing line, which draws it on a web app on your phone.

> [!WARNING]
> **Work in progress.** OpenGong is incomplete and not yet fully built or tested. Designs, firmware and documentation may change, and parts of the system may not work as described. Build at your own risk.

## Start here

- **[Build Guide](Build-Guide)**: the whole build, start to finish, in eleven steps. Begin with [Step 1: Get the Project Files](Step-1-Get-the-Project-Files).
- **[Troubleshooting](Troubleshooting)**: symptoms and fixes for bring-up, calibration and the radio link.
- **[Accessories and Tips](Accessories-and-Tips)**: optional extras and how-tos, such as [etching an aiming target](Acid-Etch-an-Aiming-Target) onto the plate face.

## Reference documents in the main repository

The wiki is the step-by-step guide. The design reasoning, schematics and source files live in the [OpenGong repository](https://github.com/somekid6/OpenGong):

| Document | What it covers |
| --- | --- |
| [System design](https://github.com/somekid6/OpenGong/blob/main/docs/System-Design.md) | Architecture, accuracy budget, sensors, mounting, solver, calibration, radio link, ammunition and safety |
| [Wiring diagram](https://github.com/somekid6/OpenGong/blob/main/docs/Wiring-Diagram.md) | Per-channel circuit, shared bias and threshold, Heltec pin map |
| [Analog board](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/README.md) | Gerbers, BOM, assembly and bring-up for the 5-channel front end, plus the KiCad project |
| [Placement jig](https://github.com/somekid6/OpenGong/blob/main/Placement%20Jig/README.md) | The OpenSCAD sensor and punch-guide jig |
| [Sensor covers](https://github.com/somekid6/OpenGong/blob/main/Sensor%20Cover/README.md) | The OpenSCAD cover pods and cable clips |
| [Firmware](https://github.com/somekid6/OpenGong/blob/main/firmware/README.md) | Target and receiver firmware, console commands, calibration, web app, radio link |

## Safety

Follow your plate maker's rating for the round you shoot. Never use steel-core or penetrator rounds. Keep all electronics and cables fully behind the plate under a steel shield. That shield only stops splash from your own plate, so keep the target clear of and out of line with other steel, or shield every side that faces nearby targets. [Step 11](Step-11-Range-Setup-and-First-Shots) has the plate-rating table and range setup rules.
