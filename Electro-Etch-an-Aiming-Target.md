A bare or freshly painted plate gives you nothing precise to aim at, so your groups wander around a guessed centre. An etched target fixes that: a shallow pattern of rings and a centre mark, cut into the front face, that lines up exactly with the sensor ring's centre. Because the lines are recessed, they hold paint and stay visible through many repaints, and the point you aim at is the same point the web app treats as 0, 0. Alternatively you can leave it without paint for a more challenging to see, persistent mark.

Electro-etching uses a low-voltage DC supply and salt water to dissolve steel only where the stencil leaves it bare. It needs no corrosive chemicals, the waste is salt water and rust, and it etches only while current flows, so you stay in control of the depth. It's also a cold process. It doesn't heat the steel, so it leaves the plate's hardness alone, unlike drilling, grinding hard or welding (which you should never do to AR500).

> [!WARNING]
> **Work in progress.** This method hasn't been tested on a finished OpenGong plate. Try it on an offcut first if you can.

## What you need

| Item | Notes |
| --- | --- |
| Low-voltage DC power supply, 6–12 V, at least 1–3 A | A bench power supply, an old manual (non-"smart") car battery charger, or a 12 V DC wall adapter. Many smart chargers won't output anything unless they detect a battery. **Never connect anything directly to mains.** |
| Two leads with alligator clips | To connect the supply to the plate and to the cathode |
| Cathode: a scrap of **mild steel** | Flat, a bit larger than your design if possible (see [Etch](#6-etch)). Don't use stainless steel. |
| Cotton cloth, felt or a few layers of paper towel | Wrapped around the cathode to make the etching pad |
| Rubber band or tape | Holds the pad on the cathode |
| Table salt and warm water | About 1–2 tablespoons of salt per cup (250 ml) of water. Non-iodised salt is fine but not required. |
| Resist (stencil) | Adhesive vinyl cut on a vinyl cutter (Cricut, Silhouette or similar) is the easiest. Alternatives: vinyl electrical tape and a craft knife, or a coat of enamel paint or nail polish with the design scratched through. |
| Masking tape | To cover bare steel around the stencil that the pad might touch |
| 120–400 grit sandpaper, isopropyl alcohol | Surface prep |
| Plastic bowl, paper towels | For the salt water and wiping off sludge |
| Gloves and safety glasses | Salt water is harmless, but the sludge stains and the work involves live leads |
| Contrasting paint | To fill the etched lines afterwards |

## 1. Choose when to do it

**Best: before [Step 7](Step-7-Glue-and-Wire-the-Sensors).** The plate is bare, nothing can be damaged, and you can flip it freely.

**After the sensors are glued:** still possible, since the etch goes on the front face and the sensors are on the back. But current flows through the whole plate, and the piezo discs' brass backs may be electrically connected to it, so:

- **Unplug every sensor lead from the electronics box** and take the box and pods off before you connect the power supply.
- Lay the plate face up on blocks so the sensors and leads hang clear, and keep the salt water off the back face.
- Don't re-seat or knock the jig-placed sensors while you work.

## 2. Find the ring centre on the front face

The firmware reports every hit relative to the **centre of the sensor ring** (calibration point P0), not the centre of the plate. Your etched centre mark has to land on that point, as seen from the front.

**Round plate.** The jig's hooks centre the ring on the plate, so the ring centre is the centre of the plate. Find it with a centre-finding square, or by measuring two diameters at right angles.

**Rectangular plate.** The ring centre sits `rect_center_from_bottom` from the bottom edge and `rect_center_from_side` from the edge that took the side stop ([Step 4](Step-4-Print-the-Jig-and-Covers) parameters; 152.4 mm by default, which is the centre of a 12 × 12 in plate). Measure from the **same physical edges** on the front face. Seen from the front, the side-stop edge is on the opposite side to where it was when you looked at the back, so mark that edge with a paint pen before you turn the plate over.

**"Up" matters too.** The jig's S1 arrow points to the top of the plate as it hangs. Etch with the same edge at the top, so a vertical line in your design matches the app's vertical axis.

Mark the centre with a fine pen and draw a light vertical and horizontal line through it. These are your registration lines for the stencil.

## 3. Design the target

Keep it simple and narrow. Thin lines etch cleanly and remove very little steel.

- A **centre dot** of 6–10 mm, or a small cross, as the precise point of aim.
- **Concentric rings** with a line width of about 1.5–3 mm. Useful choices:
  - Rings at the web app's grid spacing for your usual distance, so the plate matches the screen. At 100 yd, 1 MOA is about 26.6 mm (1.047 in) and 0.1 mil is 10 mm.
  - Or round numbers: 25, 50 and 75 mm radius.
- Keep the scoring rings **inside the sensor ring** (about 60 mm radius for the fitting points, 92 mm for the held-out points). Hits inside the ring are where the solver is most accurate.
- Optional short tick marks at 12, 3, 6 and 9 o'clock on the outer ring, to help you line up the stencil and to read the app's axes at a glance.
- Add vertical and horizontal registration lines to the stencil that extend past the design, to line up with your pen lines.

Remember the stencil is a **mask**: the vinyl stays where you want bare, unetched steel, and you weed out (remove) the vinyl where you want the lines etched.

## 4. Prepare the face

1. Strip any paint from the area with paint stripper or 120 grit.
2. Sand the area to bright, even metal, finishing with 400 grit. Mill scale and rust don't conduct well and give patchy lines, so get all of it off.
3. Sand a small bare spot on the plate's edge or inside a hanger hole for the positive clip, so it makes a good electrical contact.
4. Wipe with isopropyl alcohol and let it dry. Don't touch the cleaned area with bare fingers.

As in Step 7, bare AR500 starts to oxidise within hours, so **etch the same day you sand.**

## 5. Apply the stencil

1. Apply the vinyl with transfer tape, lining up its registration lines with your pen lines and its centre with your centre mark.
2. Burnish every edge firmly with a plastic card or a fingernail. Any lifted edge lets salt water creep under and blurs the line.
3. Peel off the stencil's registration lines if they were cut as etch lines and you don't want them in the steel.
4. Mask any bare steel around the stencil that the pad could touch with tape.

## 6. Etch

Work in a well-ventilated space, away from flames and sparks. The process gives off small amounts of hydrogen, and a trace of chlorine from the salt.

1. **Make the pad.** Wrap the mild steel cathode in 3–4 layers of cotton cloth or felt and hold it on with a rubber band or tape. No bare metal should be able to touch the plate. Ideally the pad covers the whole design, so every line etches at the same rate. If it's smaller, work around the design in sections and give each section the same number of passes.
2. **Make the electrolyte.** Dissolve the salt in warm water in a plastic bowl.
3. **Connect, with the supply off:**
   - **Positive (+) to the plate**, on the spot you sanded in step 4. The plate is the anode, which is the side that gets etched.
   - **Negative (−) to the cathode.**

   If the leads are the wrong way round, the steel scrap inside the pad gets etched instead of the plate: the pad turns brown but the lines don't get any deeper. Turn the supply off, swap the leads and try again.
4. Dip the pad in the salt water until it's soaked but not dripping.
5. Turn the supply on and **press the pad flat onto the stencil for 5–15 seconds.** You should see fine bubbles and brown sludge forming at the lines.
6. Lift the pad, wipe the sludge off the lines with a damp paper towel, re-wet the pad, and repeat. Rinse the pad when it gets brown. The sludge insulates the steel and slows the etch.
7. Check the depth every few passes: wipe a line clean and look at it edge-on, or feel it with a fingernail. Aim for **about 0.1–0.2 mm**, enough to catch a fingernail and hold paint. That typically takes a few minutes in total, depending on the supply's current and the size of the design.
8. Don't over-etch. Deeper doesn't make the lines more visible, it only undercuts the stencil and widens them.
9. Turn the supply off before you disconnect anything.

If it's etching very slowly, check that the positive clip has a clean, bare contact, add more salt, or use a supply with more current.

## 7. Clean up

1. Rinse the area with plenty of clean water and wipe off any sludge.
2. Peel off the stencil and masking. Rinse again, then **dry the plate thoroughly straight away**. Salt water makes bare steel flash-rust quickly.
3. Wipe the face with isopropyl alcohol.

**Disposal.** The used salt water holds iron hydroxide (rust) sludge. Let it settle, pour off the water down the drain with plenty of running water, and put the sludge in the household rubbish with the paper towels. Don't pour it onto plants or a lawn, because of the salt.

## 8. Fill the lines and protect the plate

1. Brush or spray a contrasting paint (for example black on a white plate, or the reverse) into the etched lines.
2. Before it dries, wipe the face clean with a rag or plastic scraper held flat. Paint stays in the recesses and the lines stand out sharply.
3. Paint or oil the rest of the bare steel so it doesn't rust.

For a shooting session, paint the face with a **thin** coat of target paint. The recessed lines usually show through as a shadow, and you can wipe the paint off the face with a flat scraper so it fills the lines again. Bullet impacts peen the steel and slowly wear the etch near the centre, so expect to re-etch it eventually.

## 9. Check it against the target

After [Step 9: Calibrate](Step-9-Calibrate), and with `check off` run so the target is solving live shots:

1. Tap the etched centre dot squarely with the automatic centre punch, 3–5 times.
2. The web app should place each tap within a few mm of 0, 0.
3. Tap where the outer ring crosses the vertical tick at 12 o'clock. It should report about x = 0, y = +(ring radius). If it reports a large x instead, the design is rotated relative to the jig's "up".

If the centre is off by a few mm, enter the offset in the web app's target setup ([Step 11.4](Step-11-Range-Setup-and-First-Shots#114-set-up-the-web-app-for-the-plate)), so the app's grid and your etched rings agree.

## Safety notes

- Use only a low-voltage DC supply (12 V or less). Never wire the plate, the pad or the salt water to mains power.
- Turn the supply off before connecting or disconnecting the clips, and don't let the two clips touch each other.
- Work in a well-ventilated space, away from flames and sparks, because of the hydrogen and trace chlorine.
- Use **mild steel**, not stainless, for the cathode, and never make stainless the positive (+) side. Electro-etching stainless steel in salt water can release hexavalent chromium, which is toxic.
- Keep salt water and sludge away from the plate's electronics, and disconnect the sensors from the box before etching a plate with sensors glued on.
- An etched line is a tiny groove. Keep the etch shallow and the lines narrow, and don't etch large solid areas. If your plate maker says not to mark the face, follow their advice.
- Etching doesn't change the plate's ammunition rating. Keep following the plate-rating table in [Step 11](Step-11-Range-Setup-and-First-Shots).

## Back to

[Accessories and Tips](Accessories-and-Tips)
