Everything to order before you start. The lists below merge the bills of materials from the [system design](https://github.com/somekid6/OpenGong/blob/main/docs/System-Design.md#12-bill-of-materials-approximate), the [analog board](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/fab/opengong-analog-bom.csv) and the [sensor covers](https://github.com/somekid6/OpenGong/blob/main/Sensor%20Cover/README.md#what-to-buy). Prices are rough US figures as of Nov 2026.

Order the long-lead items first: the Heltec boards, the pot magnets and the PCB ([Step 3](Step-3-Order-the-Analog-Board)).

## 2.1 Electronics modules and radio

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| Heltec WiFi LoRa 32 **V3** | 2 | ESP32-S3 + SX1262 + OLED. One is the target, one the receiver. **Pick the band option for your region:** 902–928 MHz in the US (and anywhere else that uses 915 MHz), 863–870 MHz in the EU. Don't buy the 433 MHz or 470–510 MHz versions: their radio front end and antenna are tuned for the wrong frequency, and the firmware can't fix that. Both boards must be the same band. V3.0, V3.1 and V3.2 all work; a V3.2 needs a one-line firmware change for the battery reading ([Step 6](Step-6-Flash-the-Firmware)). | $40 |
| 915 MHz half-wave (sleeve) dipole antenna, **SMA male** (868 MHz in the EU) | 2 | One per board, replacing the stock spring antenna. The spring is on a short U.FL lead that snaps into the Heltec's antenna socket; just unplug it, nothing is soldered. The dipole connects through a U.FL-to-SMA pigtail (next row). Not a spring, helical or short quarter-wave whip. Check that it is rated for your band: cheap "LoRa" listings often ship 433 or 868 MHz parts. | $10 |
| U.FL to **SMA female** pigtail | 2 | One per board; the Heltec has only a U.FL socket, so the SMA dipole can't attach without one. The **target's must be the bulkhead type** (threaded body with nut and O-ring) so it can pass through the enclosure wall. Get the bulkhead type for the receiver too if it goes in a printed case or a range-mounted box ([Step 10](Step-10-Enclosure-and-Mounting#108-receiver-end)); for bench use any U.FL to SMA female pigtail works. | $3 each |
| Flexible coax, RG316 or similar, **SMA male to SMA female** | 1 run (2 with a range-mounted receiver) | From the box to the antenna mast, long enough for a slack loop. The male end screws onto the box's bulkhead; the antenna screws onto the female end. A female end of the bulkhead type can be bolted to a bracket on the mast. | $5–10 |
| USB power bank | 1 | Must supply at least 600 mA and **must not auto-shutoff** at low current. Many banks switch off when the load drops below 50–100 mA; check yours before you rely on it. | $0–20 |
| USB-C cable | 2 | One to power the target, one for the receiver and for flashing. | |

**Check the SMA genders before you order.** Every joint in the antenna chain needs one male and one female connector, and sellers mix them freely. The chain for the target is: Heltec U.FL → pigtail → **female** bulkhead on the box → **male** end of the coax … **female** end of the coax → **male** antenna. The receiver's is shorter: Heltec U.FL → pigtail → **female** end → **male** antenna.

- **SMA male** (plug): a centre **pin**, inside a nut that is threaded on the **inside**.
- **SMA female** (jack): a centre **socket** (hole), with the thread on the **outside** of the body.

Avoid **RP-SMA** (reverse-polarity SMA) parts, common on Wi-Fi antennas and cables. They swap the pin and the socket but keep the same threads, so an RP-SMA part screws onto an SMA part and looks right, but the centre conductor never connects and you get almost no range. Listings often just say "SMA"; look at the photo for the pin, or check the title for "RP".

If a part arrives with the wrong gender, an SMA male-to-female or female-to-female adapter fixes it. Each adapter costs a little signal, so use at most one or two.

## 2.2 Analog board parts

The analog board is the only custom PCB. These are the parts that go on it; the bare board itself is ordered in [Step 3](Step-3-Order-the-Analog-Board).

| Item | Qty | Reference designators | Suggested part |
| --- | --- | --- | --- |
| OPA2350 dual op-amp, SOIC-8 | 3 | U1–U3 | TI OPA2350UA |
| TLV3502 dual comparator, SOIC-8 | 3 | U4–U6 | TI TLV3502AID. **Must be push-pull.** An LMV393 is open-drain and needs pull-ups the board does not have. |
| BAV99 dual diode, SOT-23 | 5 | D1–D5 | Nexperia BAV99,215 |
| 2-way 3.5 mm screw terminal | 5 | J1–J5 | Phoenix Contact 1984617 (PT 1,5/2-3,5-H) |
| 1×18 female header, 2.54 mm, 8.5 mm tall | 2 | J7, J8 | Sullins PPTC181LFBN-RC |
| 10 kΩ multi-turn trimmer | 1 | RV1 | Bourns 3296W-1-103LF |
| 0805 ferrite bead, about 220 Ω at 100 MHz | 1 | FB1 | Murata BLM21PG221SN1D |
| 10 kΩ 0805 resistor, 1 % | 8 | R1–R3, R11, R21, R31, R41, R51 | |
| 1 MΩ 0805 resistor, 1 % | 5 | R12, R22, R32, R42, R52 | |
| 3.3 kΩ 0805 resistor, 1 % | 5 | R13, R23, R33, R43, R53 | |
| 100 Ω 0805 resistor, 1 % | 5 | R14, R24, R34, R44, R54 | |
| 9.1 kΩ 0805 resistor, 1 % | 5 | R15, R25, R35, R45, R55 | |
| 1 kΩ 0805 resistor, 1 % | 5 | R16, R26, R36, R46, R56 | |
| 1 nF 0805 capacitor, **C0G/NP0**, 50 V | 5 | C11, C21, C31, C41, C51 | Not X7R. These set the high-pass filter and need a stable dielectric. |
| 100 nF 0805 capacitor, X7R | 7 | C4, C101–C106 | |
| 1 µF 0805 capacitor, X7R | 2 | C1, C2 | |
| 10 µF 0805 capacitor, X5R/X7R | 1 | C3 | |

Buy a few spares of every passive; 0805 parts are cheap and easy to lose. Expect about $15–25 for the lot, with the op-amps and comparators making up most of it.

## 2.3 Sensors and cable

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| Bare brass piezo discs, 12–15 mm | 20 | You need 5. Buy 20 so you have spares for the bench test and for breakages. Smaller discs give a sharper arrival. Measure the diameter with calipers before setting up the jig model. | $5 |
| 2-core shielded cable, 24–28 AWG, 3–4.5 mm OD | about 2 m | Sold as 2-core shielded microphone or instrument cable, with a **braided or spiral** shield. Avoid foil-shielded industrial cable, which cracks under vibration, and plain coax, which has no separate return core. | $5 |
| Cyanoacrylate (CA) glue or hard-setting epoxy (e.g. JB Weld) | 1 | Thin, rigid bond between brass and steel. Epoxy gives more working time. | $5 |
| Neutral-cure silicone (RTV) | 1 | For potting the solder joints on each disc. | $5 |
| Isopropyl alcohol, 400–600 grit sandpaper | | Surface prep for plate and discs. | |

## 2.4 Printed parts and their hardware

You print these yourself in [Step 4](Step-4-Print-the-Jig-and-Covers).

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| PETG filament | about 500 g | Jig (ring, hub, adapters), 6 pods, 2–3 clips and a test bar. | $10 |
| Rubber-coated neodymium pot magnet, **Ø22 mm, M4 thread, rated 5 kg or more** | 13 needed, buy 15 | 2 per pod and 1 per clip. Internal-thread or threaded-stud type, sold as "rubber coated pot magnet". If yours differ in size, you will set `mag_d` and `mag_h` in the cover model. | $20–40 |
| M4 screws (for internal-thread magnets) or M4 nuts, ideally nyloc (for stud magnets) | 15 | M4 × 8 suits most internal-thread magnets; the model prints the exact length for your settings. | $3 |
| M4 washers | 15 | | $1 |
| Blue (medium) threadlocker | 1 | Not needed with nyloc nuts. | $5 |
| Cable ties, 2.5–3.6 mm wide, black UV-resistant | 20 | 1 per pod, 2 per clip, plus spares for after each calibration. | $3 |

## 2.5 Enclosure and mounting

The target and the receiver each need their own enclosure parts. Buy the target's lists (2.5.1 to 2.5.3) in full. The receiver lists (2.5.4 and 2.5.5) are optional extras; pick one or neither. They come **in addition to** the target's parts, so don't take any of them from the target's set.

### 2.5.1 Target box

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| IP65/IP67 polycarbonate or ABS junction box, about 120 × 90 × 60 mm | 1 | Mounting flanges outside the seal. A clear lid lets you see the OLED. | $10–15 |
| Cable glands for 3–6.5 mm cable | 5 (or 1 multi-hole) | M12 or PG7 size, one per sensor cable, or one M20 gland with a 5-hole insert. Plus one for the power cable. | $5 |
| ePTFE breather vent, M12 | 1 | Lets the box breathe without letting water in. | $3 |
| Silica gel desiccant pack | 1–2 | | $1 |
| M3 standoffs and screws for the analog board | 4 sets | The board has four M3 holes. | $2 |
| Conformal coating spray, hot glue or RTV, foam padding | | Shock-proofing the boards in the box. | $10 |
| Small weatherproof box for the power bank | 1 | | $5–10 |

### 2.5.2 Target box bracket

The bracket hangs the box from the plate's hanger bolts ([Step 10](Step-10-Enclosure-and-Mounting#103-hang-the-box)). It must be custom fit to your plate and box, so this guide doesn't give exact lengths or sizes. Measure your plate and cut the parts to suit. All of them are at a local hardware store.

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| Square tube, **aluminium**, about 25 mm (1 in), 1.6 mm (1/16 in) wall or thicker | 1 short length | Cut into one spacer per hanger bolt. The spacer length sets how far the box stands off the plate. | $5 |
| Flat bar, **aluminium**, about 25 mm (1 in) wide, 5–6 mm (3/16–1/4 in) thick, 6061 if the store has it | 1 length | The strap the box hangs from, plus a crossbar for a plate with two hanger holes. Aluminium won't rust, cuts with a hacksaw, drills easily, and its low weight keeps the plate hanging closer to vertical. Don't go thinner than 3/16 in: thin aluminium can crack at the holes after many hits. Steel works too (1/8 in is thick enough), but paint or galvanize it, including the cut ends and holes, or it rusts. | $5–10 |
| Hanger bolts with nyloc nuts and fender washers | 1 per hanger hole | Same diameter as the plate's own bolts but longer, since they now pass through the spacer and the bar. | $3 |
| Rubber pads, rubber washers and top-hat rubber bushings | 1 set per hanger hole | Isolate the bracket from the plate and the bolt. Cut pads from rubber sheet if you can't buy them. | $5 |
| Small bolts and nyloc nuts, M4–M5 (#8–#10), **zinc-plated or stainless** | 2–4 | Two to hang the box by its mounting lugs, plus two to join the drop strap to the crossbar on a two-hole plate. These are the only metal touching the aluminium; a nylon washer or a dab of grease under each head slows corrosion where the two metals meet. | $2 |

### 2.5.3 Target shield and antenna mast

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| Steel shield, such as 1/4 in steel angle | | Covers the box from bullet splash. | varies |
| Mast or pole for the target antenna, 1–2 m | 1 | Plus a 2–3 m pole at the firing line if you want more range. | varies |

### 2.5.4 Receiver, personal case (optional)

See [Step 10](Step-10-Enclosure-and-Mounting#1081-personal-case).

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| Printed Heltec V3 case | 1 | About 50 g of PETG. Pick a ready-made design with an SMA hole. | $0–2 |
| Protected Li-ion cell | 1 | Only if the case has a battery bay. Check the cell's plug polarity before connecting it. | $5–8 |

### 2.5.5 Receiver, range-mounted box (optional)

See [Step 10](Step-10-Enclosure-and-Mounting#1082-range-mounted-box). This box uses the receiver's bulkhead pigtail and the second coax run from [2.1](#21-electronics-modules-and-radio).

| Item | Qty | Notes | ~Cost |
| --- | --- | --- | --- |
| IP65/IP67 polycarbonate or ABS box, about 100 × 70 × 50 mm | 1 | Plastic, not metal, or the Wi-Fi can't get out. | $8–12 |
| IP67 panel-mount USB-C socket with tethered cap | 1 | | $5–10 |
| ePTFE breather vent, M12 | 1 | | $3 |
| Silica gel desiccant pack | 1 | | $1 |

## 2.6 The plate

A plate rated by its maker for the rounds you shoot. The default jig fits a **12 × 12 in rectangular** plate or a **12 in round** plate. Other rectangles need only a small change in the jig model. The 12 in round plate is the smallest round plate the default sensor ring fits.

Plate thickness matters to the solver and to safety. 3/8 in (9.5 mm) AR500 is the reference case for handgun and 5.56; full-power rifle needs 1/2 in. [Step 11](Step-11-Range-Setup-and-First-Shots) has the table. You enter the thickness in firmware in [Step 8](Step-8-Bench-Bring-Up).

The plate must be solid apart from its mounting holes. Some plates sold online have target shapes (rings, silhouettes, hit zones) cut through them. Don't use these: the cutouts block and reflect the waves the sensors listen for, and the solver can't locate hits accurately.

Also useful: a scrap AR500 offcut for the optional bench test in [Step 7](Step-7-Glue-and-Wire-the-Sensors).

## 2.7 Tools

| Tool | Needed for |
| --- | --- |
| Fine-tip soldering iron, flux, 0.5 mm solder, tweezers | Analog board, sensor leads |
| Multimeter | Short checks, threshold voltage |
| Calipers | Measuring discs, punch nose, cable, test bar, Heltec row spacing |
| Automatic (spring-loaded) centre punch | Calibration taps. Measure its nose diameter for the jig's `guide_d`. |
| 3D printer (220 mm bed for the rectangular bar) or a print service | Jig and covers |
| Computer with OpenSCAD, PlatformIO and a serial terminal | Models and firmware |
| Plastic pry tool | Lifting pods off the plate |
| Paint pen | Marking pod positions |
| USB oscilloscope, about $60–80 | Optional. Seeing the sensor waveforms during bring-up, and confirming the trigger polarity. |

## Next

While you wait for parts: [Step 3: Order the Analog Board](Step-3-Order-the-Analog-Board) and [Step 4: Print the Jig and Covers](Step-4-Print-the-Jig-and-Covers).
