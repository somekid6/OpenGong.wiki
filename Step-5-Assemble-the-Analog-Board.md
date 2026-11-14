# Step 5: Assemble the Analog Board

Solder the parts onto the bare board from [Step 3](Step-3-Order-the-Analog-Board), then check it before the Heltec goes in. Keep the [assembly drawing](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/docs/opengong-analog-assembly.pdf) and [schematic](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/docs/opengong-analog-schematic.pdf) open.

## 5.1 What the board does

Each of the five channels is the same circuit: a clamp to protect the inputs from the 100 V spikes a piezo can produce, a 48 kHz high-pass filter that removes plate bending and rattle, a ×10 amplifier biased at mid-rail (VMID, 1.65 V), and a comparator that fires when the amplified signal rises past the threshold VTH. The comparator output is the TRIG line that goes to one of the Heltec's hardware capture pins. One VMID and one VTH serve all five channels; VTH is set with the trimmer RV1.

![One sensor channel: clamp, high-pass, ×10 amplifier, threshold comparator](https://raw.githubusercontent.com/somekid6/OpenGong/main/docs/images/sensor-channel.svg)

The [wiring diagram](https://github.com/somekid6/OpenGong/blob/main/docs/Wiring-Diagram.md) has the full circuit description if you want it.

## 5.2 Reference designators

The board carries five copies of each channel part, numbered by channel. For channel *n*:

| Designator | Value | Role |
| --- | --- | --- |
| J*n* | Screw terminal | Sensor input. **Left screw = signal, right screw = GND** |
| D*n* | BAV99 | Input clamp |
| R*n*1 | 10 kΩ | Series current limit |
| R*n*2 | 1 MΩ | Piezo bleed/bias |
| R*n*3 | 3.3 kΩ | High-pass to VMID |
| R*n*4 | 100 Ω | Comparator output series resistor to TRIG*n* |
| R*n*5 | 9.1 kΩ | Feedback (Rf) |
| R*n*6 | 1 kΩ | Gain-set (Rg); gain = 1 + Rf/Rg = 10 |
| C*n*1 | 1 nF C0G | High-pass capacitor |

For example, R35 is channel 3's feedback resistor. Shared parts:

| Designator | Value | Role |
| --- | --- | --- |
| R1, R2, C1 | 10 kΩ, 10 kΩ, 1 µF | VMID divider and filter |
| RV1, R3, C2 | 10 kΩ trimmer, 10 kΩ, 1 µF | Threshold VTH and its filter |
| FB1, C3, C4 | Ferrite, 10 µF, 100 nF | Analog supply from the Heltec's 3V3 |
| C101–C106 | 100 nF | One decoupling capacitor per IC |
| U1–U3 | OPA2350 | Op-amps, lower row. U3B buffers VMID. |
| U4–U6 | TLV3502 | Comparators, upper row. U6B is unused and tied off on the board. |
| J7, J8 | 1×18 sockets | Heltec. J8 carries TRIG1–5 and 3V3; J7 only GND. |
| TP1–TP9 | Bare pads | Test points: AMP1–AMP5, VMID, VTH, +3V3A, GND |

## 5.3 Soldering order

Use a fine-tip iron, flux and 0.5 mm solder. New to surface mount? Read [Soldering Surface Mount Parts](Soldering-Surface-Mount-Parts) and watch its video first. Fit the low parts first so the board sits flat:

1. **ICs (U1–U6).** Check that each chip's pin-1 dot matches the silkscreen mark. Tack one corner pin, check alignment, then solder the rest. U1–U3 are OPA2350 (lower row) and U4–U6 are TLV3502 (upper row). Don't mix them up: they are the same package.
2. **BAV99 diodes (D1–D5).** The single pad (pin 3) faces right.
3. **0805 resistors and capacitors.** Work channel by channel against the table above and the assembly drawing. The 1 nF C0G capacitors go in C11, C21, C31, C41 and C51 only.
4. **Through-hole parts:** RV1, then the five screw terminals with their wire openings toward the board edge, then the two 18-pin sockets.
5. **Keep the sockets straight.** Plug both sockets onto the Heltec's pins, set the module in place on the board, and solder the sockets with the Heltec fitted. If your Heltec came without pin headers, solder them first, **pointing down, away from the OLED**.
6. **Test points.** TP1–TP9 are bare pads. Solder a short loop of resistor-lead offcut into each so you can clip a meter or scope probe on.

Inspect every SOIC pin under magnification for bridges, and reflow any dull joints.

## 5.4 Check before fitting the Heltec

Do this with the Heltec **out** of its sockets:

1. With a meter on continuity, check that +3V3A (TP8) to GND (TP9) is not a short.
2. Check that each screw terminal's signal pin is not shorted to GND.
3. Check that VMID (TP6) and VTH (TP7) are not shorted to either rail.

## 5.5 First power-up

1. **Attach the LoRa antenna before powering.** Transmitting into an open U.FL connector can damage the radio.
2. Plug in the Heltec, OLED up, USB-C toward the board edge.
3. Power the Heltec over USB. Its OLED should light, even without firmware.
4. Measure, against TP9 (GND):

| Test point | Expect |
| --- | --- |
| TP8 (+3V3A) | about 3.3 V |
| TP6 (VMID) | about 1.65 V |
| TP7 (VTH) | adjustable with RV1 across roughly 0–3.3 V |

5. Turn RV1 until VTH sits **a little above VMID**, for example 1.8–1.9 V. The amplifiers rest at VMID, and the comparators fire when an amplifier output rises past VTH. Setting VTH below VMID would leave every comparator firing all the time. You will fine-tune this with the firmware's noise counter in [Step 8](Step-8-Bench-Bring-Up).

If anything measures wrong, unplug and recheck the ICs' orientation and the parts around the VMID divider and the supply filter.

## 5.6 Notes

- **The Heltec's 3V3 pin feeds the analog rail** through FB1. The board does not use the switched `Ve` pin.
- **GPIO48 is left unconnected** on purpose. The firmware uses it internally to synchronise the two capture timers.
- **Polarity.** The comparators detect a rising edge, which assumes the first wave arrival from a piezo wired brass-to-GND, ceramic-to-signal goes positive. If a scope later shows it goes negative on every channel, the fix is in firmware and threshold, not on the board. See [Troubleshooting](Troubleshooting#the-first-arrival-goes-negative).

## Next

[Step 6: Flash the Firmware](Step-6-Flash-the-Firmware).
