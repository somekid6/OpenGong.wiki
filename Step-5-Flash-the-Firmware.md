# Step 5: Flash the Firmware

Both Heltec boards run firmware from the [firmware](https://github.com/somekid6/OpenGong/tree/main/firmware) folder of the repository. The **target** build goes on the board that plugs into the analog board; the **receiver** build goes on the stock board at the firing line. This step needs only the two Heltec boards and their antennas, so you can do it before the analog board is assembled.

## 5.1 Install PlatformIO

Install [PlatformIO](https://platformio.org/install), either as the VS Code extension or with `pip install platformio`. Clone or download the repository.

If you don't have pip yet, it comes with Python:

<details>
<summary><b>Windows</b></summary>

1. Download Python 3 from [python.org](https://www.python.org/downloads/windows/), or run `winget install Python.Python.3.12`.
2. In the installer, tick **Add python.exe to PATH** before clicking Install. pip is included.
3. Open a new terminal and check it works: `py -m pip --version`
4. Install PlatformIO: `py -m pip install platformio`

</details>

<details>
<summary><b>macOS</b></summary>

1. Install Python 3 with [Homebrew](https://brew.sh) (`brew install python`) or the installer from [python.org](https://www.python.org/downloads/macos/). pip is included.
2. Check it works: `python3 -m pip --version`
3. Install PlatformIO: `python3 -m pip install platformio`

With Homebrew's Python, pip may refuse with an `externally-managed-environment` error. In that case use `brew install platformio` instead.

</details>

<details>
<summary><b>Linux</b></summary>

1. Install pip from your package manager:
   - Debian / Ubuntu: `sudo apt install python3-pip python3-venv`
   - Fedora: `sudo dnf install python3-pip`
   - Arch: `sudo pacman -S python-pip`
2. Check it works: `python3 -m pip --version`
3. Install PlatformIO: `python3 -m pip install --user platformio`

On newer distributions pip may refuse with an `externally-managed-environment` error. In that case install `pipx` from your package manager and run `pipx install platformio`. If `pio` isn't found afterwards, add `~/.local/bin` to your `PATH`.

</details>

The project uses Arduino-ESP32 3.x on the pioarduino platform because the capture code needs the ESP-IDF 5 MCPWM capture driver. PlatformIO fetches the platform and the two libraries (RadioLib and the ThingPulse SSD1306 driver) on the first build, so the first build takes a few minutes and needs an internet connection.

## 5.2 Settings to check before building

All of these have sensible defaults for a single system in the US. Change them only if they apply to you:

| Setting | Where | Default | Change it if |
| --- | --- | --- | --- |
| LoRa band `kLoraFreqMHz` | [lib/OpenGongProto/OpenGongProto.h](https://github.com/somekid6/OpenGong/blob/main/firmware/lib/OpenGongProto/OpenGongProto.h) | 915 | You are in the EU: set 868, and lower `kLoraPowerDbm` to 14 or less to meet the +14 dBm ERP limit |
| Network ID `OG_NET_ID` | [platformio.ini](https://github.com/somekid6/OpenGong/blob/main/firmware/platformio.ini) | 1 | Two OpenGong systems share a range: give each its own number |
| Wi-Fi name and password `OG_WIFI_SSID` / `OG_WIFI_PASS` | platformio.ini, receiver section | OpenGong / opengong | Two systems share a range, or you want your own name. The password needs 8 or more characters. |
| Battery enable `kVbatCtrlOn` | [src/target/board.h](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/board.h) | LOW | Your board is a Heltec V3.2: set `HIGH`. Only affects the battery reading, which is meaningless on a USB power bank anyway. |

Both boards must use the same LoRa settings, so if you change the band or network ID, reflash both.

## 5.3 Build and flash

**Attach each board's antenna before powering it.**

From the `firmware` folder:

```
pio run -e target   -t upload     # with the target board plugged in over USB
pio run -e receiver -t upload     # with the receiver board plugged in over USB
pio device monitor                # serial console, 115200 baud
```

Label the boards once they are flashed. They look identical.

If the upload can't find the port, hold the board's **PRG** button while plugging in USB, or check that the USB cable carries data and not just power.

## 5.4 Check the boards talk to each other

With both boards powered and a few metres apart:

1. Open the serial monitor on the **target** and type `show`. It prints the current configuration: the five sensor positions, wave speed, plate thickness and so on. The defaults match the 120 mm jig ring.
2. Type `sim P1 150`. That injects a synthetic hit at punch guide P1 (0, +60 mm) with 150 ns of timing noise. The target solves it, prints a JSON `shot` line flagged `sim`, shows it on its OLED and sends it over LoRa.
3. The **receiver** should show the hit on its OLED and, if its serial monitor is open, print a `shot` line with about x 0, y +60, plus the `rssi` and `snr` at which it heard the target.

If the receiver hears nothing, see [Troubleshooting](Troubleshooting#receiver-hears-nothing).

## 5.5 Try the web app

1. On a phone or laptop, join the Wi-Fi network **OpenGong** (password `opengong`). The receiver's OLED also shows the name and address until the first shot arrives.
2. Open **http://192.168.4.1/**. Any address typed while on that network lands on the app.
3. Send another `sim P1` from the target's serial monitor. The hit should appear on the page, drawn dashed because it is synthetic.

You can also type target commands into the **receiver's** serial monitor. Anything that doesn't start with `rx ` is relayed to the target over LoRa, and the reply comes back the same way. That is how you will calibrate from the firing line later.

## 5.6 The commands you will use most

| Command | Effect |
| --- | --- |
| `help`, `show`, `stats` | Command list, current configuration, trigger and link counters |
| `set s <ch> <x> <y>` | Sensor position in mm |
| `set h <mm>` | Plate thickness |
| `set v <m/s>` | Wave speed (normally set by calibration) |
| `set hold <ms>` | Hold-off after each shot (default 250) |
| `set minch <n>` | Channels needed for a shot (default 4) |
| `save`, `load`, `defaults`, `reboot` | Flash storage. Changes are live at once but are lost on reboot unless saved. |
| `sim <pt> [noise_ns]` | Synthetic hit at a point or guide name |
| `check <pt>` / `check off` | Report each shot's error from a known point |
| `cal ...` | Calibration ([Step 8](Step-8-Calibrate)) |
| `rx clear`, `rx stats`, `rx help` | Receiver-only commands |

The full list is in the [firmware README](https://github.com/somekid6/OpenGong/blob/main/firmware/README.md#commands).

## Next

[Step 6: Glue and Wire the Sensors](Step-6-Glue-and-Wire-the-Sensors).
