Calibration measures two things the jig can't give you: the **wave speed** in your plate and each channel's **fixed delay** (cable, sensor and glue differences). It takes about 10 minutes with the jig and the centre punch. The fit runs on the target board itself, so no laptop is needed, and you can run it from a phone at the firing line.

Recalibrate for every plate, after re-gluing a sensor, and whenever the held-out check drifts.

## 9.1 How it works

You tap the plate through the jig's punch guides at known positions. The fitting points P0–P5 give the fit; the held-out points H1, H2 and H4 check it. With known tap positions, the arrival-time model is linear in the unknowns, so the target solves it directly.

| Point | x | y | Use |
| --- | --- | --- | --- |
| P0 | 0 | 0 | Fit (hub) |
| P1 | 0 | 60 | Fit |
| P2 | 57.06 | 18.54 | Fit |
| P3 | 35.27 | −48.54 | Fit |
| P4 | −35.27 | −48.54 | Fit |
| P5 | −57.06 | 18.54 | Fit |
| H1 | 87.50 | 28.43 | Held-out check |
| H2 | 54.08 | −74.43 | Held-out check |
| H4 | −87.50 | 28.43 | Held-out check |

Coordinates are in mm, front view, from the ring centre. Round bosses on the jig are the fitting points and square bosses the held-out checks. The firmware knows these names, so you never type the numbers unless you changed the jig's ring.

Taps land on the **back face**, the same face as the sensors, so the fit uses zero plate thickness. Live shots on the front face use the real thickness. The firmware handles this: `cal start` assumes back-face taps.

## 9.2 Set up

1. If the sensor pods are fitted, take them off ([Step 10](Step-10-Enclosure-and-Mounting#105-removing-the-pods-for-calibration)).
2. Seat the jig exactly as in [Step 7](Step-7-Glue-and-Wire-the-Sensors#74-seat-the-jig-and-prepare-the-plate): into the corner on a rectangular plate, or hooked and aligned to the rim mark on a round plate.
3. Power the target. If you are calibrating from the firing line, power the receiver too and join its Wi-Fi.

## 9.3 Run the calibration

You can run the calibration in either of two ways. Both send the same commands to the target. Expand the one you'll use.

<details>
<summary><strong>Option A: From the serial console</strong></summary>

Type these into the target's serial monitor, or into the receiver's, which relays them over LoRa:

```
cal start                 # back-face taps (thickness 0 for the fit); "cal start front" for front-face taps
cal at P0                 #   ...tap 3-5 times through guide P0...
cal at P1                 #   ...tap 3-5 times... and so on through P5
cal list                  # taps per point
cal undo                  # drop the last tap if it was a bad one
cal fit                   # fits wave speed + delays; prints per-point error with the new values
cal apply                 # copy the result into the live config
cal stop
check H1                  # tap held-out guide H1 3-5 times; judge err_mean_mm (aim for < 2 mm)
check H2
check H4
check off
save
```

Tap each guide 3–5 times with the automatic centre punch, squarely down the bore. If a tap is flagged or the plate was knocked, `cal undo` drops it.

After `cal fit`, read the output:

- **Wave speed** should land somewhere around 5900 m/s for AR400, AR500 or AR550. A value far outside 2500–7000 m/s means the sensor coordinates or tap positions are wrong.
- **Channel delays** are relative to channel 1, so they can be negative. Tens to a few hundred ns is normal.
- **Per-point error** at P0–P5 should be about 1 mm or less.

`check` reports each shot's error from the named point. A single tap can exceed 2 mm from timing jitter alone; judge the mean of 3–5 taps (`err_mean_mm`). If all three held-out points come in under about 2 mm, you're done. `save` stores the result in the target's flash.

**Turn `check off` before live fire.** While check is on, shots are solved for the back face.

Variants: `cal fit fixv` fits only the delays and keeps the current wave speed. If you calibrate on the front face for some reason, use `cal start front`.

</details>

<details>
<summary><strong>Option B: From a phone</strong></summary>

![The calibration wizard on guide P2, with the jig drawn as seen from behind the plate](images/webapp-phone-calibration-tap.png)

1. Join the receiver's Wi-Fi and open the web app ([Step 6](Step-6-Flash-the-Firmware#65-try-the-web-app)).
2. Open **Target calibration** and press **Start guided calibration**. It reads the target's current values first, so the fit can be compared with them.
3. Tap each round guide P0–P5 3–5 times. A diagram of the jig, drawn from the back, shows which guide is next, and each tap appears as it is recorded. **Undo last tap** removes a slip.
4. The target fits the wave speed and delays. The page shows the fitted values next to the old ones, plus each guide's error.
5. Apply the fit, then tap each square guide H1, H2 and H4 to check it. Aim for a mean error under 2 mm.
6. Save the values on the target, or discard them to go back to the saved ones.

The wizard sends the same commands as Option A. Commands over LoRa aren't acknowledged, so the wizard resends a command up to twice when no reply arrives. It resends with the same sequence number, and the target answers a repeat with its saved reply instead of running it again, so a retried `cal at` or `cal undo` can't add or remove an extra tap. The wizard uses the default jig's guide names, so a modified ring still needs the console with numeric coordinates.

**Edit values by hand**, in the same panel, sets the wave speed, thickness, aim point, delays and sensor positions directly.

</details>

## 9.4 After calibrating

- `save` (or the wizard's save) if you haven't.
- Lift the jig off.
- Fit the pods and clips ([Step 10](Step-10-Enclosure-and-Mounting#104-fit-the-pods-and-clips)). They don't affect timing, so you calibrate with them off and shoot with them on.
- Write down the fitted speed and delays. If a later check drifts, the comparison tells you which channel moved.

## Next

[Step 10: Enclosure and Mounting](Step-10-Enclosure-and-Mounting).
