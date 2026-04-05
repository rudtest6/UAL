# 07 — Linux Implementation
### Every platform-specific decision, library, failure mode, and solution for the Linux build of Universal AI Launcher

---

## 1. Introduction — Why Linux Has Its Own Codebase

Linux presents a uniquely fragmented implementation environment. Application metadata lives in `.desktop` files rather than a registry or a standardised bundle format. The display server layer — X11 or Wayland — determines which input libraries can register global hotkeys, and the two are not interchangeable. Audio output requires `espeak` to be installed separately for `pyttsx3` to function. Package managers, application paths, and process names vary between distributions. A shared cross-platform implementation cannot handle these variations correctly. The Linux codebase addresses each of these realities using the right tool for each context.

This document covers every Linux-specific module: what it does, what library or system call it uses, what can go wrong, and exactly how each failure is handled.

---

## 2. App Scanning — Finding Installed Applications

### How Linux Stores Application Information

Linux applications register themselves by placing `.desktop` files in `/usr/share/applications/`. Each `.desktop` file is a plain-text configuration file containing a `Name` field — the human-readable display name — and an `Exec` field — the command used to launch the application. Reading these two fields from every `.desktop` file in the applications directory produces the core installed application list.

The **App Scanner** on Linux reads from three locations to build a complete list:

**Source 1 — System applications:** `/usr/share/applications/` contains `.desktop` files for applications installed via the system package manager (`apt`, `dnf`, `pacman`, and equivalents).

**Source 2 — User applications:** `~/.local/share/applications/` contains `.desktop` files for applications installed at the user level — without root access. This directory is frequently missed by tools that only check the system path.

**Source 3 — Flatpak and Snap:** Applications installed via Flatpak register `.desktop` files in `/var/lib/flatpak/exports/share/applications/` and `~/.local/share/flatpak/exports/share/applications/`. Snap applications register in `/var/lib/snapd/desktop/applications/`. Both paths are included in the scan.

---

### Parsing .desktop Files

The `Name` field gives the display name. The `Exec` field gives the launch command, which often includes runtime arguments and environment variables — for example, Flatpak applications use `Exec=flatpak run com.spotify.Client`. The App Scanner strips the Flatpak and Snap wrappers from the `Exec` field to extract the true application identifier used for process matching.

```ini
# Example .desktop file for Spotify (Snap)
[Desktop Entry]
Name=Spotify
Exec=env BAMF_DESKTOP_FILE_HINT=/var/lib/snapd/desktop/applications/spotify_spotify.desktop /snap/bin/spotify %U
```

The App Scanner reads `Name=Spotify` as the display name and resolves the process name to `spotify` for `psutil` matching.

---

### Distribution Differences

Application names and process names vary between Linux distributions. The `Name` field in a `.desktop` file is standardised — `Name=Visual Studio Code` is consistent across distributions. The process name in `Exec` may differ: Ubuntu installs VS Code as `code`, while Arch Linux installs it as `code-oss`. The curated mapping dictionary handles these known variations:

```python
DISPLAY_TO_PROCESS = {
    "visual studio code": ["code", "code-oss", "codium"],
    "google chrome": ["google-chrome", "google-chrome-stable", "chrome"],
    "discord": ["discord", "Discord"],
    "spotify": ["spotify", "Spotify"],
}
```

The App Scanner checks all known process name variants when determining whether an application is running — if any variant is found in the running process list, the application is considered active.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `configparser` | Parse .desktop files (built into Python standard library) |
| `os` and `glob` | Traverse application directories |
| `psutil` | Check running processes |

---

## 3. App Controller — Opening and Closing Applications

### Opening an Application

The **App Controller** on Linux launches applications using `subprocess.Popen()` with the resolved command from the `.desktop` file's `Exec` field. For Flatpak applications, this means running the full `flatpak run <app-id>` command. For Snap applications, this means running the resolved snap binary path. For traditionally installed applications, this is a direct executable call.

When the target application is already running, the App Controller uses `xdotool` to bring the window to the foreground. `xdotool` searches for windows by process ID or window title and sends them a raise-and-focus command:

```bash
xdotool search --pid <pid> windowactivate --sync
```

`xdotool` is available on X11 only. On Wayland, window focus from an external process is restricted by design — see the Wayland section below for the handling approach.

---

### Closing an Application

The App Controller checks whether the target process is running using `psutil` before attempting any close operation. If the process is not found, the launcher speaks "app is already closed."

If the process is running, the App Controller sends `SIGTERM` via `pkill -x <process_name>` — the `-x` flag requires an exact name match, preventing accidental termination of processes with similar names. The App Controller waits up to 3 seconds for the process to exit. If the process does not exit within 3 seconds, `kill -9 <pid>` is applied directly to the process ID obtained from `psutil`.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `subprocess` | Launch applications and run system commands |
| `psutil` | Check running processes and retrieve process IDs |
| `xdotool` | Bring application windows to foreground (X11 only) |
| `wmctrl` | Alternative window manager control (X11 fallback) |

---

## 4. Tab Controller — Browser Tab Management via CDP

The Tab Controller implementation on Linux is functionally identical to Windows and macOS — CDP via `pychrome` on port 9222. The browser launch command differs by platform:

```bash
google-chrome --remote-debugging-port=9222 https://youtube.com &
```

For Brave and Edge on Linux, the executable names are `brave-browser` and `microsoft-edge` respectively. The Tab Controller resolves the correct executable name based on which browsers were detected during startup scanning.

The same fallback applies as on all platforms: if the browser was opened without the debug port, the Tab Controller announces the fallback and closes the entire browser window using `pkill`.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pychrome` | Connect to browser via Chrome DevTools Protocol |
| `requests` | Check CDP endpoint availability on port 9222 |
| `subprocess` | Launch browser with debug port flag |

---

## 5. Hotkey — The Wayland vs X11 Problem

### Why This Is the Most Complex Linux Challenge

Linux does not have a single windowing system. X11 — the traditional display server — allows applications to register global keyboard shortcuts that fire regardless of which window has focus. Wayland — the modern replacement that is now the default on Ubuntu, Fedora, and most major distributions — explicitly prevents applications from capturing keyboard input when they do not have focus. This is a deliberate security decision in the Wayland design, and it cannot be bypassed.

The **Hotkey** module on Linux detects which display server is running and applies the correct approach.

---

### X11 Approach

On X11, `pynput` registers `Ctrl+Space` as a global hotkey using the XLib input APIs. This works reliably across all X11-based desktop environments including GNOME on X11, KDE Plasma on X11, and XFCE.

Detection of X11:
```python
import os
display_server = os.environ.get("XDG_SESSION_TYPE", "").lower()
if display_server == "x11":
    # Use pynput
```

---

### Wayland Approach

On Wayland, `ydotool` — a tool that operates at the `/dev/uinput` level, below the Wayland compositor's input capture restrictions — is used to simulate and intercept key events. `ydotool` requires the `ydotoold` daemon to be running and the user to have write access to `/dev/uinput`.

Detection and setup:
```python
if display_server == "wayland":
    # Check ydotoold is running
    # Check /dev/uinput access
    # Fall back with instructions if either check fails
```

If `ydotool` is not installed or `ydotoold` is not running, the launcher displays startup instructions: "Wayland detected. Please install ydotool and start the ydotoold daemon to enable the global hotkey." The launcher continues starting but the hotkey is unavailable until setup is complete.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pynput` | Global hotkey registration on X11 |
| `ydotool` | Global hotkey registration on Wayland (external tool, not a Python library) |
| `os` | Detect XDG_SESSION_TYPE environment variable |

---

## 6. Audio Output — The espeak Dependency

### The Core Problem

`pyttsx3` on Linux does not bundle a text-to-speech engine — it requires `espeak` or `espeak-ng` to be installed separately on the system. Most Linux desktop installations do not include espeak by default. If espeak is absent, `pyttsx3` initialises without error but produces no audio output — a silent failure that is extremely confusing to diagnose.

**Solution:** The launcher checks for espeak availability on startup before the main window appears. The check is a simple subprocess call:

```bash
which espeak-ng || which espeak
```

If neither is found, the launcher displays a clear prompt with the installation command for the detected distribution:

| Distribution | Install Command |
|---|---|
| Ubuntu / Debian | `sudo apt install espeak-ng` |
| Fedora / RHEL | `sudo dnf install espeak-ng` |
| Arch Linux | `sudo pacman -S espeak-ng` |

The launcher does not proceed to the main window until espeak is detected. This check runs every time the application starts — once espeak is installed, the check passes silently and the launcher continues normally.

---

### Audio Device Access

On Linux, audio is managed by ALSA at the hardware level and PulseAudio or PipeWire at the user level. `pyttsx3` through espeak uses ALSA directly, while `pygame` for Sarvam AI audio in Version 2 uses SDL which targets PulseAudio or PipeWire. These can coexist without conflict as long as the audio queue module prevents simultaneous playback — which it does by design.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pyttsx3` | Text-to-speech via espeak-ng |
| `pygame` | Audio playback for Sarvam AI responses (Version 2 only) |
| `subprocess` | Check espeak availability at startup |

---

## 7. PyInstaller Packaging — Building the Linux AppImage

### Build Command

```bash
pyinstaller --onefile --windowed --name "UniversalLauncher" \
  --add-data "assets/vosk-model:assets/vosk-model" \
  --hidden-import "pynput.keyboard._xorg" \
  --hidden-import "pynput.mouse._xorg" \
  --hidden-import "pyttsx3.drivers" \
  --hidden-import "pyttsx3.drivers.espeak" \
  --hidden-import "pychrome" \
  linux/src/main.py
```

### Converting to AppImage

PyInstaller produces a standalone binary. To package it as an AppImage — a format that bundles all dependencies and runs on any Linux distribution without installation — the binary is wrapped using `appimagetool`:

```bash
# Create AppDir structure
mkdir -p UniversalLauncher.AppDir/usr/bin
cp dist/UniversalLauncher UniversalLauncher.AppDir/usr/bin/
# Add AppRun, .desktop file, and icon
appimagetool UniversalLauncher.AppDir UniversalLauncher-v1-linux.AppImage
```

The resulting `UniversalLauncher-v1-linux.AppImage` is executable directly after download with no installation step required.

---

### Common Packaging Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: pynput.keyboard._xorg` | PyInstaller misses pynput X11 backend | Add `--hidden-import pynput.keyboard._xorg` |
| `ModuleNotFoundError: pyttsx3.drivers.espeak` | pyttsx3 espeak driver not auto-detected | Add `--hidden-import pyttsx3.drivers.espeak` |
| Shared library errors at runtime | Distribution-specific glibc version mismatches | Build on the oldest supported Ubuntu LTS for maximum compatibility |
| AppImage not executable | Missing execute permission after download | Document `chmod +x` step in README |

---

## 8. Known Limitations on Linux

| Limitation | Detail |
|---|---|
| Wayland hotkey requires setup | ydotool and ydotoold must be installed and running — not automatic |
| espeak dependency | Must be installed separately — the launcher guides the user but cannot install it automatically |
| Window focus on Wayland | xdotool does not work on Wayland — bringing windows to foreground after focus is limited |
| Distribution variation | Process names and executable paths vary between distributions — the mapping dictionary may need extension for less common distros |
| AppImage and Flatpak isolation | If the launcher itself runs as a Flatpak, subprocess calls to system applications may be sandboxed and fail |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — Linux implementation not yet built*
*This document will be versioned, dated, and updated as the implementation evolves. No silent edits.*
