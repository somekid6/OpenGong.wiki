Set the target up at the range, prove the radio link before anyone shoots, then fire the first group and compare the reported hits to the marks on the plate.

> [!WARNING]
> Read section 11.1 before shooting. The plate maker's rating takes precedence over anything in this guide. OpenGong's conclusions about ammunition follow from the design and have not yet been checked with live fire.

## 11.1 Ammunition and plate rating

The system works with any single-projectile round the plate is rated for. It times the stress wave an impact sends through the steel, and that works the same way for every cartridge. The calibration taps come from a hand centre punch, which hits far softer than any bullet, so if the taps register on every channel, bullets will too.

Commonly cited starting points, which vary between makers:

| Round | Plate (AR500) | Minimum distance |
| --- | --- | --- |
| .22 LR and other rimfire | 1/4 in or thicker | 25 yd |
| Handgun: 9 mm, .40, .45 ACP | 3/8 in | 15 yd |
| Magnum handgun: .357, .44 Mag | 3/8 in | 25 yd |
| 5.56/.223 (M193-type) | 3/8 in | 100 yd |
| .308/7.62×51, .30-06 | 1/2 in | 100 yd |
| Magnum rifle: .300 Win Mag and similar | 1/2 in AR500 or AR550 | 200 yd |
| Shotgun slugs | Per the maker; many rate 3/8–1/2 in | Per the maker |
| .50 BMG and larger | Specialist plate; beyond this design | |

Rules that apply to every round:

- **No steel-core or penetrator ammunition** such as M855, M855A1 or steel-core 7.62×39. It craters or holes the plate and ricochets.
- **Respect the velocity limit.** Most makers rate AR500 for impact velocities below about 3,000 ft/s. The minimum distances exist mainly to let fast rounds slow down.
- **Retire a cratered or dimpled plate.** A crater sends splash back toward the shooter and changes how waves travel through the plate.

Rounds that don't work: **buckshot and birdshot**, because many pellets arrive within microseconds of each other and different sensors trigger on different pellets. Also **two hits within one hold-off** (250 ms by default), from two shooters on one plate or automatic fire; only the first is recorded.

## 11.2 Hang the plate

- **Angle:** face tilted 15–20° downward, to send splash into the ground. Coordinates are in the plate's own plane, so tilt doesn't affect them.
- **Hanging:** chains or straps. Rubber-isolated hangers shorten the ringing and allow a faster re-arm.
- **Shield:** the box, cables and mast base fully behind the plate under the steel shield from [Step 10](Step-10-Enclosure-and-Mounting#107-steel-shield).
- **Other targets nearby:** the shield only covers splash from this plate. Splash from steel beside or in front of yours can come in from the side or front and hit the box, cables or sensors. Hang the OpenGong plate well clear of other steel and out of line with it. If it has to share a line with other targets, extend the shield to cover every side that faces them.
- **Antenna:** on its mast, vertical, with no steel between it and the firing line.
- **Receiver:** on the bench or a pole at the firing line, antenna vertical and parallel to the target's.

## 11.3 Signal range test

Do this before live fire, every time you set up at a new site or distance. Nobody needs to be near the plate, and the target simulates the shots itself.

**From the web app:** open **Signal range test**, pick 5, 10 or 20 shots and press **Run signal range test**. It sends `sim P0` to the target that many times, collects each synthetic shot's RSSI and SNR at the receiver, reads the target's sent, acked and failed counts before and after, and marks each result against the limits below.

![The signal range test result on a phone: 10 of 10 received, no failures, all marked healthy](images/webapp-phone-signal-range-test.png)

**From the serial monitor:** at the receiver, type `sim P0` a few times. Each `shot` line includes `rssi` and `snr`. Then `stats` on the target shows sent, acked and failed counts.

| Check | Healthy link at SF8 |
| --- | --- |
| SNR | 0 dB or better, which is at least 10 dB above the −10 dB decode limit |
| Failed shots | None |
| RSSI | Above about −115 dBm |

Repeat with people standing in their usual positions. If the margin is thin:

1. **First, raise the antennas.** Doubling the height of one antenna gains about 6 dB; doubling both gains about 12 dB.
2. Then move to SF9 in [OpenGongProto.h](https://github.com/somekid6/OpenGong/blob/main/firmware/lib/OpenGongProto/OpenGongProto.h), or raise the transmit power with `-DOG_LORA_POWER_DBM` in [platformio.ini](https://github.com/somekid6/OpenGong/blob/main/firmware/platformio.ini) (US only: the EU limit is +14 dBm, the default there), and reflash **both** boards.

The design range is 500 m with about 40 dB of margin over open ground; 1 km is a realistic planning figure. Brush and trees cost 10–20 dB, people and vehicles 5–10 dB, and steel in the path 20 dB or more.

## 11.4 Set up the web app for the plate

![The web app on a phone: a round plate with a 1 MOA grid, hits and group statistics](images/webapp-phone-round.png)

1. Join the receiver's Wi-Fi (**OpenGong** / `opengong`) and open http://192.168.4.1/.
2. **Target setup:** round or rectangular, size in inches or mm, bullet diameter. If the sensor ring isn't centred on the plate, enter the aim point's offset from the plate centre.
3. **Distance** to the target, and a **grid**: off, ½ MOA, 1 MOA or 0.1 mil. Squares draw at the true size for that distance, centred on the aim point.
4. **Clear shots** to start a fresh group. It also clears the receiver's OLED and every other connected browser.

Up to 4 devices can join. Wi-Fi range from the Heltec's small antenna is roughly 10–30 m, so keep the receiver near the bench. While on the OpenGong network, the phone has no internet. Shots are stored in each browser, up to 500, and survive reloads and receiver reboots.

## 11.5 First shots

1. Make sure `check off` was run after calibration, so shots are solved with the full plate thickness.
2. Paint the plate face so each hit leaves a clear mark.
3. Fire a few rounds, one at a time, at the centre of the ring. Each should appear in the app within about a second, numbered, with the newest in red.
4. Fire a few near the edge of the ring. These should come through without a `high_resid` flag. If they are flagged, the far sensors are missing the weak fast wave; see [Troubleshooting](Troubleshooting#shots-near-the-ring-edge-are-flagged-high_resid).
5. **Live-fire check:** go forward when the range is cold, measure each splash mark's centre from the ring centre with a ruler, and compare with the reported x, y. Within about 5 mm is the design target; 1–3 mm is typical in simulation.
6. Check for doubled shots. If one hit reports twice, the plate is still ringing when the capture re-arms: raise the hold-off with `set hold 400` or `500`, then `save`. Full-power and magnum rifle are the likeliest to need it. The hold-off limits the rate of fire the system can record: 4 hits per second at 250 ms, 2 at 500 ms.
7. At the end of the session, check the paint marks on the pods. A pod that has moved needs its magnet screws checked and its rubber faces cleaned, and that sensor's residuals watched for drift.

## 11.6 Reading the shot flags

| Flag | Meaning |
| --- | --- |
| `missing_ch` | Not every channel fired; the shot was solved with the rest |
| `high_resid` | Residual above `rlim`; likely a bad trigger, so treat the position as suspect |
| `dropped_ch` | The solver discarded one bad channel |
| `outside_ring` | Hit is outside the sensor ring, so accuracy is reduced |
| `no_fix` | The solver failed |
| `cal` | Calibration tap |
| `sim` | Synthetic shot |
| `check` | Calibration check tap; left out of the group |

Flagged shots get an amber ring and a note in the app. `sim` shots draw dashed; `cal`, `check` and `no_fix` are listed but not plotted. For `missing_ch` and `dropped_ch` the note names the sensor, for example "missed S3". An occasional one is normal, but if the same sensor keeps showing up, the app's **Sensor health** panel warns you to check its bond.

**Impact heard but not placed.** If fewer than `minch` sensors (default 4) fire, the target can't place the hit, so no shot appears on the plot. Instead the app shows a banner such as "Impact heard but not placed (14:02:11). Only 3 of 5 sensors picked it up (4 needed to place a shot); S3, S5 didn't fire." The receiver's screen shows "not placed" for 5 s. Tap **OK** to dismiss the banner. A hit near the plate edge, fragments striking the stand or shots on nearby steel can cause one now and then. If it keeps happening on hits that should count, see [Troubleshooting](Troubleshooting#the-app-says-impact-heard-but-not-placed). Several in quick succession show as one banner, for example "3 impacts heard but not placed".

## 11.7 Between sessions

- Recalibrate when a held-out check drifts, after re-gluing a sensor, and for every new plate.
- Inspect the plate for cratering. Damage changes how waves travel locally.
- Keep the desiccant fresh and check the box for condensation.
- If a pod is found off the plate, inspect that sensor's leads and potting before shooting again.
- Range-mounted receiver: take the power bank home, cap the USB socket, and check its desiccant and lid seal too.

That completes the build. [Troubleshooting](Troubleshooting) covers what to do when something doesn't behave.
