# OpenGong wiki

OpenGong is an open-source electronic steel target. Five piezo sensors glued to the back of an AR500 plate time the shock wave from each impact, and an ESP32-S3 locates the hit to about 5 mm by time-difference-of-arrival multilateration. A LoRa radio sends each hit to a receiver at the firing line, which draws it on a web app on your phone.

> [!WARNING]
> **Work in progress.** OpenGong is incomplete and not yet fully built or tested. Designs, firmware and documentation may change, and parts of the system may not work as described. Build at your own risk.

## Start here

- **[Build Guide](Build-Guide)**: the whole build, start to finish, in ten steps. Begin with [Step 1: Parts and Tools](Step-1-Parts-and-Tools).
- **[Troubleshooting](Troubleshooting)**: symptoms and fixes for bring-up, calibration and the radio link.
- **[Accessories and Tips](Accessories-and-Tips)**: optional extras and how-tos, such as [etching an aiming target](Acid-Etch-an-Aiming-Target) onto the plate face.

## Get the project files

Several build steps need files from the [OpenGong repository](https://github.com/somekid6/OpenGong): the board files, the 3D-print models and the firmware. There are two ways to get them onto your computer.

**Option 1: download a ZIP (no install needed).** Go to the [repository](https://github.com/somekid6/OpenGong), click the green **Code** button, then **Download ZIP**. Unzip it somewhere easy to find, such as your Documents folder. You get a folder called `OpenGong-main`. To get updates later, download the ZIP again.

**Option 2: clone with Git (easier to keep up to date).** Git is a free tool that copies the repository to your computer and can pull in later changes with one command. Install it for your system, then follow [Clone the repository](#clone-the-repository) below.

<details>
<summary><b>Install Git on Windows</b></summary>

1. Go to [git-scm.com/download/win](https://git-scm.com/download/win). The download starts on its own; if it doesn't, click **Click here to download**.
2. Run the installer. It asks a lot of questions; the default answer is fine for every one, so keep clicking **Next**, then **Install**.
3. When it finishes, open the Start menu and search for **Git Bash**. This is the terminal window you will type the commands into.
4. Check it works by typing `git --version` and pressing Enter. You should see something like `git version 2.47.0`.

If you are comfortable with PowerShell, `winget install --id Git.Git -e` does the same install in one line. Close and reopen PowerShell afterwards so it can find `git`.

</details>

<details>
<summary><b>Install Git on macOS</b></summary>

1. Open **Terminal**: press <kbd>Cmd</kbd>+<kbd>Space</kbd>, type `Terminal` and press Enter.
2. Type `git --version` and press Enter.
3. If Git is not installed yet, a window pops up offering to install the **command line developer tools**. Click **Install**, accept the licence and wait a few minutes.
4. Run `git --version` again. You should see something like `git version 2.39.5`.

If you already use [Homebrew](https://brew.sh), `brew install git` works too.

</details>

<details>
<summary><b>Install Git on Linux</b></summary>

Many distributions already include Git. Open a terminal and type `git --version`. If you get a version number, skip ahead. Otherwise install it with your package manager:

- Debian / Ubuntu / Linux Mint: `sudo apt update && sudo apt install git`
- Fedora: `sudo dnf install git`
- Arch / Manjaro: `sudo pacman -S git`

Type your password when asked (nothing appears on screen as you type; that is normal), then run `git --version` again to check.

</details>

### Clone the repository

1. Open your terminal: **Git Bash** on Windows, **Terminal** on macOS or Linux.
2. Move into the folder you want the project in. For your Documents folder, type:
   ```
   cd ~/Documents
   ```
3. Copy the repository:
   ```
   git clone https://github.com/somekid6/OpenGong.git
   ```
   You will see a few lines of progress. When it finishes you have a folder called `OpenGong` inside Documents, holding everything in the repository.
4. To get the latest changes later, go into that folder and pull them:
   ```
   cd ~/Documents/OpenGong
   git pull
   ```

> [!TIP]
> Prefer clicking to typing? [GitHub Desktop](https://desktop.github.com/) (Windows and macOS) installs Git for you. Choose **File > Clone repository > URL**, paste `https://github.com/somekid6/OpenGong.git` and click **Clone**. Use **Fetch origin** and then **Pull origin** to update.

> [!NOTE]
> The guide calls the top-level folder `OpenGong`. If you downloaded the ZIP, yours is called `OpenGong-main`; everything inside it is the same.

## Reference documents in the main repository

The wiki is the step-by-step guide. The design reasoning, schematics and source files live in the [OpenGong repository](https://github.com/somekid6/OpenGong):

| Document | What it covers |
| --- | --- |
| [System design](https://github.com/somekid6/OpenGong/blob/main/docs/System-Design.md) | Architecture, accuracy budget, sensors, mounting, solver, calibration, radio link, ammunition and safety |
| [Wiring diagram](https://github.com/somekid6/OpenGong/blob/main/docs/Wiring-Diagram.md) | Per-channel circuit, shared bias and threshold, Heltec pin map |
| [Analog board](https://github.com/somekid6/OpenGong/blob/main/hardware/analog-board/README.md) | Gerbers, BOM, assembly and bring-up for the 5-channel front end, plus the KiCad project |
| [Placement jig](https://github.com/somekid6/OpenGong/blob/main/Placement%20Jig/README.md) | The OpenSCAD sensor and punch-guide jig |
| [Sensor covers](https://github.com/somekid6/OpenGong/blob/main/Sensor%20Cover/README.md) | The OpenSCAD cover pods and cable clips |
| [Firmware](https://github.com/somekid6/OpenGong/blob/main/firmware/README.md) | Target and receiver firmware, console commands, calibration, web app, radio link |

## Safety

Follow your plate maker's rating for the round you shoot. Never use steel-core or penetrator rounds. Keep all electronics and cables fully behind the plate under a steel shield. That shield only stops splash from your own plate, so keep the target clear of and out of line with other steel, or shield every side that faces nearby targets. [Step 10](Step-10-Range-Setup-and-First-Shots) has the plate-rating table and range setup rules.
