Both Heltec boards run firmware from the [firmware](https://github.com/somekid6/OpenGong/tree/main/firmware) folder of the repository. The **target** build goes on the board that plugs into the analog board; the **receiver** build goes on the stock board at the firing line. This step needs only the two Heltec boards and their antennas, so you can do it before the analog board is assembled.

## 6.1 Install PlatformIO

Install [PlatformIO](https://platformio.org/install), either as the VS Code extension or with `pip install platformio`. You need a copy of the repository on your computer; if you don't have one yet, see [Step 1: Get the Project Files](Step-1-Get-the-Project-Files).

Several steps on this page type commands into a terminal. If you haven't used one before, see [Open a Terminal](Open-a-Terminal).

<details>
<summary><b>Step by step: the VS Code extension (no command line needed)</b></summary>

If you would rather click buttons than type commands, use the extension and skip the Python install below.

1. Install [VS Code](https://code.visualstudio.com/).
2. Open it, click the **Extensions** icon on the left bar (four squares), search for **PlatformIO IDE** and click **Install**. It takes a few minutes and asks you to restart VS Code when done.
3. Choose **File > Open Folder** and pick the `firmware` folder inside the repository (not the top-level `OpenGong` folder). PlatformIO recognises the project from its `platformio.ini` file.

Step 6.3 explains which buttons to click to build and flash.

</details>

If you want the command line version and don't have pip yet, it comes with Python:

<details>
<summary><b>Windows</b></summary>

1. Download Python 3 from [python.org](https://www.python.org/downloads/windows/), or run `winget install Python.Python.3.12`.
2. In the installer, tick **Add python.exe to PATH** before clicking Install. pip is included.
3. Open a new terminal (any folder will do; see [Open a Terminal](Open-a-Terminal)) and check it works: `py -m pip --version`
4. Install PlatformIO: `py -m pip install platformio`

</details>

<details>
<summary><b>macOS</b></summary>

1. Install Python 3 with [Homebrew](https://brew.sh) (`brew install python`) or the installer from [python.org](https://www.python.org/downloads/macos/). pip is included.
2. Open a new terminal (any folder will do; see [Open a Terminal](Open-a-Terminal)) and check it works: `python3 -m pip --version`
3. Install PlatformIO: `python3 -m pip install platformio`

With Homebrew's Python, pip may refuse with an `externally-managed-environment` error. In that case use `brew install platformio` instead.

</details>

<details>
<summary><b>Linux</b></summary>

1. Install pip from your package manager:
   - Debian / Ubuntu: `sudo apt install python3-pip python3-venv`
   - Fedora: `sudo dnf install python3-pip`
   - Arch: `sudo pacman -S python-pip`
2. Open a new terminal (any folder will do; see [Open a Terminal](Open-a-Terminal)) and check it works: `python3 -m pip --version`
3. Install PlatformIO: `python3 -m pip install --user platformio`

On newer distributions pip may refuse with an `externally-managed-environment` error. In that case install `pipx` from your package manager and run `pipx install platformio`. If `pio` isn't found afterwards, add `~/.local/bin` to your `PATH`.

</details>

The project uses Arduino-ESP32 3.x on the pioarduino platform because the capture code needs the ESP-IDF 5 MCPWM capture driver. PlatformIO fetches the platform and the two libraries (RadioLib and the ThingPulse SSD1306 driver) on the first build, so the first build takes a few minutes and needs an internet connection.

## 6.2 Settings to check before building

All of these have sensible defaults for a single system in the US. Change them only if they apply to you:

| Setting | Where | Default | Change it if |
| --- | --- | --- | --- |
| LoRa band `OG_BAND` | [platformio.ini](https://github.com/somekid6/OpenGong/blob/main/firmware/platformio.ini) | 915 | You are in the EU: set 868. This also lowers the power to +14 dBm to meet the 25 mW ERP limit. |
| Network ID `OG_NET_ID` | [platformio.ini](https://github.com/somekid6/OpenGong/blob/main/firmware/platformio.ini) | 1 | Two OpenGong systems share a range: give each its own number |
| Wi-Fi name and password `OG_WIFI_SSID` / `OG_WIFI_PASS` | platformio.ini, receiver section | OpenGong / opengong | Two systems share a range, or you want your own name. The password needs 8 or more characters. |
| Battery enable `kVbatCtrlOn` | [src/target/board.h](https://github.com/somekid6/OpenGong/blob/main/firmware/src/target/board.h) | LOW | Your board is a Heltec V3.2: set `HIGH`. Only affects the battery reading, which is meaningless on a USB power bank anyway. |

Both boards must use the same LoRa settings, so if you change the band or network ID, reflash both.

<details>
<summary><b>Step by step: change a setting</b></summary>

1. Open the file named in the **Where** column in a plain text editor (VS Code, Notepad, TextEdit in plain-text mode). Don't use Word, which adds formatting the compiler can't read. The paths are relative to the `firmware` folder.
2. Find the setting by its name. In VS Code or Notepad, **Ctrl+F** (**Cmd+F** on a Mac) searches the file.
3. Change only the value, and keep everything around it exactly as it was. For example, to set network ID 2 in `platformio.ini`, change

   ```
   -DOG_NET_ID=1
   ```

   to

   ```
   -DOG_NET_ID=2
   ```

   For the Wi-Fi name, keep the quotes: `'-DOG_WIFI_SSID="MyGong"'`
4. Save the file. The change takes effect the next time you build and flash in step 6.3.

</details>

## 6.3 Build and flash

**Attach each board's antenna before powering it.** Snap the U.FL end of its pigtail into the Heltec's small antenna socket (press straight down until it clicks), then screw the dipole onto the pigtail's SMA end. The stock spring antenna also plugs into that socket and is fine for flashing on the bench if your pigtails haven't arrived yet.

Open a terminal in the `firmware` folder (see [Open a Terminal](Open-a-Terminal)) and type `dir` (Windows) or `ls` (macOS / Linux). You should see `platformio.ini` in the list. Then run:

```
pio run -e target   -t upload     # with the target board plugged in over USB
pio run -e receiver -t upload     # with the receiver board plugged in over USB
pio device monitor                # serial console, 115200 baud
```

Label the boards once they are flashed. They look identical.

If the upload can't find the port, hold the board's **PRG** button while plugging in USB, or check that the USB cable carries data and not just power.

If you have both boards plugged in, PlatformIO can't tell them apart and may flash the wrong one. Run `pio device list` to find each board's port (unplug one and see which entry disappears), then add it to the command, for example `pio run -e target -t upload --upload-port COM5` (Windows) or `--upload-port /dev/ttyUSB0` (Linux).

<details>
<summary><b>Step by step: flash both boards from the command line</b></summary>

1. Attach the antenna to the first board (pigtail into the U.FL socket, dipole onto the pigtail).
2. Plug that board into the computer with a USB-C cable. Only one board should be plugged in at a time, so the upload can't go to the wrong one.
3. Type `pio run -e target -t upload` and press Enter.
4. Wait. The first build downloads the tools and takes a few minutes; later builds take well under a minute. A line reading **SUCCESS** in green at the end means the board is flashed. If you see **FAILED**, scroll up to the first red error and check the tips below.
5. Unplug the board and put a label on it saying **TARGET**.
6. Attach the antenna to the second board, plug it in, type `pio run -e receiver -t upload` and press Enter.
7. When it says **SUCCESS**, unplug it and label it **RECEIVER**.

</details>

<details>
<summary><b>Step by step: flash both boards from the VS Code extension</b></summary>

1. With the `firmware` folder open in VS Code, click the **PlatformIO** icon (an ant's head) on the left bar.
2. Under **Project Tasks**, you will see two groups: **target** and **receiver**.
3. Attach the antenna to the first board (pigtail into the U.FL socket, dipole onto the pigtail) and plug it in over USB.
4. Expand **target** > **General** and click **Upload**. A terminal panel opens at the bottom and shows the progress. Wait for **SUCCESS**.
5. Unplug the board and label it **TARGET**.
6. Antenna on the second board, plug it in, then click **receiver** > **General** > **Upload**. Wait for **SUCCESS**.
7. Unplug it and label it **RECEIVER**.

Don't use the tick and arrow buttons on the blue bar at the bottom of the window. They act on both boards at once, so the upload arrow would flash both builds onto whichever board is plugged in, one after the other.

</details>

<details>
<summary><b>If the upload fails</b></summary>

- **`pio` is not recognised / command not found:** close the terminal and [open a new one](Open-a-Terminal), since the install only shows up in new windows. On Windows, try `py -m platformio` in place of `pio`. On macOS or Linux, try `python3 -m platformio`.
- **No serial port found, or the board doesn't appear:**
  - Try another USB cable. Many cables that come with chargers carry power only.
  - Try another USB port, plugging directly into the computer rather than through a hub.
  - On Windows, the board may need the [Silicon Labs CP210x driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers). Install it and plug the board in again.
  - On Linux, if you get "permission denied" on the port, add yourself to the `dialout` group (`sudo usermod -aG dialout $USER`; `uucp` on Arch), then log out and back in.
- **"Failed to connect" or the upload stalls at "Connecting...":** unplug the board, hold down its **PRG** button, plug it back in while still holding it, release, and run the upload again.
- **Errors during the first build about downloads:** check your internet connection and run the same command again. PlatformIO picks up where it left off.

</details>

## 6.4 Check the boards talk to each other

With both boards powered and a few metres apart:

<details>
<summary><b>Step by step: use the serial monitor</b></summary>

The serial monitor is a text window where you type commands to a board and read its replies. You will use it here and again during calibration.

1. Plug the board you want to talk to into the computer over USB. Power the other board from a USB power bank or a second USB port.
2. In a terminal in the `firmware` folder (see [Open a Terminal](Open-a-Terminal)), type `pio device monitor --echo` and press Enter. (In the VS Code extension, click **target** > **General** > **Monitor** instead. That monitor doesn't show what you type, but the commands still work.)
3. The window shows `Terminal on COM5` or similar, then sits waiting. Lines the board prints appear here as they happen.
4. Type a command, such as `show`, and press **Enter**. The board's reply appears below it. `--echo` makes the letters you type show up as you type them; without it you are typing blind, though the command still works.
5. To close the monitor, press **Ctrl+C**. Close it before flashing again, because the upload can't use the port while the monitor has it open.

If both boards are plugged into the same computer, `pio device monitor` asks which port to use, or picks the first one. Run `pio device list` to see which port is which (unplug one board and see which entry disappears), then open each in its own [terminal window](Open-a-Terminal) with `pio device monitor --echo -p COM5`, replacing `COM5` with the right port (`/dev/ttyUSB0` or `/dev/cu.usbserial-...` on Linux or macOS).

If you only see garbled characters, the speed is wrong. `pio device monitor` run from the `firmware` folder picks up 115200 from `platformio.ini` automatically; other serial programs, such as the Arduino IDE's Serial Monitor, need 115200 set by hand.

</details>

1. Open the serial monitor on the **target** and type `show`. It prints the current configuration: the five sensor positions, wave speed, plate thickness and so on. The defaults match the 120 mm jig ring.
2. Type `sim P1 150`. That injects a synthetic hit at punch guide P1 (0, +60 mm) with 150 ns of timing noise. The target solves it, prints a JSON `shot` line flagged `sim`, shows it on its OLED and sends it over LoRa.
3. The **receiver** should show the hit on its OLED and, if its serial monitor is open, print a `shot` line with about x 0, y +60, plus the `rssi` and `snr` at which it heard the target.

If the receiver hears nothing, see [Troubleshooting](Troubleshooting#receiver-hears-nothing).

## 6.5 Try the web app

1. On a phone or laptop, join the Wi-Fi network **OpenGong** (password `opengong`). The receiver's OLED also shows the name and address until the first shot arrives.
2. Open **http://192.168.4.1/**. Any address typed while on that network lands on the app.
3. Send another `sim P1` from the target's serial monitor. The hit should appear on the page, drawn dashed because it is synthetic.

You can also type target commands into the **receiver's** serial monitor. Anything that doesn't start with `rx ` is relayed to the target over LoRa, and the reply comes back the same way. That is how you will calibrate from the firing line later.

## 6.6 The commands you will use most

| Command | Effect |
| --- | --- |
| `help`, `show`, `stats` | Command list, current configuration, trigger and link counters |
| `set s <ch> <x> <y>` | Sensor position in mm |
| `set h <mm>` | Plate thickness |
| `set v <m/s>` | Wave speed (normally set by calibration) |
| `set hold <ms>` | Hold-off after each shot (default 250) |
| `set minch <n>` | Channels needed for a shot (default 4) |
| `save`, `load`, `defaults`, `reboot` | Flash storage. Changes are live at once but are lost on reboot unless saved. |
| `export` | Print every setting as a `set` command: a backup you can paste back in |
| `sim <pt> [noise_ns]` | Synthetic hit at a point or guide name |
| `check <pt>` / `check off` | Report each shot's error from a known point |
| `cal ...` | Calibration ([Step 9](Step-9-Calibrate)) |
| `rx clear`, `rx stats`, `rx help` | Receiver-only commands |

<details>
<summary><b>Example: change a setting and keep it</b></summary>

Settings changed with `set` work straight away but are forgotten when the board loses power, unless you `save` them. To change the plate thickness to 12.7 mm (1/2 in):

1. Open the serial monitor on the target, or on the receiver to send it over LoRa.
2. Type `set h 12.7` and press Enter.
3. Type `show` and press Enter, and check the thickness now reads 12.7.
4. Type `save` and press Enter.

If you get into a muddle, `load` goes back to the last saved settings and `defaults` goes back to the factory settings (followed by `save` to keep them).

</details>

<details>
<summary><b>Updating the firmware later</b></summary>

Saved settings and calibration survive a firmware update, so you don't need to calibrate again. To be safe, back them up first:

1. Open the target's serial monitor, type `export` and press Enter.
2. Copy the lines it prints into a text file and keep it.
3. Flash the new firmware as in 6.3.

If the target ever starts without saved settings, its OLED shows **NOT CALIBRATED - save** and the web app flags it. Paste your saved lines into the serial monitor one at a time, then type `save`.

</details>

The full list is in the [firmware README](https://github.com/somekid6/OpenGong/blob/main/firmware/README.md#commands).

## Next

[Step 7: Glue and Wire the Sensors](Step-7-Glue-and-Wire-the-Sensors).
