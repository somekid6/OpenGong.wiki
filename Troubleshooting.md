# Troubleshooting

Symptoms grouped by build stage. Each entry says what to check first. Where a fix involves a firmware change, both boards may need reflashing; the entry says so.

## Analog board

### A rail or test point measures wrong at first power-up

- +3V3A (TP8) not about 3.3 V: check FB1 and that the Heltec is seated with its USB-C at the board edge. The rail comes from the Heltec's 3V3 pin through FB1, not from `Ve`.
- VMID (TP6) not about 1.65 V: check R1, R2, C1 and U3's orientation. U3B is the VMID buffer.
- VTH (TP7) doesn't move with RV1: check RV1's solder joints and R3.
- A whole channel dead: check the pin-1 orientation of its op-amp and comparator, then its 100 nF decoupling capacitor.

### All comparators fire continuously

VTH is below VMID. Turn RV1 until TP7 reads above TP6, then set it properly in [Step 7](Step-7-Bench-Bring-Up#73-set-the-threshold).

### The first arrival goes negative

On the scope, the first wave arrival on every channel dips below VMID instead of rising. The comparator inputs can't be swapped on the PCB without cutting tracks, and the wires must not be swapped at the terminals (that would put the shield on the signal input). Instead:

1. Set VTH a little **below** VMID with RV1. The comparator outputs then sit high and fall when the signal dips past VTH.
2. In [capture.cpp](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/capture.cpp), set `pos_edge = false` and `neg_edge = true`, so the capture catches that falling edge. Reflash the target.

If only one channel is inverted, that disc is wired the other way round from the others. Rewire it.

### Near sensors saturate while far ones barely trigger

Lower the gain and the threshold together. Replacing Rf (R*n*5) with 4.7 kΩ gives a gain of 5.7. Do it on all five channels.

## Firmware and radio

### Upload fails or no port is found

Hold the Heltec's PRG button while plugging in USB, then upload. Check the USB cable carries data. On Windows, check the driver for the USB-serial device installed.

### Receiver hears nothing

- Antennas attached on both boards and screwed down.
- Both boards flashed with the same `kLoraFreqMHz` and `OG_NET_ID`. A change to either needs both boards reflashed.
- The receiver's OLED should show it booted; if its serial monitor is open, it prints a `status` line when it hears the target's 30-second heartbeat.
- Try `sim P0` from the target's serial monitor with the boards a few metres apart. If nothing arrives, swap the boards' roles by reflashing to rule out a dead radio.

### Weak link at the range

Run the [signal range test](Step-10-Range-Setup-and-First-Shots#104-signal-range-test). In order: raise the antennas, get steel out of the path between the target antenna and the firing line, stand both dipoles vertical, then move to SF9 or more power (reflash both boards). Keep 10 dB of SNR margin for fading.

### Commands typed at the receiver get no reply

Commands over LoRa are not acknowledged. Wait a few seconds and resend only commands that are safe to repeat. `cal undo` is not safe to repeat; check `cal list` first. `rx` commands are serial-only at the receiver and are never relayed.

### Battery reads nonsense

`batt_mv` reads the Heltec's battery divider and only means something with a LiPo on the board's battery connector. On a USB power bank, ignore it. On a V3.2 board, set `kVbatCtrlOn` to `HIGH` in [board.h](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/board.h).

### Power bank switches off

Many banks cut power when the load drops below 50–100 mA. The target idles well under that. Use a bank with an always-on or low-current mode, or one rated for IoT use.

## Bring-up

### Channels 4 and 5 are offset from 1–3 by a constant amount

The two capture timer groups are not synchronised. Check nothing is connected to the Heltec's GPIO48, which the firmware toggles internally to zero both timers.

### Edge counts climb with the plate quiet

Noise or a contact is crossing the threshold. Raise VTH a little with RV1. If one channel is far noisier than the rest, check that its cable shield is tied to GND at the board end and nowhere else, and that nothing is touching the plate.

### A channel never fires

Check in order: the screw terminal (left is signal, right is GND and shield), the solder joints at the disc, the amplifier output on TP1–TP5 with a scope while tapping, and the comparator's orientation.

### Taps are rejected (`"type":"reject"`)

Fewer than `minch` channels (default 4) fired within the 200 µs window. Tap harder and squarely, raise the gain or lower VTH, or find the dead channel.

### Repeated taps at one spot scatter by more than a few mm

Timing jitter. Lower VTH toward the noise floor, confirm the disc bonds are thin and rigid, and check that nothing (a cable, the jig, a pod) is touching the plate near a sensor.

### Hits appear mirrored

`set flip 1 0` mirrors x (or `set flip 0 1` for y), then `save`. The default coordinate frame is the front view with x as the shooter sees it; a mirror usually means the sensor coordinates were entered in the model's back-view frame instead of the front-view values the OpenSCAD console prints.

## Calibration

### Fitted wave speed is far outside 2500–7000 m/s

The sensor coordinates or the tap positions are wrong. Check `show` against the jig's console `SENSOR` lines, that S1 is on channel 1 and so on, and that you tapped the guide the firmware was told (`cal at P2` while tapping P2).

### Held-out error is over 2 mm on one side of the plate

One sensor is off. Compare the fitted delays with the previous calibration; a delay that jumped points at a debonding disc or a moved pod tugging the cable. Re-glue if the disc is loose. On a round plate, also check the rim alignment mark; a rotation error grows with distance from centre.

### Calibration from the phone stalls

The LoRa reply was lost. Resend. If it keeps happening, run the signal range test; the calibration relay needs a healthy link.

## Shooting

### Shots near the ring edge are flagged `high_resid`

The far sensors are catching the strong slow wave instead of the weak fast one, which puts the hit off by centimetres. Lower VTH, and if needed raise the gain, so every channel triggers on the fast first arrival. Check on the scope with a light round.

### One hit reports twice

The plate is still ringing when the capture re-arms. Raise the hold-off: `set hold 400` or `500`, then `save`.

### Phantom shots with nobody shooting

Something is touching the plate: a cable slapping it, the box knocking it, a pod rim rattling, fragments on the stand. Find the contact. Fit cable clips on loose runs, check the box clearance, and check that no pod has foam or tape under it.

### Shots during fast strings are missing

Hits inside the hold-off are not recorded: 4 per second at 250 ms, 2 at 500 ms. At SF9 the radio also falls behind fast strings; the queue absorbs about 15 shots and then drains at about 3 per second.

### Accuracy drifts over a session

Watch each channel's residuals. A rising residual on one channel usually means its disc is working loose under repeated shock. Re-glue and recalibrate. Also inspect the plate for cratering near that sensor.

### The web app shows old shots or is missing some

Shots live in each browser's local storage, not on the receiver. The receiver keeps only the last 64 in RAM for catching up, so a phone that was off the network for more than 64 shots misses the earlier ones. Clearing the browser's site data clears the shots.
