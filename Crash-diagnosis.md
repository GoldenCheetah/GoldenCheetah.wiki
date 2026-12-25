Before you start, please make sure GoldenCheetah was installed following the official [installation guidelines](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-GENERAL#how-do-i-install-the-binary-distribution-on-my-system). Packages from third-party app stores are often outdated and can cause their own crashes.

Choose your operating system below for step-by-step instructions.

## Table of Contents

- [Windows](#windows)
  - [Find the crash log](#1-find-the-crash-log)
  - [Get a more detailed crash log](#2-recommended-get-a-more-detailed-crash-log)
- [macOS](#macos)
  - [From the crash window](#option-a-from-the-crash-window-if-it-is-still-open)
  - [From Finder](#option-b-from-finder-if-you-already-closed-the-window)
- [Linux](#linux)
- [How to ask for help](#how-to-ask-for-help)

---

## Windows

Windows creates a crash log automatically when GoldenCheetah closes unexpectedly.

### 1. Find the crash log
1. Open **File Explorer** (the yellow folder icon in your taskbar).
2. Click on the **address bar** at the top (where the folder path is shown), type the following text, and press **Enter**:
   ```
   %LOCALAPPDATA%\GoldenCheetah
   ```
   *If you chose a custom data folder or use GoldenCheetah from a USB stick:* open that data folder instead. It is the folder that directly contains your athlete folders.
3. Look for files whose names start with `crash_` and end with `.log` (for example `crash_1435_251226.log`).
4. Pick the **newest** one (you can click the **Date modified** column to sort by date) and attach it to your forum post.

**Good to know:**
* Next to the `.log` file you will also see a file with the same name ending in `.dmp`. Keep it, but you do not need to send it right away – developers will ask for it if they need it.
* If GoldenCheetah crashes **very early**, before the main window even appears, Windows may not create a crash log. If no new `crash_...` file appears after the crash, simply mention that in your post – that also helps.

### 2. Recommended: get a more detailed crash log
By default, the log sometimes lacks source file names and line numbers, which developers need to pinpoint a bug. To include them, start GoldenCheetah **directly from its installation folder** (not from a desktop or taskbar shortcut) and reproduce the crash once:

1. Right-click your GoldenCheetah desktop shortcut and choose **Open file location**. (This opens the folder containing `GoldenCheetah.exe`, often inside `C:\Program Files\GoldenCheetah`.)
2. In that folder, **double-click `GoldenCheetah.exe`** directly.
3. Do whatever caused the crash again.
4. Go back to your data folder and attach the **newest** `crash_...log` file. It now contains the extra line-number information.

## macOS

When an app crashes, macOS saves a crash report automatically. You can get it in either of these two ways.

### Option A: From the crash window (if it is still open)
1. In the window saying *"GoldenCheetah quit unexpectedly"*, click **Report…** (or expand the details).
2. Click inside the text area with the technical details and press **Cmd + A** (select all), then **Cmd + C** (copy).
3. Open the **TextEdit** app, press **Cmd + V** to paste, and save the file (press **Cmd + S**). If you like, you can also paste the text directly into your forum post.

### Option B: From Finder (if you already closed the window)
1. Click on your desktop so Finder is active, then press **Cmd + Shift + G** (or click **Go → Go to Folder…** in the top menu bar).
2. Paste this path and press **Enter**:
   ```
   ~/Library/Logs/DiagnosticReports
   ```
3. Find the newest file starting with `GoldenCheetah` (its name ends in `.ips` or `.crash`, sorted by modification date).
4. Attach this file to your forum post.
   *If there is nothing in that folder:* try `/Library/Logs/DiagnosticReports` (without the `~`) using the same steps.


## Linux

On Linux you can use the debugger **gdb** to catch the crash and get a backtrace – a list of the program steps that led to the crash.

1. **Install gdb** if it is not already installed on your system:
   * Debian / Ubuntu: `sudo apt install gdb`
   * Fedora: `sudo dnf install gdb`

2. **Open a Terminal and start gdb:**
   * If GoldenCheetah is **installed via your package manager**:
     ```
     gdb GoldenCheetah
     ```
   * If you use the **official AppImage**: first go to the folder containing your AppImage (for example `cd ~/Downloads`), then extract it once and start gdb on it:
     ```
     gdb /Path to the AppImage/GoldenCheetah*.AppImage
     ```
     *(If you have more than one GoldenCheetah AppImage in that folder, replace `GoldenCheetah*` with the exact filename of your AppImage.)*
     
     When prompted with ```Enable debuginfod for this session? (y or [n])```, type **y** and press Enter to confirm.

3. **Start GoldenCheetah and trigger the crash:** At the `(gdb)` prompt, type:
   ```
   run
   ```
   GoldenCheetah starts. Do what normally makes it crash. When it crashes, gdb stops and shows a message such as `Program received signal SIGSEGV`.

4. **Create and copy the backtrace:** At the `(gdb)` prompt, type:
   ```
   pipe bt | cat > ~/backtrace.txt
   ```
   This saves the backtrace directly to a file named backtrace.txt in your home directory. 

   Then you can close gdb with:
   ```
   quit
   ```
   *(If gdb asks whether to quit or kill the running program, type `y` and press **Enter**.)*


## How to ask for help

Please post in the **[GoldenCheetah Users Forum](https://groups.google.com/g/golden-cheetah-users)** and include:

1. **Your crash log** attached to the post (the `.log` file on Windows, the crash report on macOS, or `backtrace.txt` on Linux). If the forum does not accept the file extension, zip the file first or paste its text into your post.
2. **GoldenCheetah version** – open **Help → About GoldenCheetah** (on macOS also available via the GoldenCheetah menu) and copy the version number.
3. **Your operating system** – for example Windows 11 (64-bit), macOS Sequoia, or Ubuntu 24.04.
4. **What you were doing when it crashed** – for example: *"I imported a .fit file and clicked Save"*. Mention whether it happens **every time** you do this or only now and then.

Please start in the users forum rather than opening a GitHub issue directly. As explained in the [bug-reporting FAQ](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-GENERAL#How-do-I-report-a-bug-or-request-a-new-feature), GitHub issues are reserved for bugs that have already been confirmed through forum discussion.