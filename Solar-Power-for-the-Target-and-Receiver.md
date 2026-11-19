A USB power bank is all OpenGong needs for a range day. If you want the target or a range-mounted receiver to stay on for days or weeks with nobody there to swap banks, give each one a small solar power system: a panel, a charge controller, a 12 V battery and a 12 V → 5 V USB converter, in a weatherproof box on a post.

This is a separate project from the main build and has its own parts list. It doesn't change the target or receiver at all. The solar box simply replaces the power bank and plugs into the same USB-C port.

> [!WARNING]
> **Work in progress.** This design hasn't been tested on a finished OpenGong system, and the power figures below are estimates. Measure your own boards' draw ([section 1](#1-measure-what-your-boards-draw)) before you buy parts, and watch the first week or two of operation before you leave a system unattended.

> [!CAUTION]
> A 12 V battery can deliver hundreds of amps into a short circuit, enough to melt wire and start a fire. Fit the fuse ([section 5](#5-wire-it)) before anything else is connected, and keep the battery terminals covered.

## How it fits together

The target and the receiver are hundreds of metres apart, so each one gets its **own** complete system. Both are built the same way:

```
 Solar panel ──MC4 cables──► Charge controller ◄── fuse ── 12 V LiFePO4 battery
                              │  PV in      BATT │
                              │                  │
                              └─ LOAD out (low-voltage disconnect)
                                     │
                                12 V → 5 V USB converter
                                     │
                              USB cable ──► Heltec USB-C (target box or receiver box)
```

- The **panel** charges the battery during the day.
- The **charge controller** charges the battery correctly and stops it overcharging. Its **load output** switches the boards off before the battery is run flat, and back on once the sun has recharged it.
- The **battery** carries the boards through nights and cloudy days.
- The **USB converter** turns 12 V into the 5 V the Heltec board expects.

Both boards boot straight back up when power returns. Calibration and settings you saved with `save` are kept in flash, so a target that went dark over a cloudy week comes back ready to shoot. Shots already sent to the receiver's web app live in your phone's browser and aren't lost either.

## 1. Measure what your boards draw

Size everything from a measured figure, not a guess. Buy an inline USB-C power meter (the kind that shows volts, amps and accumulated mWh) and put it between the power source and the board:

1. **Target:** armed, OLED on, sitting on the bench with its antenna fitted. Leave it for an hour and read the energy used.
2. **Receiver:** with a phone connected to its Wi-Fi and the web app open, since that is the worst case. Leave it for an hour.
3. Multiply each hourly figure by 24 to get Wh per day.

If you can't measure yet, these planning figures are deliberately on the high side:

| Board | Estimated draw at 5 V | Per day |
| --- | --- | --- |
| Receiver (Wi-Fi always on) | about 100 mA (0.5 W) | about 12 Wh |
| Target (no Wi-Fi, but the CPU and radio never sleep) | 60–100 mA (0.3–0.5 W) | 7–12 Wh |

The firmware doesn't put either board to sleep between shots, so the draw is nearly constant day and night.

## 2. Size the system

Work it out for each board separately. The worked example uses 12 Wh/day, the worst case from the table.

**Daily energy from the battery**

```
daily Wh = board Wh / converter efficiency + controller self-consumption
         = 12 / 0.85 + (0.020 A × 12.8 V × 24 h)
         ≈ 14 + 6  =  about 20 Wh per day
```

The controller's own draw is easy to forget and, at this tiny load, it is a big share of the total. Check the self-consumption figure on your controller's datasheet: 20 mA is typical of the small MPPT units, and some PWM units draw less.

**Battery: days of autonomy**

Decide how many days with no sun the system must survive. Three days is a minimum. Five or more is better anywhere with grey winters.

```
battery Wh needed = daily Wh × days ÷ usable fraction
                  = 20 × 5 ÷ 0.8  =  125 Wh   →  12.8 V × 10 Ah or larger
```

A **12 V 12 Ah LiFePO4** battery (154 Wh) covers about six days at 20 Wh/day. A 6 Ah one covers about three, which is enough in a sunny climate.

**Panel: worst-month sun**

Size the panel for the darkest month you want to run in, not the yearly average. Look up your site's **peak sun hours** (kWh/m² per day) for that month with [NREL PVWatts](https://pvwatts.nrel.gov/) (US and worldwide) or the [Global Solar Atlas](https://globalsolaratlas.info/). Winter values of 1.5–3 hours are common in the northern US and Europe.

```
panel W to break even = daily Wh ÷ (peak sun hours × 0.75)
                      = 20 ÷ (2 × 0.75)  ≈  13 W
```

Breaking even isn't enough. After a cloudy spell the panel has to run the boards **and** refill the battery, so multiply by 2–3. In practice:

| Site | Panel per system |
| --- | --- |
| Sunny, or summer-only use | 20–30 W |
| Most of the US and Europe, all year | 30–50 W |
| Northern winters, or partial shade | 50 W or more, and a larger battery |

Small panels are cheap, so err on the large side. Panel size costs far less than a dead target.

## 3. Bill of materials

Per system. Build two for the target and the receiver.

| Item | Qty | Notes | Approx. cost |
| --- | --- | --- | --- |
| 12 V solar panel, 30–50 W | 1 | Mono-crystalline, with MC4 leads and a frame you can bolt to. Size it from [section 2](#2-size-the-system). | $35–70 |
| Solar charge controller, 10 A | 1 | Must have: a **LiFePO4** (or user-defined lithium) charge profile, a **load output with low-voltage disconnect**, and low self-consumption (under about 20 mA). MPPT is more efficient in winter light; PWM is cheaper and fine for small panels. Example: [Victron SmartSolar MPPT 75/10](https://www.victronenergy.com/media/pg/Manual_SmartSolar_MPPT_75-10_up_to_100-20/en/technical-specifications.html), which also has Bluetooth for checking battery state and daily history from your phone. | $25–80 |
| 12 V LiFePO4 battery, 6–12 Ah | 1 | Choose one whose BMS has **low-temperature charge protection** if the site ever freezes ([section 4](#4-cold-and-heat)). | $35–70 |
| 12 V → 5 V USB converter | 1 | Either a sealed "12 V to 5 V USB" step-down module with a USB-A socket, or a [Pololu D24V10F5](https://www.pololu.com/product/2831) (5 V 1 A, about 0.2 mA idle) wired to a USB-A socket. Avoid "smart" fast-charge converters and car-socket adapters, which can draw 10–20 mA doing nothing. | $8–15 |
| USB-A to USB-C cable | 1 | To the target box or the receiver's panel socket. Keep it under 2 m to limit voltage drop at 5 V. | $5 |
| Inline blade fuse holder and 5 A fuse | 1 | Waterproof type. On the battery's positive lead, as close to the terminal as you can. | $5 |
| MC4 extension cable, 14–16 AWG (1.5–2.5 mm²) | 1 pair | Long enough to put the panel where it gets sun and is out of the line of fire. | $10–20 |
| Wire, 18 AWG (0.75–1 mm²), red and black | a few m | Battery, load and converter connections. Use ferrules or crimp terminals into the controller's screw terminals. | $5 |
| IP65 enclosure | 1 | Large enough for the battery, controller and converter, with room for airflow around the controller. Grey or white, not black. | $20–35 |
| Cable glands (M16/PG9 for the solar cables, M12/PG7 for the USB) and an M12 ePTFE breather vent | 3 + 1 | Bottom face only, as in [Step 10](Step-10-Enclosure-and-Mounting#102-prepare-the-box). | $8 |
| Panel mount: post or pole, brackets, stainless bolts | 1 set | A tilt-adjustable bracket is worth having. Use security screws if theft is a risk. | $15–30 |
| Silica gel packs | 2 | Swap them when they change colour. | $3 |
| **Total per system** | | | **about $175–330** |

Tools: multimeter, wire strippers, crimper for ferrules or ring terminals, MC4 crimper and spanner (or buy ready-made MC4 leads), drill and step bit for the glands.

### Alternatives

- **AGM lead-acid battery instead of LiFePO4.** Cheaper and it can be charged below freezing, but it's heavier, should only be run down to about 50%, so you need twice the capacity (a 12 V 18–20 Ah AGM in place of 12 V 10 Ah LiFePO4), and a discharged lead-acid battery can freeze and split in hard frost. Set the controller to its AGM profile.
- **A power bank with a USB solar panel.** Not recommended for unattended use. Most banks can't charge and discharge at the same time reliably, many shut off at the boards' low current, and lithium banks cooking in a sealed box in summer sun are a fire risk.

## 4. Cold and heat

Lithium batteries must **not be charged below 0 °C (32 °F)**. Doing so plates lithium metal inside the cells and permanently damages them, even though they will happily *discharge* well below freezing. See Battery University's [BU-410: Charging at High and Low Temperatures](https://batteryuniversity.com/article/bu-410-charging-at-high-and-low-temperatures).

- Buy a LiFePO4 battery whose BMS blocks charging below about 0 °C. Self-heating batteries are available for very cold sites.
- If your controller has a low-temperature charge cut-off setting, turn it on as well. Victron controllers set this in the VictronConnect app.
- Heat is the other enemy. Keep the box out of direct sun: mounting it on the post **under the panel**, on the shaded side, works well. Use a light-coloured box and fit the breather vent.

## 5. Wire it

Read the manual for your charge controller first. The order of connections matters to most of them. Victron's free book [Wiring Unlimited](https://www.victronenergy.com/blog/2019/09/03/wiring-unlimited/) is a good general guide to fusing, wire size and voltage drop if any of this is new.

1. **Plan the box layout.** Battery at the bottom, strapped or bracketed so it can't move. Controller on the back wall with a few centimetres clear above and below for cooling. Converter beside it. Drill the glands and vent in the **bottom face only**.
2. **Fit the fuse holder** on the battery's positive lead, within about 15 cm of the terminal. Leave the fuse **out** for now.
3. **Battery to controller.** Connect the battery leads to the controller's BATT terminals, red to +, black to −. Check the polarity with a meter before you insert the fuse. Insert the fuse. The controller should power up and detect a 12 V system.
4. **Set the battery type.** Choose LiFePO4 (or AGM). On a controller with a user-defined profile, typical LiFePO4 values are 14.2–14.4 V absorption and 13.5 V float, but use your battery maker's figures if they differ.
5. **Set the load output.** Choose a low-voltage disconnect of about **12.0 V** and a reconnect of about **13.2 V** for LiFePO4 (about 11.8 V / 12.8 V for AGM). That leaves a reserve in the battery so it isn't damaged, and stops the boards cycling on and off at dusk.
6. **Load to converter.** Wire the controller's LOAD + and − to the converter's input. Before plugging in a board, measure the converter's USB output with a meter: it must read 4.9–5.2 V.
7. **Panel last.** Cover the panel or wait until dusk, plug the MC4 leads into the controller's PV terminals, then uncover it. The controller should show charging current.
8. **Disconnect in reverse:** panel first, then the load, then pull the fuse.

Then bench-test the whole system with a board plugged in for a day or two. With a Bluetooth controller, check the overnight battery voltage and the daily consumption against your sizing.

## 6. Install it at the range

### Target

The solar box takes the place of the power bank box on the **fixed post** from [Step 10, section 10.6](Step-10-Enclosure-and-Mounting#106-antenna-and-power-on-the-fixed-post), and every rule there still applies:

- **The battery box needs its own steel shield.** Put the post well to the side, behind the plate line, with steel between the box and every target face it can see. A hit on a lithium battery can start a fire.
- **Nothing on the swinging assembly.** Only the USB cable crosses to the target box, with a slack loop, exactly as the power bank's cable did.

The panel can't be shielded and still see the sun, so put it where rounds and fragments won't reach it: off to the side, out of the firing lanes and the backstop's impact area, and out of view of the face of any steel on the range. Use a long MC4 cable to get it there; 10 m of 14 AWG loses almost nothing at these currents. Bury the cable or run it in conduit if the range is mowed. A stray hit on a panel costs you a panel, so don't mount the battery box directly beneath it at the target end. Mount it on the shielded post instead.

### Receiver

A range-mounted receiver ([Step 10, section 10.8.2](Step-10-Enclosure-and-Mounting#1082-range-mounted-box)) stays as built, with no battery inside it. Plug the solar box's USB cable into its IP67 USB-C panel socket.

- The firing line is usually under a roof, so the panel goes on the roof edge or a pole beside the shelter where it isn't shaded, with the solar box below it in the shade.
- Keep the receiver's antenna 2–3 m up and its box where you can read the OLED. The solar box can be anywhere within reach of the USB cable.

### Aim the panel

- Face it **true south** in the northern hemisphere (true north in the southern).
- For year-round use, tilt it at your **latitude + 15°** from horizontal. That favours the low winter sun, when you need it most, and steeper panels also shed snow and dirt better.
- Check for shade across the whole day: a shadow over even part of a small panel cuts its output sharply.

## 7. Maintenance

- **Every visit:** check the battery voltage (or the controller's app) and that the boards are on. If the load has been disconnecting overnight, the panel or battery is too small for the season.
- **Monthly:** wipe the panel, clear snow and leaves, and swap the silica gel if it has changed colour.
- **Before winter:** check the battery's low-temperature charge protection is working, and tilt the panel steeper if your bracket allows.
- **Ignore `batt_mv`.** The target reports a battery voltage, but it reads the Heltec's own LiPo connector. On USB power from the solar box it means nothing. Use the charge controller's reading instead.

## Further reading

- [Victron Wiring Unlimited](https://www.victronenergy.com/blog/2019/09/03/wiring-unlimited/): free book on DC wiring, fusing, cable sizing and small solar systems.
- [NREL PVWatts](https://pvwatts.nrel.gov/) and the [Global Solar Atlas](https://globalsolaratlas.info/): sun hours for your site, month by month.
- [Battery University BU-410](https://batteryuniversity.com/article/bu-410-charging-at-high-and-low-temperatures): why lithium can't be charged in the cold.
- [Victron SmartSolar MPPT 75/10–100/20 manual](https://www.victronenergy.com/media/pg/Manual_SmartSolar_MPPT_75-10_up_to_100-20/en/technical-specifications.html): an example controller's specifications, including self-consumption and load output.
