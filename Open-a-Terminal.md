A terminal is a text window where you type commands. Several steps in the [Build Guide](Build-Guide) use one, mostly to download the project and to flash and talk to the boards. Most of those commands have to be run from inside a particular folder, usually the `firmware` folder of the repository.

## Open a terminal in a folder

- **Windows:** open the folder in File Explorer, click in the address bar at the top, type `powershell` and press Enter. A PowerShell window opens already in that folder.
- **macOS:** open Terminal (in Applications > Utilities, or press <kbd>Cmd</kbd>+<kbd>Space</kbd>, type `Terminal` and press Enter), type `cd ` with a space after it, drag the folder from Finder into the Terminal window, and press Enter.
- **Linux:** in most file managers, right-click inside the folder and choose **Open in Terminal**.

If a step says any folder will do, you can skip moving into a folder: on Windows open PowerShell from the Start menu, and on macOS or Linux just open Terminal.

## Check where you are

Type `dir` (Windows) or `ls` (macOS / Linux) and press Enter. It lists the files in the current folder. For example, in the `firmware` folder you should see `platformio.ini` in the list.

## Change folder

If the terminal is already open but in the wrong folder, use `cd` (change directory). It works the same way on Windows, macOS and Linux.

- **Go into a folder:** type `cd` followed by a space and the folder name, then press Enter. For example, from the top of the repository, `cd firmware` moves into the `firmware` folder. This only works for a folder that sits directly inside the one you are in now: the terminal does not search your computer for a folder with that name. If you get an error such as "cannot find path" or "no such file or directory", [check where you are](#check-where-you-are), or use the full path described below.
- **Go up one level:** `cd ..` moves to the folder that contains the current one.
- **Go straight to a folder:** give the full path, for example `cd C:\Users\you\Documents\OpenGong\firmware` on Windows or `cd ~/Documents/OpenGong/firmware` on macOS / Linux.
- **Names with spaces:** put the path in quotes, for example `cd "My Projects/OpenGong"`.
- **Let the terminal type it for you:** type the first few letters of a folder name and press <kbd>Tab</kbd> to complete it. You can also type `cd ` with a space and drag the folder from your file manager into the terminal window to paste its path.

After changing folder, [check where you are](#check-where-you-are) to confirm you ended up in the right place.

## Tips

- **Open a new terminal after installing something.** A program you just installed (such as Git or PlatformIO) only shows up in terminal windows opened after the install finished. If a command is "not recognised" or "not found" and you know the install finished, close the terminal and open a new one.
- **Stopping a command.** Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop a command that keeps running, such as the serial monitor.
- **More than one at a time.** You can have several terminal windows open at once, for example one serial monitor per board.
