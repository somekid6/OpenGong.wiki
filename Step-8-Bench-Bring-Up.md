# Step 8: Bench Bring-Up

With the sensors wired to the board and the Heltec flashed, bring the target up on the bench and prove that each part works before you calibrate. Work through the checks in order; each one depends on the one before.

For all of this, the target's serial monitor is open at 115200 baud (`pio device monitor`), the antenna is attached, and the plate is lying on something soft so it can't rattle against the bench.

## 8.1 Set the plate thickness and sensor positions

Run `show`. The defaults are the 120 mm jig ring (S1–S5 on channels 1–5, S4 straight down), a wave speed of 5900 m/s and a thickness of 9.5 mm (3/8 in).

- If your plate is not 3/8 in, set its thickness in mm: `set h 12.7` for 1/2 in, `set h 6.35` for 1/4 in., ect.
- If you changed the jig's ring size, enter the `SENSOR` lines from the OpenSCAD console, one per channel: `set s 1 -70.53 97.08` and so on.
- Then `save`.

Settings are stored on the target board in flash, so each target keeps its own.

## 8.2 Check timer sync

The five capture inputs are spread over two hardware timer groups (channels 1–3 on one, 4–5 on the other), and the firmware synchronises them through GPIO48 before every arm. Check that it works:

1. Drive all five TRIG inputs from one signal. Either feed a 3.3 V function generator to all five, or temporarily jumper one comparator's output to the other four TRIG pads, and pulse it.
2. Every resulting shot should show `t_ns` within about ±25 ns across all five channels.
3. If channels 4 and 5 are offset from 1–3 by a constant amount, the group sync isn't working. Check that nothing is connected to GPIO48.

If you have no generator, a single firm tap at the ring centre (P0) is a rough stand-in, since all five sensors are the same distance away. Expect the spread to be tens of ns rather than ±25.

## 8.3 Set the threshold

`stats` prints per-channel edge counts while the target is armed. With the plate quiet:

1. Run `stats`, wait ten seconds, run it again. The counts should not move.
2. If a channel's count climbs, raise VTH with RV1 (clockwise on most trimmers raises the wiper toward 3V3; check with the meter on TP7) until all counts hold still, then add a little margin.
3. Don't go higher than needed. A low threshold keeps the trigger close to the true wave arrival, which is what the accuracy depends on. A high threshold makes far sensors trigger late or miss the weak fast wave.

Typical starting point: VTH about 0.1–0.3 V above VMID. Yours depends on the sensors, the glue and the environment.

## 8.4 Tap test

Fire the automatic centre punch on the back face near the ring centre:

- The target prints a `shot` line and shows it on the OLED. `"fired":"12345"` means all five channels triggered.
- The receiver, if powered, acknowledges it and the web app plots it.
- Repeat at the same spot several times. The `t_ns` values for each channel should repeat within about 200 ns, and the solved x, y should cluster within a couple of mm. Don't expect the absolute position to be right yet; that comes from calibration.

If a channel never fires, check that sensor's wiring at the terminal, the solder joints at the disc, and the amplifier output on its test point (TP1–TP5) with a scope. If a shot is rejected (`"type":"reject"`), fewer than `minch` channels (default 4) fired within the 200 µs window.

## 8.5 Check the receiver side

With both boards powered:

- Each tap should appear at the receiver with `rssi` and `snr`. Indoors at a few metres, SNR well above 0 dB is normal.
- `stats` on the target shows sent, acked and failed counts. Taps should all be acked.
- The web app should list every tap. Open **Target setup** once and enter your plate shape, size and bullet diameter so the plate draws to scale.

## 8.6 Mark the frame on the plate

Before the jig comes off for good, paint-mark the plate's top (the direction S1's arrow points) and, on a round plate, the rim alignment mark from [Step 7](Step-7-Glue-and-Wire-the-Sensors#74-seat-the-jig-and-prepare-the-plate). You will need both every time you calibrate.

## Next

[Step 9: Calibrate](Step-9-Calibrate).
