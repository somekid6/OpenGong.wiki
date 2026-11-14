# Step 7: Glue and Wire the Sensors

This is the step that sets the accuracy of the whole system. Each piezo disc has to be bonded to bright steel through a thin, rigid glue layer, at the position the jig gives it, and wired so that nothing can tug on it. Work carefully and don't rush the glue.

## 7.1 Optional: bench test on an offcut first

If you have a scrap AR500 offcut and a scope, glue two or three discs to it before committing to the real plate. Wire them to the assembled board and tap the offcut with the centre punch while watching the amplifier outputs on TP1–TP5:

- You should see a sharp first arrival on every sensor, followed by a longer ringing.
- Repeated taps at one spot should give trigger times that repeat within about 200 ns (watch `t_ns` in the shot JSON).
- Note whether the first arrival goes **up** or **down** on the scope. The board expects up. If it goes down on every channel, see [Troubleshooting](Troubleshooting#the-first-arrival-goes-negative) before you glue the real plate.

This costs three discs and an hour, and it teaches you the gluing before it counts.

## 7.2 Prepare the discs

1. Lightly scuff each disc's **brass face** with 400–600 grit until the shine is dulled. Keep it flat and gentle; the disc bends easily. Don't sand the ceramic side or its silvered electrode.
2. Wipe the brass face with isopropyl alcohol.
3. From now on, handle each disc only by its edge or its ceramic side.

Decide now whether to solder the leads before or after gluing. Soldering first lets you work on the bench, but the leads have to come up through the jig's 10 mm boss and clear it when the jig lifts off. Soldering after gluing means working on the plate. Either works; the jig README allows both.

## 7.3 Solder the leads

Each disc gets a short length of the 2-core shielded cable. Open the section that matches your discs, then follow the rules below it, which apply to both.

<details>
<summary><b>Bare discs: solder directly</b></summary>

- **Core 1 → ceramic** (the silvered centre electrode). Use a small blob of solder near the edge of the electrode, with a hot iron and a quick touch. Prolonged heat can damage the piezo ceramic.
- **Core 2 → brass**, at the rim of the disc, outside the ceramic.

</details>

<details>
<summary><b>Pre-wired discs: splice the factory leads</b></summary>

If your discs came with leads already soldered on, keep the factory joints. Desoldering and redoing them heats the ceramic twice for no gain.

1. Check which lead goes to the ceramic electrode and which to the brass. It's usually red to ceramic and black to brass, but look at the joints to be sure.
2. Cut the factory leads to 1–2 cm. They're unshielded, so keep them as short as you can.
3. Splice them to the shielded cable: the **ceramic** lead to **core 1** and the **brass** lead to **core 2**. Insulate each splice with heat-shrink, keeping the hot air away from the disc.
4. When you pot the joints (below), run the silicone over the splices too, so a tug on the cable can't pull on the thin factory wires.

Measure the equal cable lengths from the disc, including the factory tail. If you solder before gluing, make sure the splices are slim enough to pass through the jig's 10 mm boss. If they aren't, splice after the jig comes off.

</details>

**Shield: leave unconnected at the sensor end.** Trim it back and insulate it. The shield is grounded at the board only.

Wire **every disc the same way**. The comparator detects a rising edge, so a disc with swapped leads would trigger on the wrong half of the wave.

Cut all five cables **to the same length, under 30 cm**, long enough to reach the box with a slack loop at the disc, a drip loop at the gland and a few cm to spare. Equal lengths keep the channel delays similar, and the calibration removes what's left.

Once soldered, pot each disc's solder joints in a small dome of neutral-cure silicone. Keep the silicone to the joints and the top of the disc; it should not run under the disc or spread far across the steel. Let it cure.

## 7.4 Seat the jig and prepare the plate

Never drill or weld the plate; heat ruins its hardness.

### Seat the jig

Put the jig flat on the back face with the "up" arrow on segment S1 pointing to the top of the plate as it hangs.

**Rectangular plate.** Push the jig down and into the corner until all three stops touch the plate edges: two on the bottom edge and one on the side.

**Round plate.**

1. Hook the two fixed hooks over the rim at the bottom.
2. Snap the flex hook over the top of the rim. Its thin beam presses against the rim and pushes the plate onto the two fixed hooks, which centres the ring even if the plate diameter is off by about ±1 mm.
3. A round plate has no edge to set rotation. Turn the jig until the sight groove and V-notch on the top hook line up with the centre of the hanger hole, or with a paint mark you put on the rim. A 1 mm misalignment at the rim rotates every coordinate by about 0.4°, which is under 0.7 mm of error at 100 mm from centre. Mark the rim so you can repeat the alignment at every calibration.

### Prepare the plate

1. With the jig seated, mark each pocket position on the plate with a pen.
2. Lift the jig off and sand the five marked spots on the **back face** to bright metal. If you'd rather not mark, sand a generous patch around each spot.
3. Wipe the spots with isopropyl alcohol.
4. Seat the jig again exactly as above.

**Glue the same day you sand.** Bare AR500 starts to oxidise within hours.

## 7.5 Glue the discs

Put the glue on the plate **before** the disc goes in. Once a disc is in its pocket there is only about 0.15 mm of clearance around it, so glue can't be worked under it afterwards.

1. With the jig seated, put a **small** dot of CA or hard-setting epoxy on the bare metal at the centre of one pocket. Reach in through the bore with a toothpick or needle.
2. Drop the piezo disc into its pocket, brass side down. Three ribs centre it.
3. Press on the disc through the 10 mm boss so the glue spreads into a thin, rigid layer. Thin and rigid is what carries the stress wave; a thick or soft layer smears the arrival.
4. Keep the dot small. A 0.8 mm chamfer at the bottom of each pocket catches a little squeeze-out so it can't lock the jig to the plate, but too much glue reaches the ribs or the jig's underside.
5. CA can set before all five discs are pressed, so glue **one pocket at a time**. A slower epoxy such as JB Weld gives more working time.
6. Let the glue cure fully, then lift the jig **straight off** over the sensor leads.

Keep the jig. It goes back on for calibration.

## 7.6 Wire the sensors to the board

Each terminal on the analog board has two screws:

| Screw | Connect |
| --- | --- |
| **Left** | Signal: core 1, from the ceramic electrode |
| **Right** | GND: core 2 (brass) **and** the cable shield |

Sensor S1 goes to J1, S2 to J2 and so on, matching the segment labels on the jig. The channel number is also the firmware's sensor number, so a mix-up here would put every hit in the wrong place.

Tie each shield at the board end only. Keep the analog board within about 30 cm of the sensors, and the Heltec within a few cm of the board, which the box arrangement in [Step 10](Step-10-Enclosure-and-Mounting) gives you.

For bench work in the next two steps, you can lay the plate flat on a padded surface with the board beside it. Fit the pods and clips after calibration, not now.

## Next

[Step 8: Bench Bring-Up](Step-8-Bench-Bring-Up).
