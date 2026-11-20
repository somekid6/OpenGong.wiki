Symptoms grouped by build stage. Each entry says what to check first. Where a fix involves a firmware change, both boards may need reflashing; the entry says so. Click an entry to expand it.

## Analog board

<a name="a-rail-or-test-point-measures-wrong-at-first-power-up"></a>
<details>
<summary><b>A rail or test point measures wrong at first power-up</b></summary>

- +3V3A (TP8) not about 3.3 V: check FB1 and that the Heltec is seated with its USB-C at the board edge. The rail comes from the Heltec's 3V3 pin through FB1, not from `Ve`.
- VMID (TP6) not about 1.65 V: check R1, R2, C1 and U3's orientation. U3B is the VMID buffer.
- VTH (TP7) doesn't move with RV1: check RV1's solder joints and R3.
- A whole channel dead: check the pin-1 orientation of its op-amp and comparator, then its 100 nF decoupling capacitor.

</details>

<a name="all-comparators-fire-continuously"></a>
<details>
<summary><b>All comparators fire continuously</b></summary>

VTH is below VMID. Turn RV1 until TP7 reads above TP6, then set it properly in [Step 8](Step-8-Bench-Bring-Up#84-set-the-threshold).

</details>

<a name="the-first-arrival-goes-negative"></a>
<details>
<summary><b>The first arrival goes negative</b></summary>

On the scope, the first wave arrival on every channel dips below VMID instead of rising. The comparator inputs can't be swapped on the PCB without cutting tracks, and the wires must not be swapped at the terminals (that would put the shield on the signal input). Instead:

1. Set VTH a little **below** VMID with RV1. The comparator outputs then sit high and fall when the signal dips past VTH.
2. In [capture.cpp](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/capture.cpp), set `pos_edge = false` and `neg_edge = true`, so the capture catches that falling edge. Reflash the target.

If only one channel is inverted, that disc is wired the other way round from the others. Rewire it.

</details>

<a name="near-sensors-saturate-while-far-ones-barely-trigger"></a>
<details>
<summary><b>Near sensors saturate while far ones barely trigger</b></summary>

Lower the gain and the threshold together. Replacing Rf (R*n*5) with 4.7 kΩ gives a gain of 5.7. Do it on all five channels.

</details>

## Firmware and radio

<a name="upload-fails-or-no-port-is-found"></a>
<details>
<summary><b>Upload fails or no port is found</b></summary>

Hold the Heltec's PRG button while plugging in USB, then upload. Check the USB cable carries data. On Windows, check the driver for the USB-serial device installed.

</details>

<a name="receiver-hears-nothing"></a>
<details>
<summary><b>Receiver hears nothing</b></summary>

- Antennas attached on both boards and screwed down.
- Both boards flashed with the same `OG_BAND` and `OG_NET_ID`. Each board prints `freq_mhz` and `net` in its boot line on USB. A change to either needs both boards reflashed.
- The receiver's OLED should show it booted; if its serial monitor is open, it prints a `status` line when it hears the target's 30-second heartbeat.
- Try `sim P0` from the target's serial monitor with the boards a few metres apart. If nothing arrives, swap the boards' roles by reflashing to rule out a dead radio.

</details>

<a name="weak-link-at-the-range"></a>
<details>
<summary><b>Weak link at the range</b></summary>

Run the [signal range test](Step-11-Range-Setup-and-First-Shots#113-signal-range-test). In order: raise the antennas, get steel out of the path between the target antenna and the firing line, stand both dipoles vertical, then move to SF9 or more power (reflash both boards). Keep 10 dB of SNR margin for fading.

</details>

<a name="commands-typed-at-the-receiver-get-no-reply"></a>
<details>
<summary><b>Commands typed at the receiver get no reply</b></summary>

Commands over LoRa are not acknowledged. Wait a few seconds and resend only commands that are safe to repeat. `cal undo` is not safe to repeat; check `cal list` first. `rx` commands are serial-only at the receiver and are never relayed.

</details>

<a name="battery-reads-nonsense"></a>
<details>
<summary><b>Battery reads nonsense</b></summary>

`batt_mv` reads the Heltec's battery divider and only means something with a LiPo on the board's battery connector. On a USB power bank, ignore it. On a V3.2 board, set `kVbatCtrlOn` to `HIGH` in [board.h](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/board.h).

</details>

<a name="power-bank-switches-off"></a>
<details>
<summary><b>Power bank switches off</b></summary>

Many banks cut power when the load drops below 50–100 mA. The target idles well under that. Use a bank with an always-on or low-current mode, or one rated for IoT use.

</details>

## Bring-up

<a name="channels-4-and-5-are-offset-from-13-by-a-constant-amount"></a>
<details>
<summary><b>Channels 4 and 5 are offset from 1–3 by a constant amount</b></summary>

The two capture timer groups are not synchronised. Check nothing is connected to the Heltec's GPIO48, which the firmware toggles internally to zero both timers.

</details>

<a name="edge-counts-climb-with-the-plate-quiet"></a>
<details>
<summary><b>Edge counts climb with the plate quiet</b></summary>

Noise or a contact is crossing the threshold. Raise VTH a little with RV1. If one channel is far noisier than the rest, check that its cable shield is tied to GND at the board end and nowhere else, and that nothing is touching the plate.

</details>

<a name="a-channel-never-fires"></a>
<details>
<summary><b>A channel never fires</b></summary>

Check in order: the screw terminal (left is signal, right is GND and shield), the solder joints at the disc, the amplifier output on TP1–TP5 with a scope while tapping, and the comparator's orientation.

</details>

<a name="taps-are-rejected-typereject"></a>
<details>
<summary><b>Taps are rejected (<code>"type":"reject"</code>)</b></summary>

Fewer than `minch` channels (default 4) fired within the 200 µs window. Tap harder and squarely, raise the gain or lower VTH, or find the dead channel. In the web app, a reject shows as an "Impact heard but not placed" banner that names the sensors that didn't fire.

</details>

<a name="repeated-taps-at-one-spot-scatter-by-more-than-a-few-mm"></a>
<details>
<summary><b>Repeated taps at one spot scatter by more than a few mm</b></summary>

Timing jitter. Lower VTH toward the noise floor, confirm the disc bonds are thin and rigid, and check that nothing (a cable, the jig, a pod) is touching the plate near a sensor.

</details>

<a name="hits-appear-mirrored"></a>
<details>
<summary><b>Hits appear mirrored</b></summary>

`set flip 1 0` mirrors x (or `set flip 0 1` for y), then `save`. The default coordinate frame is the front view with x as the shooter sees it; a mirror usually means the sensor coordinates were entered in the model's back-view frame instead of the front-view values the OpenSCAD console prints.

</details>

## Calibration

<a name="fitted-wave-speed-is-far-outside-25007000-ms"></a>
<details>
<summary><b>Fitted wave speed is far outside 2500–7000 m/s</b></summary>

The sensor coordinates or the tap positions are wrong. Check `show` against the jig's console `SENSOR` lines, that S1 is on channel 1 and so on, and that you tapped the guide the firmware was told (`cal at P2` while tapping P2).

</details>

<a name="held-out-error-is-over-2-mm-on-one-side-of-the-plate"></a>
<details>
<summary><b>Held-out error is over 2 mm on one side of the plate</b></summary>

One sensor is off. Compare the fitted delays with the previous calibration; a delay that jumped points at a debonding disc or a moved pod tugging the cable. Re-glue if the disc is loose. On a round plate, also check the rim alignment mark; a rotation error grows with distance from centre.

</details>

<a name="calibration-from-the-phone-stalls"></a>
<details>
<summary><b>Calibration from the phone stalls</b></summary>

The LoRa reply was lost. The web app already resends each command twice before it gives up, and the target runs a resent command only once. Once the app gives up, though, pressing the button again sends a new command, which the target runs again. For most buttons that's harmless, but not for **Undo last tap**: if the undo did run, a second press removes another tap. When an undo gets no reply, the wizard re-reads the tap counts from the target (`cal list`); check the counts it shows before you press Undo again. If it keeps happening, run the signal range test; the calibration relay needs a healthy link.

</details>

<a name="the-target-says-not-calibrated"></a>
<details>
<summary><b>The target says NOT CALIBRATED</b></summary>

The target has no usable saved settings, so it is running on the built-in defaults and its hits will be off. This is normal on a new board or after `defaults`. Otherwise, read the boot message on the target's serial monitor: it says whether nothing was saved or the saved values couldn't be used, and why. To fix it, paste a backup from `export` and `save`, or calibrate again ([Step 9](Step-9-Calibrate)) and `save`. The warning clears as soon as you save.

</details>

## Shooting

<a name="shots-near-the-ring-edge-are-flagged-high_resid"></a>
<details>
<summary><b>Shots near the ring edge are flagged <code>high_resid</code></b></summary>

The far sensors are catching the strong slow wave instead of the weak fast one, which puts the hit off by centimetres. Lower VTH, and if needed raise the gain, so every channel triggers on the fast first arrival. Check on the scope with a light round.

</details>

<a name="one-hit-reports-twice"></a>
<details>
<summary><b>One hit reports twice</b></summary>

The plate is still ringing when the capture re-arms. Raise the hold-off: `set hold 400` or `500`, then `save`.

</details>

<a name="phantom-shots-with-nobody-shooting"></a>
<details>
<summary><b>Phantom shots with nobody shooting</b></summary>

Something is touching the plate: a cable slapping it, the box knocking it, a pod rim rattling, fragments on the stand. Find the contact. Fit cable clips on loose runs, check the box clearance, and check that no pod has foam or tape under it.

</details>

<a name="shots-during-fast-strings-are-missing"></a>
<details>
<summary><b>Shots during fast strings are missing</b></summary>

Hits inside the hold-off are not recorded: 4 per second at 250 ms, 2 at 500 ms. At SF9 the radio also falls behind fast strings; the queue absorbs about 15 shots and then drains at about 3 per second.

</details>

<a name="the-app-says-impact-heard-but-not-placed"></a>
<details>
<summary><b>The app says "Impact heard but not placed"</b></summary>

The target heard a hit, but fewer than `minch` sensors (default 4) fired within the 200 µs window, so it couldn't place it. The banner names the sensors that didn't fire.

- **Now and then, on edge hits or with others shooting nearby:** normal. Fragments striking the stand and shots on nearby steel trigger a sensor or two without being a hit on the plate.
- **The same sensor keeps showing up as not firing:** its disc is probably working loose, or its cable or plug has a fault. Check **Sensor health** too, then follow [Accuracy drifts over a session](#accuracy-drifts-over-a-session).
- **Different sensors each time, on solid hits:** the thresholds may be set too high for this plate and distance. Raise the gain or lower VTH a little, then recheck on the bench that the plate stays quiet ([Edge counts climb with the plate quiet](#edge-counts-climb-with-the-plate-quiet)).

The target sends at most one notice every 2 s, so a burst shows as a single banner with a count. If a notice is lost over the radio, the banner still appears after the target's next 30 s status, but without the sensor names. Both boards need firmware from 2026-11-19 or later; an older receiver ignores the notices.

</details>

<a name="accuracy-drifts-over-a-session"></a>
<details>
<summary><b>Accuracy drifts over a session</b></summary>

Open **Sensor health** in the web app. It counts how often each sensor missed a shot or was dropped for a bad time over the last 20 live shots, and shows a warning such as "Sensor S3 missed 5 of the last 20 shots" when one sensor keeps failing. A sensor that keeps missing or getting dropped, or a rising residual on one channel, usually means its disc is working loose under repeated shock. Re-glue and recalibrate, then press **Reset counts**. If a sensor hasn't fired at all, check its cable and plug before the bond. Also inspect the plate for cratering near that sensor.

</details>

<a name="the-web-app-shows-old-shots-or-is-missing-some"></a>
<details>
<summary><b>The web app shows old shots or is missing some</b></summary>

Shots live in each browser's local storage, not on the receiver. The receiver keeps only the last 64 in RAM for catching up, so a phone that was off the network for more than 64 shots misses the earlier ones. Clearing the browser's site data clears the shots.

</details>
