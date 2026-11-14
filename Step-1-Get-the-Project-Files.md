Several build steps need files from the [OpenGong repository](https://github.com/somekid6/OpenGong): the board files ([Step 3](Step-3-Order-the-Analog-Board)), the 3D-print models ([Step 4](Step-4-Print-the-Jig-and-Covers)) and the firmware ([Step 6](Step-6-Flash-the-Firmware)). Get a copy onto your computer before you start. There are two ways:

- **Download a ZIP** (Option 1). Nothing to install. To get updates later, you download it again.
- **Clone with Git** (Option 2). A one-time install, after which one command pulls in any later changes.

Either works. If you are unsure, download the ZIP.

<details>
<summary><b>Option 1: Download a ZIP</b></summary>

1. Go to the [OpenGong repository](https://github.com/somekid6/OpenGong).
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip it somewhere easy to find, such as your Documents folder. You get a folder called `OpenGong-main`.

To get updates later, download the ZIP again.

</details>

<details>
<summary><b>Option 2: Clone with Git</b></summary>

### Install Git

Git is a free tool that copies the repository to your computer and can pull in later changes with one command.

<details>
<summary>Install Git on Windows</summary>

1. Go to [git-scm.com/download/win](https://git-scm.com/download/win). The download starts on its own; if it doesn't, click **Click here to download**.
2. Run the installer. It asks a lot of questions; the default answer is fine for every one, so keep clicking **Next**, then **Install**.
3. When it finishes, open a new PowerShell window (see [Open a Terminal](Open-a-Terminal)). A window that was already open before the install won't find `git`, so close it and open a new one.
4. Check it works by typing `git --version` and pressing Enter. You should see something like `git version 2.47.0`.

If you are comfortable with PowerShell, `winget install --id Git.Git -e` does the same install in one line. The installer also adds a **Git Bash** terminal to the Start menu. You can use it instead of PowerShell if you prefer, but you don't need it.

</details>

<details>
<summary>Install Git on macOS</summary>

1. Open **Terminal**: press <kbd>Cmd</kbd>+<kbd>Space</kbd>, type `Terminal` and press Enter.
2. Type `git --version` and press Enter.
3. If Git is not installed yet, a window pops up offering to install the **command line developer tools**. Click **Install**, accept the licence and wait a few minutes.
4. Run `git --version` again. You should see something like `git version 2.39.5`.

If you already use [Homebrew](https://brew.sh), `brew install git` works too.

</details>

<details>
<summary>Install Git on Linux</summary>

Many distributions already include Git. [Open a terminal](Open-a-Terminal) and type `git --version`. If you get a version number, skip ahead. Otherwise install it with your package manager:

- Debian / Ubuntu / Linux Mint: `sudo apt update && sudo apt install git`
- Fedora: `sudo dnf install git`
- Arch / Manjaro: `sudo pacman -S git`

Type your password when asked (nothing appears on screen as you type; that is normal), then run `git --version` again to check.

</details>

### Clone the repository

1. Open your terminal: **PowerShell** on Windows, **Terminal** on macOS or Linux (see [Open a Terminal](Open-a-Terminal) if you haven't used one before). Any folder will do.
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

</details>

> [!NOTE]
> The guide calls the top-level folder `OpenGong`. If you downloaded the ZIP, yours is called `OpenGong-main`; everything inside it is the same.

## Next

[Step 2: Parts and Tools](Step-2-Parts-and-Tools).
