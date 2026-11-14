# Acid-Etch an Aiming Target

A bare or freshly painted plate gives you nothing precise to aim at, so your groups wander around a guessed centre. An etched target fixes that: a shallow pattern of rings and a centre mark, cut into the front face with ferric chloride, that lines up exactly with the sensor ring's centre. Because the lines are recessed, they hold paint and stay visible through many repaints, and the point you aim at is the same point the web app treats as 0, 0. Alternatively you can leave it without paint for a more challenging to see, persistent mark.

Etching is a cold chemical process. It doesn't heat the steel, so it leaves the plate's hardness alone, unlike drilling, grinding hard or welding (which you should never do to AR500).

> [!WARNING]
> **Work in progress.** This method hasn't been tested on a finished OpenGong plate. Try it on an offcut first if you can.

## What you need

| Item | Notes |
| --- | --- |
| Ferric chloride solution | Sold as PCB etchant, usually about 40%. 250–500 ml is plenty for one plate. |
| Resist (stencil) | Adhesive vinyl cut on a vinyl cutter (Cricut, Silhouette or similar) is the easiest. Alternatives: vinyl electrical tape and a craft knife, or a coat of enamel paint or nail polish with the design scratched through. |
| Masking tape and plastic sheet | To protect the rest of the plate, its edges and the back face |
| Plumber's putty or modelling clay | Optional. Builds a dam around the design so the etchant can pool. |
| 120–400 grit sandpaper, isopropyl alcohol | Surface prep |
| Baking soda | Neutralising the etchant and the plate afterwards |
| Plastic tray, plastic or glass containers, foam brush or cotton swabs | **No metal containers or tools.** Ferric chloride eats them. |
| Nitrile gloves, safety glasses, old clothes | Ferric chloride is corrosive and stains skin, clothes, concrete and stainless steel permanently |
| Contrasting paint | To fill the etched lines afterwards |

## 1. Choose when to do it

**Best: before [Step 7](Step-7-Glue-and-Wire-the-Sensors).** The plate is bare, nothing can be damaged, and you can flip it freely.

**After the sensors are glued:** still possible, since the etch goes on the front face and the sensors are on the back. Take the electronics box and pods off, lay the plate face up on blocks so the sensors and leads hang clear, and keep every drop of etchant away from the back face. The piezo discs, solder joints and cables won't survive a splash. Don't re-seat or knock the jig-placed sensors while you work.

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
2. Sand the area to bright, even metal, finishing with 400 grit. Mill scale and rust resist the etchant and give patchy lines, so get all of it off.
3. Wipe with isopropyl alcohol and let it dry. Don't touch the cleaned area with bare fingers.

As in Step 7, bare AR500 starts to oxidise within hours, so **etch the same day you sand.**

## 5. Apply the stencil

1. Apply the vinyl with transfer tape, lining up its registration lines with your pen lines and its centre with your centre mark.
2. Burnish every edge firmly with a plastic card or a fingernail. Any lifted edge lets etchant creep under and blurs the line.
3. Peel off the stencil's registration lines if they were cut as etch lines and you don't want them in the steel.
4. Mask everything outside the stencil with tape and plastic sheet, including the plate edges and the hanger holes. If the sensors are already glued, cover the whole back face as well.
5. Optional: press a ring of plumber's putty around the design, about 10 mm high, to make a shallow pool.

## 6. Etch

Work outdoors or in a well-ventilated space, with gloves and glasses on.

1. Lay the plate face up and level, on a plastic sheet or tray.
2. Warm the ferric chloride by standing its bottle in hot tap water for a few minutes. Warm etchant (about 40–50 °C) works much faster than cold. Never heat it on a stove or in a microwave.
3. Pour or brush the etchant over the design so every exposed line is covered.
4. Keep it moving. Every few minutes, dab or brush the lines gently with a foam brush or swab to carry away the sludge that forms. Still etchant slows down and etches unevenly.
5. Check the depth after 15 minutes: soak up the etchant from a small area with a paper towel and look at a line edge-on, or feel it with a fingernail. Aim for **about 0.1–0.2 mm**, enough to catch a fingernail and hold paint. That typically takes 20–60 minutes, depending on temperature and the strength of the solution.
6. Don't over-etch. Deeper doesn't make the lines more visible, it only undercuts the stencil and widens them.

## 7. Neutralise and clean up

1. Soak up the etchant with paper towels and put them in a plastic bag.
2. Flood the area with a solution of baking soda in water (a few tablespoons per litre) and let it fizz for a minute. Then rinse with plenty of clean water.
3. Peel off the stencil and masking. Rinse again, then dry the plate thoroughly straight away.
4. Wipe the face with isopropyl alcohol.

**Disposal.** Used ferric chloride contains dissolved iron and copper and is hazardous waste in most places. Don't pour it down a drain or onto the ground, and don't put it in a stainless steel sink. Neutralise it with baking soda or washing soda until it stops fizzing, let the sludge settle, and take it to your local household hazardous waste site. Unused etchant can go back in its bottle and be reused.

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

- Ferric chloride is corrosive to skin and eyes. Wear gloves and glasses, and rinse any splash with plenty of water.
- Keep etchant, rinse water and sludge away from children, pets, drains and the plate's electronics.
- An etched line is a tiny groove. Keep the etch shallow and the lines narrow, and don't etch large solid areas. If your plate maker says not to mark the face, follow their advice.
- Etching doesn't change the plate's ammunition rating. Keep following the plate-rating table in [Step 11](Step-11-Range-Setup-and-First-Shots).

## Back to

[Accessories and Tips](Accessories-and-Tips)
