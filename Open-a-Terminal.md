A terminal is a text window where you type commands. Several steps in the [Build Guide](Build-Guide) use one, mostly to download the project and to flash and talk to the boards. Most of those commands have to be run from inside a particular folder, usually the `firmware` folder of the repository.

## Open a terminal in a folder

- **Windows:** open the folder in File Explorer, click in the address bar at the top, type `powershell` and press Enter. A PowerShell window opens already in that folder.
- **macOS:** open Terminal (in Applications > Utilities, or press <kbd>Cmd</kbd>+<kbd>Space</kbd>, type `Terminal` and press Enter), type `cd ` with a space after it, drag the folder from Finder into the Terminal window, and press Enter.
- **Linux:** in most file managers, right-click inside the folder and choose **Open in Terminal**.

If a step says any folder will do, you can skip moving into a folder: on Windows open PowerShell from the Start menu, and on macOS or Linux just open Terminal.

## Check where you are

Type `dir` (Windows) or `ls` (macOS / Linux) and press Enter. It lists the files in the current folder. For example, in the `firmware` folder you should see `platformio.ini` in the list.

## Tips

- **Open a new terminal after installing something.** A program you just installed (such as Git or PlatformIO) only shows up in terminal windows opened after the install finished. If a command is "not recognised" or "not found" and you know the install finished, close the terminal and open a new one.
- **Stopping a command.** Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop a command that keeps running, such as the serial monitor.
- **More than one at a time.** You can have several terminal windows open at once, for example one serial monitor per board.
