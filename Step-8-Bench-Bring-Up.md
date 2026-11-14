With the sensors wired to the board and the Heltec flashed, bring the target up on the bench and prove that each part works before you calibrate. Work through the checks in order; each one depends on the one before.

## 8.1 Connect to the target

All of the checks below are typed into the target's serial monitor, so start by connecting the computer to it.

1. Lay the plate on something soft so it can't rattle against the bench, and attach the antenna to the target's Heltec (pigtail into the U.FL socket, dipole onto the pigtail). Don't power a Heltec without its antenna; transmitting into nothing can damage the radio.
2. Plug the target's Heltec into the computer with a USB-C cable that carries data. This also powers the analog board. The Heltec's OLED should light.
3. Power the receiver too, from a USB power bank or a second USB port, so you can check the radio link in 8.6. Keep it a few metres away.
4. [Open a terminal](Open-a-Terminal) in the `firmware` folder, type `pio device monitor --echo` and press Enter. It picks up 115200 baud from `platformio.ini`. The window shows `Terminal on COM5` or similar.
5. Type `show` and press Enter. If the target replies with its configuration, you're connected.

If both boards are plugged into the same computer, the monitor may open the receiver instead. Run `pio device list` to find the target's port (unplug the receiver and see which entry disappears), then open it with `pio device monitor --echo -p COM5`, replacing `COM5` with that port. If you see nothing at all, or only garbled characters, see **Step by step: use the serial monitor** in [Step 6.4](Step-6-Flash-the-Firmware#64-check-the-boards-talk-to-each-other).

Leave the monitor open for the rest of this step.

## 8.2 Set the plate thickness and sensor positions

Look at the `show` output. The defaults are the 120 mm jig ring (S1–S5 on channels 1–5, S4 straight down), a wave speed of 5900 m/s and a thickness of 9.5 mm (3/8 in).

The default wave speed suits AR400, AR500 and AR550 alike. The grades differ in hardness, not stiffness, so sound travels through them at nearly the same speed. Leave it as is; calibration in [Step 9](Step-9-Calibrate) measures the exact value for your plate.

- If your plate is not 3/8 in, set its thickness in mm: `set h 12.7` for 1/2 in, `set h 6.35` for 1/4 in, and so on. Use the plate's actual thickness; check it is rated for the rounds you will shoot in the table in [Step 11.1](Step-11-Range-Setup-and-First-Shots#111-ammunition-and-plate-rating). If you change plates later, set the new thickness and recalibrate.
- If you changed the jig's ring size, enter the `SENSOR` lines from the OpenSCAD console, one per channel: `set s 1 -70.53 97.08` and so on.
- Then `save`.

Settings are stored on the target board in flash, so each target keeps its own.

## 8.3 Check timer sync

The target times each sensor by latching a hardware counter the instant that channel's comparator output (TRIG1–TRIG5) goes high. The counter runs at 80 MHz, so one tick is 12.5 ns. The ESP32-S3 has two capture timer groups with three inputs each, so the five channels are split: channels 1–3 (GPIO2, 4, 5) count on group 0 and channels 4–5 (GPIO6, 7) on group 1. The two groups have separate counters. Before every arm, the firmware pulses GPIO48 to zero both counters at the same instant, so their readings can be compared.

If that sync fails, channels 4 and 5 read early or late compared with 1–3 by an amount that can change every time the board boots. Calibration can't remove an offset that changes, and at 5900 m/s every 100 ns of error moves a channel's distance by about 0.6 mm, so check the sync now, while the timing is the only thing under test.

The test gives all five inputs the same rising edge at the same moment. If the sync works, all five channels report the same time.

### What you need

- Five female-to-female jumper wires, or a small breadboard and male-to-female wires.
- A 1 kΩ resistor (any value from 470 Ω to 4.7 kΩ will do).
- Optional: a function generator with a 0–3.3 V output.

### Set up

1. Unplug the USB cable and lift the target's Heltec off the analog board. The comparator outputs drive the TRIG lines hard, so don't drive them with anything else while the Heltec is plugged in. The firmware pulls the capture pins low, so without the board they sit quietly at 0 V.
2. On the Heltec's **J3** header (the one with `3V3` at pins 2–3), join these five pins together:

   | J3 pin | GPIO | Channel |
   | --- | --- | --- |
   | 13 | GPIO2 | 1 |
   | 15 | GPIO4 | 2 |
   | 16 | GPIO5 | 3 |
   | 17 | GPIO6 | 4 |
   | 18 | GPIO7 | 5 |

   Leave **pin 14 (GPIO3) unconnected**. It is a strapping pin and sits between them. The easiest way is to plug one wire onto each pin and push the other ends into the same row of a breadboard.
3. Fit the 1 kΩ resistor to that row and leave its other leg free. This is your trigger lead. The resistor protects the pins if you touch the wrong thing.
4. Don't connect anything to GPIO48 (pin 14 of the **other** header, J2). The firmware drives this pin itself.
5. Plug the USB cable back in and reopen the serial monitor as in 8.1. The OLED should show `ARMED`.

### Run the test

1. Touch the free leg of the resistor to J3 pin 2 or 3 (3V3), then take it away. Contact bounce doesn't matter: each channel keeps only its first edge, and all five see the same edge.
2. The target prints a `shot` line. Ignore `x`, `y` and `flags`; the solver gets nonsense with five identical times. Look at `fired` and `t_ns`, for example:

   `"fired":"12345", ... "t_ns":[0.0,0.0,12.5,0.0,0.0]`

   `t_ns` is each channel's arrival time in ns after the earliest one, so the earliest channel always reads 0.0.
3. Wait at least a quarter of a second between touches (the default hold-off is 250 ms) and repeat ten or more times.

With a function generator instead, set it to a 0–3.3 V square wave at 1 Hz (anything slower than 4 Hz works, so every pulse lands after the hold-off) and connect it in place of the 3V3 touch, with its ground on J3 pin 1. **Check the amplitude with a meter first: 5 V will damage the ESP32.**

### Read the result

- **Pass:** `fired` is `"12345"` and every `t_ns` value is 0.0, 12.5 or 25.0, which is within two counter ticks, on every shot. Which channel reads 12.5 can vary from shot to shot; that is normal counter rounding.
- **Channels 4 and 5 always differ from 1–3 by the same amount** (for example `[0.0,0.0,0.0,837.5,837.5]`, or 1–3 non-zero and 4–5 at zero): the group sync isn't reaching one of the timers. Check that GPIO48 isn't touching anything: no wire on J2 pin 14, no solder bridge to pins 13 or 15 beside it, and nothing on the matching pin of the analog board's J7 socket. Then reflash the firmware as in [Step 6.3](Step-6-Flash-the-Firmware#63-build-and-flash).
- **The group offset changes from shot to shot:** something is driving or picking up noise on GPIO48. Check it the same way.
- **One channel is late or `null`:** that jumper isn't connecting. Reseat it.
- **A `reject` line instead of a `shot`:** fewer than four channels fired. Check that the jumpers are on the right pins.

When it passes, unplug the USB, remove the jumpers and plug the Heltec back onto the analog board the same way round as before, with every pin in its socket ([Step 5.3](Step-5-Assemble-the-Analog-Board#53-soldering-order)).

### Without jumpers: centre tap

If you would rather not lift the Heltec, a firm tap with the centre punch at the ring centre (P0) is a rough check. All five sensors are the same distance from P0, so their times should be close. Differences between the sensors, the glue and the trigger thresholds spread them over tens of ns, so this can't prove ±25 ns. It does catch a broken sync, which usually shows as channels 4 and 5 sitting together a few hundred ns or more away from 1–3 on every tap.

## 8.4 Set the threshold

`stats` prints per-channel edge counts while the target is armed. With the plate quiet:

1. Run `stats`, wait ten seconds, run it again. The counts should not move.
2. If a channel's count climbs, raise VTH with RV1 (clockwise on most trimmers raises the wiper toward 3V3; check with the meter on TP7) until all counts hold still, then add a little margin.
3. Don't go higher than needed. A low threshold keeps the trigger close to the true wave arrival, which is what the accuracy depends on. A high threshold makes far sensors trigger late or miss the weak fast wave.

Typical starting point: VTH about 0.1–0.3 V above VMID. Yours depends on the sensors, the glue and the environment.

## 8.5 Tap test

Fire the automatic centre punch on the back face near the ring centre:

- The target prints a `shot` line and shows it on the OLED. `"fired":"12345"` means all five channels triggered.
- The receiver, if powered, acknowledges it and the web app plots it.
- Repeat at the same spot several times. The `t_ns` values for each channel should repeat within about 200 ns, and the solved x, y should cluster within a couple of mm. Don't expect the absolute position to be right yet; that comes from calibration.

If a channel never fires, check that sensor's wiring at the terminal, the solder joints at the disc, and the amplifier output on its test point (TP1–TP5) with a scope. If a shot is rejected (`"type":"reject"`), fewer than `minch` channels (default 4) fired within the 200 µs window.

## 8.6 Check the receiver side

With both boards powered:

- Each tap should appear at the receiver with `rssi` and `snr`. Indoors at a few metres, SNR well above 0 dB is normal.
- `stats` on the target shows sent, acked and failed counts. Taps should all be acked.
- The web app should list every tap. Open **Target setup** once and enter your plate shape, size and bullet diameter so the plate draws to scale.

## 8.7 Mark the frame on the plate

Before the jig comes off for good, paint-mark the plate's top (the direction S1's arrow points) and, on a round plate, the rim alignment mark from [Step 7](Step-7-Glue-and-Wire-the-Sensors#74-seat-the-jig-and-prepare-the-plate). You will need both every time you calibrate.

## Next

[Step 9: Calibrate](Step-9-Calibrate).
