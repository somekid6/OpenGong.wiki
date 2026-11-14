Two OpenSCAD models produce every printed part:

- **[opengong_jig.scad](https://github.com/somekid6/OpenGong/blob/main/Placement%20Jig/opengong_jig.scad)**: the placement jig. A ring that sets the position of every sensor and every calibration punch point on the back of the plate, with a swappable adapter for rectangular or round plates.
- **[opengong_cover.scad](https://github.com/somekid6/OpenGong/blob/main/Sensor%20Cover/opengong_cover.scad)**: the sensor cover pods and cable clips, held to the plate by pot magnets.

Both models are parametric. Before printing anything, you set a handful of values to match **your** parts. Get the calipers out.

![The jig on a 12 in round plate (left) and a 12 × 12 in rectangular plate (right), seen from the back face](images/jig_render.png)

## 4.1 Install OpenSCAD and open the models

Install [OpenSCAD](https://openscad.org/) (free). Open each `.scad` file and use **Window → Customizer** to change parameters, or edit the values at the top of the file. Press **F5** to preview and read the **console**: both models print the numbers you need and a `WARNING` line if a part won't fit. Don't print until all warnings are gone.

## 4.2 Measure your parts

| Measurement | Jig parameter | Cover parameter |
| --- | --- | --- |
| Piezo disc diameter | `disc_d` (default 15) | `disc_d` (default 15), same value |
| Nose diameter of your automatic centre punch | `guide_d` (default 8). The bore prints at exactly this size; add about 0.2 mm if your printer prints holes tight. | |
| Sensor cable outside diameter | | `cable_d` (default 4.5). The clamp groove prints 0.2 mm narrower so the cable snaps in. |
| Pot magnet diameter and height, rubber included, stud excluded | | `mag_d` (22), `mag_h` (6) |
| Room needed around and above a potted disc, including leads and silicone | | `pot_clear` (6), `pot_h` (10). The cap must clear everything by at least 1 mm. Measure after potting a test disc, or leave the defaults and check the clearance when you fit the pods in [Step 10](Step-10-Enclosure-and-Mounting). |

## 4.3 Set the jig for your plate

| Parameter | Default | Set it to |
| --- | --- | --- |
| `rect_center_from_bottom` | 152.4 | Rectangular plate: distance from the ring centre to the bottom edge. The default centres the ring on a 12 × 12 in plate. Must be at least about 141.8 mm. |
| `rect_center_from_side` | 152.4 | Rectangular plate: distance from the ring centre to the edge that gets the side stop. Must be at least about 150.6 mm. |
| `rect_side` | −1 | Which edge gets the side stop. −1 is the left edge seen from the back (the shooter's right). |
| `plate_d` | 304.8 | Round plate: its actual diameter. Must be at least about 304.3 mm with the default ring, so a 12 in plate fits with 0.5 mm to spare. |

Leave `ring_r` at 120 unless you know you need a different sensor ring. Changing it changes every sensor and punch coordinate, and the firmware's built-in P0–P5 and H1/H2/H4 names stop matching. The [jig README](https://github.com/somekid6/OpenGong/blob/main/Placement%20Jig/README.md#changing-the-ring-size) covers what else to update if you do.

Press F5 and read the console. Note the `SENSOR S1 … S5` and `PUNCH` lines: they are the front-view coordinates you will give the firmware. With the defaults they match the firmware's own defaults, so nothing needs changing.

## 4.4 Export the STL files

To export from the OpenSCAD GUI, set `part` (and `segment_index` for the ring segments) in the Customizer, render with **F6**, then export with **F7**. Repeat for each part.

<details>
<summary>Or export everything from a command line</summary>

Bash shown; add `-D` overrides for any values you changed, such as `-D disc_d=12.7`.

```sh
# Jig
S=opengong_jig.scad
openscad -o test_bar.stl -D 'part="test_bar"' $S
for i in 0 1 2 3 4; do openscad -o S$((i+1)).stl -D 'part="segment"' -D segment_index=$i $S; done
openscad -o hub.stl -D 'part="hub"' $S
# rectangular plate
openscad -o rect_bottom.stl -D 'part="rect_bottom"' $S
openscad -o rect_side.stl   -D 'part="rect_side"'   $S
# round plate
openscad -o round_top_flex.stl -D 'part="round_top_flex"' $S
openscad -o round_left.stl     -D 'part="round_left"'     $S
openscad -o round_right.stl    -D 'part="round_right"'    $S

# Covers
S=opengong_cover.scad
for i in 1 2 3 4 5; do openscad -o pod_S$i.stl -D 'part="pod"' -D "pod_label=\"S$i\"" $S; done
openscad -o clip.stl -D 'part="clip"' $S
```

</details>

### What to print

| Part | Qty | Needed for |
| --- | --- | --- |
| `test_bar` | 1 | Print first, in the same material and settings as everything else |
| `segment` 0–4 (S1–S5) | 5 | Every plate. Each holds one sensor pocket, one spoke and one lug. S1 has the "up" arrow. |
| `hub` | 1 | Every plate. Carries punch guide P0. |
| `rect_bottom`, `rect_side` | 1 each | Rectangular plate only |
| `round_top_flex`, `round_left`, `round_right` | 1 each | Round plate only |
| `pod` | 5, plus a spare | Set `pod_label` to S1…S5 so each pod is engraved |
| `clip` | 2–3 | Cable clips for the long runs, typically S3, S4 and S5 |

Don't print the `assembly` parts; they are previews only.

The receiver's carry case isn't in these models. Print a ready-made Heltec V3 case instead, in PETG; [Step 10](Step-10-Enclosure-and-Mounting#1081-personal-case) lists some that fit and what to look for.

## 4.5 Print

1. **Test bar first.** Print the 200 mm `test_bar`, measure its length with calipers, and set the XY scale of every jig and cover part in your slicer to 200 ÷ measured length. A bar measuring 199.4 mm needs a scale of 100.3 %. If you print in more than one material, print a bar in each and scale each part from its own bar.
2. **Material: PETG** for everything. It stays springy and tough, so the round-plate flex hook keeps its preload, the puzzle joints flex as they press together, and the punch guides don't crack. It also holds its shape to about 75 °C on a plate left in the sun. PLA is acceptable for the jig of a rectangular plate kept out of heat, but not for `round_top_flex` and not for the pods, which sit on hot steel under screw clamping load. Avoid TPU and silk PLA.
3. **Settings for the pods and clips:** 4 perimeters and 40 % or more infill, so the magnet pads are close to solid.
4. **Orientation:** every part is exported in its printing orientation. Segments and hub flat face down, bosses up. Adapters plate-side face up. Pods roof down. Clips magnet side down. **No part needs supports.**
5. **Bed size:** `rect_bottom` is about 200 mm long and needs a 220 mm-class bed. Each segment fits within about 129 × 129 mm. Everything else is smaller.

![Details: a sensor pocket with its three locating ribs, a ring puzzle joint, and the top flex hook](images/jig_details.png)

## 4.6 Assemble the jig

1. Lay the five segments flat on a table or glass sheet, S1 to S5 in order, with S1's "up" arrow pointing up.
2. Press each ring joint together. Each segment has a knob at one end and a socket at the other.
3. Press the hub into the five spoke knobs.
4. Press the adapter into the lugs. The knob on each adapter goes into the socket on its lug.
   - **Rectangular plate:** the bottom bar (2 stops) goes on the two lower lugs, and the side piece (1 stop) on the side lug that `rect_side` chose.
   - **Round plate:** the flex hook goes on the top lug and the fixed hooks on the two lower lugs.
5. The joints lock in-plane on their own. If a knob won't go in, check the slicer's XY scale and elephant-foot compensation before touching the `fit` clearance (0.15 mm per side). A drop of CA in each joint is optional and makes the ring stiffer, but it can no longer be taken apart.

Keep the jig after gluing. It goes back on the plate for every calibration.

## 4.7 Fit the magnets to the pods and clips

![Left: a pod on the plate with its two magnets and the cable leaving the clamp. Middle: the pod's underside. Right: a cable clip carrying three cables.](images/cover_details.png)

Each pod takes two pot magnets and each clip one. Seat each magnet in its recess on the underside, rubber face out, and fasten it from the top through a washer:

- **Internal-thread magnet:** use an M4 screw that is 3.8 mm plus the magnet's thread depth minus 0.5 mm, usually **M4 × 8**. The cover model's console prints a `FASTENER` line with the exact length for your settings. Thread it in by hand first. If it bottoms before it clamps, add a washer.
- **Stud magnet:** if the stud sticks out 8.8 mm or more above the magnet, use a **nyloc nut**. If it is shorter, use a plain nut.
- **Threadlocker:** a small drop of blue threadlocker on any screw or plain nut. Keep it off the plastic, since threadlocker can crack some plastics.
- **Tightness:** snug, not hard. The threadlocker or nyloc stops it working loose; extra torque only crushes the plastic.

Set the finished pods aside. They go on the plate only after the sensors are glued, soldered, potted and calibrated ([Step 10](Step-10-Enclosure-and-Mounting)).

## Next

[Step 5: Assemble the Analog Board](Step-5-Assemble-the-Analog-Board), once the boards and parts arrive.
