Box the electronics, hang the box from the plate, fit the sensor pods and clips, and put the antenna and power bank on a fixed post. The arrangement matters: the sensor cables must stay short, nothing may touch the plate except the sensors and the magnets, and everything must stay behind the plate.

![Five cover pods and three cable clips on a 12 in round plate, seen from the back face, with the box drawn see-through](images/cover_render.png)

## 10.1 The layout

The target end is split in two:

- **The electronics box moves with the plate.** It hangs from the plate's hanger hardware, 3–5 cm off the back face, centred below the hanger and inside the plate's outline as seen from the firing line. The five sensor cables run to it.
- **The antenna and power bank stay on a fixed post**, to one side and behind cover. A coax run and a power cable cross to the box with slack loops.

Why not put the box on a post behind the target: the sensor cables must be equal and under 30 cm, a chained plate swings further than that on a rifle hit, five cables flexing across a gap fatigue at the solder joints, and anything standing behind the target is in the line of fire.

Why not let the box dangle on the chain: a loose box swings and knocks the plate, and any contact with the steel is recorded as a phantom shot.

## 10.2 Prepare the box

An IP65/IP67 polycarbonate or ABS junction box, about 120 × 90 × 60 mm, with mounting flanges outside the seal.

1. **Cable glands on the bottom face only**, so water drips off instead of running in. One M12/PG7 gland per sensor cable, or one M20 gland with a 5-hole insert, plus one for the power cable.
2. **Antenna feed:** a bulkhead SMA with an O-ring, on a U.FL-to-SMA pigtail to the Heltec. Glue the U.FL end down to the board with hot glue or RTV; it pops off under repeated shock.
3. **Breather vent** (M12 ePTFE) and a silica gel pack. A sealed box that heats and cools every day pulls humid air past its gaskets, and the condensation does more damage than rain.
4. **Board mounting:** screw the analog board to standoffs on the box's four M3 holes. Zip-tie or clip the Heltec into its sockets so it can't walk out.
5. **Shock-proofing:** conformal-coat both boards. Pad empty space with foam so nothing can move.
6. **Lid:** a clear lid lets you read the OLED and LED. Without one, the web app shows everything you need.

Wire the sensors into the terminals as in [Step 7, section 7.6](Step-7-Glue-and-Wire-the-Sensors#76-wire-the-sensors-to-the-board): left screw signal, right screw GND and shield. Leave a drip loop on each cable below the gland.

## 10.3 Hang the box

1. Make a short bracket from steel or aluminium flat bar that hangs from the **bolt(s) through the plate's hanger holes**, where the chains attach to the plate (not the frame end). The box must swing with the plate.
2. Fit rubber washers or bushings at the joint. Isolating the box doesn't affect timing, which comes only from the sensors bonded to the steel.
3. Mount the box so it stands **3–5 cm off the back face** and can never touch the plate, even mid-swing.
4. Keep the box inside the plate's outline as seen from the firing line, so the plate covers it from misses.
5. Don't hang the box from the magnetic sensor covers. Their magnets are sized for a 55 g pod and will slip under a box.

## 10.4 Fit the pods and clips

Fit the pods once the sensors are glued, soldered, potted and calibrated. For each sensor:

1. **Lay the cable.** Leave a small slack loop beside the disc. Push the cable up into the pod's clamp groove from underneath, so the loop sits inside the cap and channel.
2. **Aim the pod.** Turn it so the arrow on its roof and the cable exit point toward the box.
3. **Place it.** Centre the cap over the sensor and lower the pod straight down. The magnets snap on hard, so keep your fingers off the underside.
4. **Check the clearance.** Look under the rim. The silicone, the leads and the slack loop must not touch the pod anywhere. Anything that touches would pass pod vibration to the sensor. If something touches, raise `pot_h` or `pot_clear` in the cover model and reprint.
5. **Tie the cable.** Thread a cable tie down one tie slot and under the cable through the recess, then up the other slot, and pull it tight on the roof. Optional for rimfire and handgun, recommended for rifle.
6. **Mark the position.** Draw a paint-pen line from each pod's edge onto the steel, so you can see later whether it has moved.

Then the clips. Fit one on any cable run that would otherwise lie loose against the plate for more than about 10 cm, typically S3, S4 and S5:

1. Put the clip on the plate where you want it.
2. Lay the cables side by side in the channel on top.
3. For each of the two tie tunnels, push a tie in one side and out the other, bring both ends up the outside walls and over the cables, and pull it snug. Don't crush the cables. Trim the tails.

Route the cables down and back to the box. A cable slapping the plate is a contact, and contacts make phantom shots.

The pod rim stands 1.5 mm off the steel so water drains and the edge can't rattle. Don't seal that gap with foam or tape; anything compressed between pod and plate pushes against the magnets.

## 10.5 Removing the pods for calibration

The jig has to sit flat on the plate, so the pods come off first:

1. Cut the cable tie.
2. Lever up **one magnet pad at a time** with a plastic pry tool at its edge. Pulling a pod straight off takes more than 10 kg.
3. Lift the pod clear without sliding it across the sensor.
4. After calibrating, refit with fresh ties.

## 10.6 Antenna and power on the fixed post

- **Antenna:** a 915 MHz dipole (868 in the EU) on a 1–2 m mast, vertical, out of the line of fire, with no steel between it and the firing line. An antenna on the box would sit behind the plate, and steel in the path costs 20 dB or more. Run flexible coax such as RG316 to the box's bulkhead SMA, with a slack loop where it crosses to the swinging part. The coax's male end goes on the box's female bulkhead and the antenna screws onto its female end ([Step 2](Step-2-Parts-and-Tools#21-electronics-modules-and-radio) has the full chain).
- **Vertical means the radiating elements, not the bracket.** A stick dipole simply points up. A T-shaped wire dipole, with the coax feeding the middle of two arms, must hang with one arm pointing up and the other down. Arms laid out horizontally make it horizontally polarized, and against the vertical receiver antenna that costs 10–20 dB.
- **Power bank:** in its own small weatherproof box, with a slack loop in the USB cable to the target box. A single power cable tolerates flexing far better than the sensor cables. Check that the bank doesn't switch itself off at the target's low idle current.
- **Shield the power bank from splash.** Bullet fragments spray out sideways from the plate face, and they also come off nearby targets. Put the post well to the side, behind the plate line, and put steel between the bank's box and every target it can see, not just this one. A plastic box stops nothing. If you can see the bank from the face of any steel on the range, a fragment can reach it.
- **No LiPo on the swinging assembly.** A fragment hit on a lithium pouch can start a fire. The same holds for the bank on the post, which is why it needs its own steel shield.

## 10.7 Steel shield

Cover the box, the cables and the bottom of the plate with a steel shield such as 1/4 in steel angle, mounted so that bullet splash spraying along the plate face can't reach anything. Everything electronic, including every cable, must be fully behind the plate under that shield.

## 10.8 Receiver end

The receiver needs no box for bench use. For a day at the range, any small case with the antenna outside works. Keep its dipole vertical, off the bench, away from vehicles and not where people stand. A 2–3 m pole at the firing line is the cheapest range upgrade.

## Next

[Step 11: Range Setup and First Shots](Step-11-Range-Setup-and-First-Shots).
