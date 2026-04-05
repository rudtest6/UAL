# 06 — macOS Implementation
### Every platform-specific decision, library, failure mode, and solution for the macOS build of Universal AI Launcher

---

## 1. Introduction — Why macOS Has Its Own Codebase

macOS enforces a permission model, application structure, and process management approach that differs fundamentally from both Windows and Linux. Applications are `.app` bundles rather than flat executables. The system requires explicit user-granted permissions before any application can access the microphone or control other applications. Window management uses AppleScript rather than Win32 API. `pkill` terminates processes, but graceful application quit requires a separate `osascript` call. These differences are deep enough that a shared implementation would either fail silently or produce incorrect behaviour on macOS. The macOS codebase handles each of these correctly using the right mechanism for each job.

This document covers every macOS-specific module: what it does, what library or system call it uses, what can go wrong, and exactly how each failure is handled.

---

## 2. Permissions — The Most Critical macOS Concern

macOS requires two explicit permissions before Universal AI Launcher can function. Both must be granted by the user on first launch. Neither can be requested silently or bypassed programmatically. Failure to obtain either permission means core features are unavailable.

---

### Microphone Permission

macOS requires explicit user consent before any application can access the microphone. The first time the Voice Engine attempts to open the microphone, macOS displays a system dialog asking the user to allow or deny access. If the user denies, microphone access is unavailable for the entire session — and future sessions — until the user manually grants access in System Settings under Privacy and Security → Microphone.

**Handling at startup:** The launcher detects microphone permission status on startup using the `pyobjc` framework before the main window appears. If permission is denied, the launcher displays a clear instruction screen: "Microphone access is required. Open System Settings → Privacy and Security → Microphone and enable Universal AI Launcher." The launcher does not proceed to the main window until permission is confirmed.

---

### Accessibility Permission

macOS requires Accessibility permission for any application that programmatically controls other applications — including bringing windows to the foreground, sending quit commands via AppleScript, and registering global hotkeys. Without Accessibility permission, the hotkey will not fire system-wide and window focus operations will silently fail.

**Handling at startup:** The launcher checks Accessibility permission on startup using `ApplicationServices.AXIsProcessTrusted()`. If permission is not granted, the launcher opens System Settings directly to the correct panel — Privacy and Security → Accessibility — and displays instructions. The launcher waits for permission before continuing startup.

> **Important:** Accessibility permission on macOS requires the user to unlock the settings panel with their system password. This is a macOS security requirement — it cannot be bypassed or pre-granted by the application.

---

### Libraries Used for Permissions

| Library | Purpose |
|---|---|
| `pyobjc` | Access macOS Objective-C APIs from Python including AVCaptureDevice for microphone status |
| `ApplicationServices` (via pyobjc) | Check AXIsProcessTrusted for Accessibility permission status |

---

## 3. App Scanning — Finding Installed Applications

### How macOS Stores Application Information

macOS applications are self-contained `.app` bundles stored in the `/Applications` directory. Each bundle contains a `Contents/Info.plist` file that defines the application's display name (`CFBundleName`), bundle identifier (`CFBundleIdentifier`), and executable name (`CFBundleExecutable`). Reading these three fields from every `.app` bundle in `/Applications` produces a complete and reliable installed application list.

The **App Scanner** on macOS reads `/Applications` and, for completeness, `/Applications/Utilities` — where system utilities like Terminal and Activity Monitor live. It parses the `Info.plist` file inside each bundle using Python's built-in `plistlib` library.

---

### Spotlight as a Fallback

Some applications are installed outside of `/Applications` — particularly developer tools installed via Homebrew, which land in `/usr/local/bin` or `/opt/homebrew/bin`. For these, the App Scanner uses `mdfind` — the command-line interface to the Spotlight index — to search for `.app` bundles system-wide:

```bash
mdfind "kMDItemContentType == 'com.apple.application-bundle'"
```

This query returns all `.app` bundles indexed by Spotlight, regardless of installation location. The results are merged with the `/Applications` scan to produce a complete list.

---

### Display Name to Process Name Mapping

The `CFBundleName` field in `Info.plist` gives the display name. The running process name on macOS typically matches `CFBundleExecutable`. The App Scanner extracts both fields and stores them together, eliminating the need for a separate curated mapping dictionary in most cases. For applications where the bundle name does not match how a user would naturally speak it — "Google Chrome" versus "Chrome" — the same curated dictionary approach used on Windows is applied.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `plistlib` | Parse Info.plist files inside .app bundles (built into Python standard library) |
| `os` and `glob` | Traverse /Applications directory |
| `subprocess` | Run mdfind for Spotlight-based discovery |
| `psutil` | Check running processes during app control |

---

## 4. App Controller — Opening and Closing Applications

### Opening an Application

The **App Controller** on macOS uses the `open` command — a macOS system utility that opens `.app` bundles correctly, handling all bundle structure requirements automatically. This is the recommended and most reliable way to launch applications on macOS.

```bash
open -a "Google Chrome"
```

The `-a` flag specifies the application by name. If the application is already running, `open -a` brings its window to the foreground automatically — this is the built-in macOS behaviour and requires no additional window management code.

For applications not found by `open -a` — such as command-line tools — the App Controller falls back to `subprocess.Popen()` with the resolved executable path.

---

### Bringing a Window to the Foreground

When the target application is already running, `open -a` handles foreground focus automatically on macOS. For cases where more precise window control is needed — such as restoring a minimised window — the App Controller uses AppleScript via `osascript`:

```applescript
tell application "Google Chrome" to activate
```

---

### Closing an Application

The App Controller attempts graceful quit first using AppleScript, which sends the application's standard quit event — equivalent to pressing Command+Q. This allows the application to save state, prompt for unsaved changes, and exit cleanly:

```applescript
tell application "Spotify" to quit
```

If the application does not respond to the quit event within 3 seconds, the App Controller falls back to `pkill -x "Spotify"`, which sends SIGTERM to the process. If SIGTERM does not terminate the process within an additional 2 seconds, `kill -9` is used as a last resort.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `subprocess` | Run open, osascript, and pkill commands |
| `psutil` | Check whether target process is running before open or close |

---

## 5. Tab Controller — Browser Tab Management via CDP

The Tab Controller implementation on macOS is functionally identical to the Windows implementation — both use CDP via `pychrome` connecting to port 9222. The only platform-specific difference is how the browser is launched with the debug port flag.

On macOS, Chrome is launched using the `open` command with arguments passed after `--args`:

```bash
open -a "Google Chrome" --args --remote-debugging-port=9222 https://youtube.com
```

Edge and Brave are launched the same way, substituting the application name. The CDP connection, tab listing, tab matching, and tab closing logic is identical across all three platforms.

The same fallback applies: if the browser was opened manually without the debug port, the Tab Controller announces the fallback before closing the entire browser window.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pychrome` | Connect to browser via Chrome DevTools Protocol |
| `requests` | Check CDP endpoint availability on port 9222 |
| `subprocess` | Launch browser with debug port flag via open command |

---

## 6. Hotkey — Global Keyboard Shortcut

### Why the Hotkey Library Changes on macOS

The `keyboard` library used on Windows relies on low-level Windows input APIs that are not available on macOS. On macOS, global hotkey registration requires either the Carbon Event Manager (legacy, deprecated) or the `pynput` library, which wraps the correct macOS input APIs and handles the Accessibility permission requirement correctly.

The **Hotkey** module on macOS uses `pynput` to register `Cmd+Shift+Space` as the global shortcut. `Cmd+Space` is avoided entirely — it is the system shortcut for Spotlight, and registering over it would break a core macOS feature and confuse users.

---

### Accessibility Permission and Hotkey

`pynput` requires Accessibility permission to capture global keyboard input — the same permission checked during startup. If Accessibility permission is not granted, `pynput` will not receive any key events and the hotkey will silently fail to fire. This is why the startup permission check for Accessibility is non-negotiable: without it, the entire input system is broken.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pynput` | Global hotkey registration using macOS input APIs |

---

## 7. Audio Output — Voice Feedback

### pyttsx3 on macOS

The **Audio Output** module uses `pyttsx3` for spoken feedback in Version 1. On macOS, `pyttsx3` uses the built-in `say` command — a system utility available on every macOS installation. No additional voice engine or language pack installation is required. The quality of the `say` command output is significantly better than Windows SAPI5 — macOS ships with high-quality neural voices including Siri voices on recent hardware.

`pyttsx3` on macOS works correctly out of the box with no additional configuration. The same audio queue management applies as on Windows — only one playback operation runs at a time.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pyttsx3` | Text-to-speech using macOS say command |
| `pygame` | Audio playback for Sarvam AI responses (Version 2 only) |

---

## 8. PyInstaller Packaging — Building the macOS Application Bundle

### Build Command

```bash
pyinstaller --onefile --windowed --name "UniversalLauncher" \
  --add-data "assets/vosk-model:assets/vosk-model" \
  --hidden-import "pynput.keyboard._darwin" \
  --hidden-import "pynput.mouse._darwin" \
  --hidden-import "pyttsx3.drivers" \
  --hidden-import "pyttsx3.drivers.nsss" \
  --osx-bundle-identifier "com.universallauncher.app" \
  macos/src/main.py
```

Note that macOS uses `:` as the separator in `--add-data` paths, while Windows uses `;`. This is a common source of build failures when switching between platforms.

---

### The Gatekeeper Problem

macOS Gatekeeper blocks applications that are not signed with an Apple Developer certificate. When a user downloads and attempts to open `UniversalLauncher-v1-macos.app`, macOS will display: "Universal AI Launcher cannot be opened because it is from an unidentified developer."

**Solution for users without an Apple Developer account:** The user right-clicks the `.app` file, selects Open, and confirms they want to open it in the resulting dialog. This grants a one-time Gatekeeper exception for the application. This workaround only needs to be performed once per installation. The README and setup documentation explain this step explicitly.

**Solution with an Apple Developer account:** Code-sign the application using `codesign` and optionally notarise it with Apple's notarisation service. Notarised applications open without any Gatekeeper warning.

---

### Common Packaging Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: pynput.keyboard._darwin` | PyInstaller misses pynput platform backend | Add `--hidden-import pynput.keyboard._darwin` |
| `ModuleNotFoundError: pyttsx3.drivers.nsss` | pyttsx3 macOS driver not auto-detected | Add `--hidden-import pyttsx3.drivers.nsss` |
| App opens then immediately quits | Missing Accessibility or Microphone permission | Run from terminal first to see permission error output |
| Vosk model not found at runtime | Colon separator used incorrectly in --add-data | Verify colon separator syntax for macOS builds |

---

## 9. Known Limitations on macOS

| Limitation | Detail |
|---|---|
| Gatekeeper warning | Users must right-click → Open on first launch unless the app is code-signed |
| Accessibility permission delay | User must unlock System Settings with password — cannot be automated |
| Sandboxed applications | Some App Store applications run in a sandbox and cannot be controlled via AppleScript |
| M1/M2 architecture | PyInstaller produces x86_64 or arm64 binaries — a universal binary requires building on both architectures and combining with `lipo` |
| Full Disk Access | Reading application data from certain protected directories may require Full Disk Access permission on macOS Ventura and later |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — macOS implementation not yet built*
*This document will be versioned, dated, and updated as the implementation evolves. No silent edits.*
