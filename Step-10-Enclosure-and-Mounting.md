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

1. Make a short bracket from aluminium flat bar and square tube (steel works if you paint it) that hangs from the **bolt(s) through the plate's hanger holes**, where the chains attach to the plate (not the frame end). The box must swing with the plate.
2. Fit rubber washers or bushings at the joint. Isolating the box doesn't affect timing, which comes only from the sensors bonded to the steel.
3. Mount the box so it stands **3–5 cm off the back face** and can never touch the plate, even mid-swing.
4. Keep the box inside the plate's outline as seen from the firing line, so the plate covers it from misses.
5. Don't hang the box from the magnetic sensor covers. Their magnets are sized for a 55 g pod and will slip under a box.

Two example brackets, one for a plate with a single hanger hole and one for a plate with two. Neither needs bending: a short length of square tube on each hanger bolt spaces the bracket off the steel, and the rest is straight flat bar.

![A 12 in round plate with one hanger hole (left) and one with two (right), seen from the back face. The box is drawn see-through.](images/bracket_render.png)

![The same two plates from the side, steel on the right. A square tube spacer on each hanger bolt holds the flat bar and the box 40 mm off the back face, and the chains rise clear on the front.](images/bracket_side.png)

- **One hole: tube and strap.** The hanger bolt clamps a square tube spacer against the steel, and a straight flat bar strap against the tube. The box hangs from the strap. It can turn about its single bolt, so tighten the nut until the rubber pad grips and check after the first session that the box still hangs square.
- **Two holes: tubes, crossbar and drop strap.** Each hanger bolt clamps its own tube spacer. A flat bar crossbar spans both tubes, and a straight drop strap bolts to its centre with two M5 bolts and carries the box. Two bolts can't turn, so the box stays square.
- **Bolt stack**, from the back face outward: rubber pad, square tube, the flat bar with a rubber top-hat bushing in its oversize hole, rubber washer, fender washer, nyloc nut. The bolt passes through the tube, so you'll need a longer hanger bolt.

Hanger holes sit in different places on every plate, and boxes differ too, so the bracket must be custom fit and this guide doesn't give exact measurements. Treat these as sketches. Measure your plate and box, then cut the tube spacers to set the box 3–5 cm off the steel and the flat bar to reach the box's mounting lugs. All the parts are at a local hardware store ([Step 2](Step-2-Parts-and-Tools#25-enclosure-and-mounting)). The parametric model, [Box Bracket/opengong_bracket.scad](https://github.com/somekid6/OpenGong/tree/main/Box%20Bracket), can help: give it your own hole positions and box size and it works out starting lengths for the tubes, bars and bolts, and shows the sensor pods so you can check the bracket clears them.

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

The receiver needs no box on the bench. Away from the bench it goes in one of two cases:

| | Personal case | Range-mounted box |
| --- | --- | --- |
| For | Carrying to the range and home again | A receiver that stays at the firing line |
| Build | A printed Heltec V3 case from an existing project | A sealed junction box, built to the same outdoor standard as the target box |
| Power | A Li-ion cell in the case, or a USB power bank | A power bank or range power, plugged in on the day |
| Antenna | Dipole screwed straight onto the case | Dipole on a 2–3 m pole, fed by coax |

Whichever case you use, keep the dipole vertical, off the bench, away from vehicles and not where people stand. A 2–3 m pole at the firing line is the cheapest range upgrade.

### 10.8.1 Personal case

The receiver is a bare Heltec WiFi LoRa 32 V3. That's a popular Meshtastic board, so plenty of printable cases for it already exist and you don't need to design one. Pick a case that has:

- **A hole for an SMA pigtail.** The best ones have a flat or a nut pocket that stops the connector turning when you screw the antenna on. Skip cases built around the stock spring antenna, because the receiver needs a proper dipole ([Step 2](Step-2-Parts-and-Tools#21-electronics-modules-and-radio)). Check the hole's clearance against your dipole's base diameter.
- **A window over the OLED**, so you can read the Wi-Fi name and last hit, and access to the USB-C port and both buttons.
- **A battery bay**, if you want it cordless. This is optional, since a power bank on a USB cable works too.

Some cases that fit. Other people made these, so check each licence before you share or sell prints:

| Case | Battery | Notes |
| --- | --- | --- |
| [H1 case for Heltec V3](https://www.printables.com/model/741974-h1-case-for-heltec-v3-running-meshtastic) (also on [MakerWorld](https://makerworld.com/en/models/160873)) | Flat LiPo up to 8 × 30 × 49 mm | Built for an SMA pigtail; antenna base up to 10 mm |
| [Heltec v3 with single 18650](https://www.printables.com/model/935738-heltec-v3-with-single-18650-for-meshtastic) | One protected 18650 | Cutout stops the SMA turning; four M2 screws |
| [Compact 18650 Heltec V3 case](https://www.printables.com/model/1339663-compact-18650-heltec-v3-case-for-meshtastic) | One 18650, swappable | Battery kill switch; antenna base up to 13 mm |
| [Heltec v3 case for 3000 mAh battery](https://www.printables.com/model/1354283-heltec-v3-case-for-3000mah-battery) | 3000 mAh flat cell | Snap-together; a tight fit |

**Print it in PETG**, like the covers. PLA goes soft in a car parked in the sun.

**If you fit a battery:**

- The Heltec has its own charger and a 2-pin JST SH 1.25 mm battery socket that charges over USB-C. Cells sold with that plug don't follow one polarity standard. **Before plugging a cell in, check that its red lead lines up with the + mark on the board.** A reversed cell destroys the board.
- Use a protected cell (one with a built-in protection circuit).
- The Wi-Fi network stays on the whole time, so expect a draw of roughly 100 mA. That's about 8–10 hours from a 1000 mAh cell, and a full day from a 3000 mAh cell. These are estimates, so time yours on the bench before relying on it.

### 10.8.2 Range-mounted box

A receiver that stays at the range is outdoors all year, just like the target box. Build it to the same standard as [10.2](#102-prepare-the-box): an IP65/IP67 polycarbonate or ABS box, cable glands and connectors on the **bottom face only**, a bulkhead SMA with an O-ring, an ePTFE breather vent and silica gel, and a conformal-coated board. It doesn't swing or take hits, so the shock-proofing can be lighter. These things differ from the target box:

- **Don't skip the vent.** With only a USB socket and an SMA connector in its wall, this box seals tighter than the target's, but it heats and cools every day just the same. Without a vent it pulls humid air past the lid gasket and collects condensation on the board. Fit the M12 ePTFE vent on the bottom face, next to the USB socket, and change the silica gel when it saturates.
- **Box size.** Only the Heltec goes inside: no analog board and no sensor cables. About 100 × 70 × 50 mm is plenty. Hold the board in a printed tray, or with foam and a cable tie, so it can't rattle.
- **Plastic only, never metal.** The Heltec's Wi-Fi antenna is on the board, inside the box. A metal box, or a metal plate behind the box, blocks the network that phones join. Polycarbonate and ABS let Wi-Fi through with little loss.
- **Clear lid.** It's more useful here than on the target. The OLED shows the Wi-Fi name and the last hit, so you can see the receiver is alive without opening the box.
- **Antenna on a pole.** Run RG316 coax from the bulkhead SMA up to a vertical dipole on a 2–3 m pole. You can mount the box on the same pole. The coax chain is the same as the target's ([Step 2](Step-2-Parts-and-Tools#21-electronics-modules-and-radio)).
- **Placement.** Put it behind the firing line, to one side of the bench, out of the line of fire, the muzzle blast and the ejected brass. Keep it within the 10–30 m Wi-Fi range of where people will use their phones ([Step 11](Step-11-Range-Setup-and-First-Shots#114-set-up-the-web-app-for-the-plate)). Shade it if you can: a box in full sun gets much hotter than the air. A light grey or clear box stays cooler than a dark one.
- **Don't leave a battery in it.** A lithium cell left in the box bakes in summer, can't be charged below freezing, and nobody is around to watch it. Bring the power with you instead:
  - **Plug in on the day (recommended).** Fit an IP67 panel-mount USB-C socket with a tethered cap on the bottom face. Bring a power bank, keep it under the bench, plug it in when you arrive and take it home when you leave. The bank must not switch itself off at low current ([Step 2](Step-2-Parts-and-Tools#21-electronics-modules-and-radio)).
  - **Range power.** If the range has an outdoor outlet, use an outdoor-rated USB supply in its own weatherproof box, on a GFCI/RCD-protected outlet.
  - Running it unattended around the clock needs about 12 Wh a day. That means solar and a battery sized for cloudy weeks, kept in a separate box: see the accessory guide [Solar Power for the Target and Receiver](Solar-Power-for-the-Target-and-Receiver).
- **Change the Wi-Fi name and password.** The web app has no login beyond the Wi-Fi password, and anyone on the network can clear shots or start a calibration. The default password `opengong` is published in this wiki. Set your own `OG_WIFI_SSID` and `OG_WIFI_PASS` before flashing a receiver that stays at a shared range ([Step 6](Step-6-Flash-the-Firmware)).
- **Theft and tampering.** Fix the box to its post with security screws, or put a padlock through the flange.

## Next

[Step 11: Range Setup and First Shots](Step-11-Range-Setup-and-First-Shots).
