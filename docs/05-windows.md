# 05 — Windows Implementation
### Every platform-specific decision, library, failure mode, and solution for the Windows build of Universal AI Launcher

---

## 1. Introduction — Why Windows Has Its Own Codebase

Windows manages installed applications, running processes, window focus, and system input in ways that are fundamentally incompatible with macOS and Linux approaches. The registry stores app metadata. Win32 API handles window management. `taskkill` terminates processes. A shared cross-platform abstraction over these mechanisms either fails silently or degrades the experience on all three platforms. Windows gets its own implementation so it can use the right tool for each job without compromise.

This document covers every Windows-specific module: what it does, what library it uses, what can go wrong, and exactly how each failure is handled.

---

## 2. App Scanning — Finding Installed Applications

### How Windows Stores App Information

Windows stores installed application data in two places: the Windows Registry and the Start Menu shortcut folder. Both must be scanned to build a complete app list, because some applications appear in the registry but not the Start Menu, and vice versa.

The **App Scanner** on Windows reads from three sources in order:

**Source 1 — Registry (HKLM):** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` contains entries for most traditionally installed applications. Each entry includes a `DisplayName` and an `InstallLocation` or `UninstallString` that points toward the executable.

**Source 2 — Registry (HKCU):** `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` contains user-scoped installations — applications installed without administrator rights that do not appear in the machine-wide registry.

**Source 3 — Start Menu shortcuts:** `C:\ProgramData\Microsoft\Windows\Start Menu\Programs` contains `.lnk` shortcut files. Each shortcut resolves to an executable path. This source catches applications that register shortcuts but not registry entries.

---

### The Slowness Problem

Scanning the Windows Registry on machines with 100 or more installed applications can take 3 to 5 seconds. Running this scan on every voice command would make the launcher feel broken.

**Solution:** The App Scanner runs once at startup on a background thread — never blocking the UI — and caches the result in memory. The cache refreshes every 30 minutes on the same background thread. The in-memory cache is what every voice command queries. The scan result is never written to disk, which means the cache resets when the application restarts.

---

### The Display Name to Process Name Problem

The registry stores display names like "Google Chrome" and "Microsoft Visual Studio Community 2022." The operating system identifies running processes by executable names like `chrome.exe` and `devenv.exe`. These are not the same strings, and fuzzy matching alone is not reliable enough for production use.

**Solution:** The App Scanner builds and maintains a curated mapping dictionary that translates common display names to their process names. The dictionary covers the top developer applications on Windows and is extended as new mismatches are discovered.

```python
# Example entries in the mapping dictionary
DISPLAY_TO_PROCESS = {
    "google chrome": "chrome.exe",
    "microsoft edge": "msedge.exe",
    "visual studio code": "Code.exe",
    "visual studio": "devenv.exe",
    "discord": "Discord.exe",
    "slack": "slack.exe",
    "spotify": "Spotify.exe",
    "steam": "steam.exe",
    "postman": "Postman.exe",
    "docker desktop": "Docker Desktop.exe",
}
```

For applications not in the dictionary, the App Scanner falls back to fuzzy matching against the executable filename extracted from the registry entry. This covers the majority of applications correctly. When fuzzy matching fails — meaning the spoken name has low similarity to any known executable — the launcher speaks "app not found" rather than opening the wrong application.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `winreg` | Read Windows Registry keys (built into Python standard library) |
| `glob` | Scan Start Menu directory for `.lnk` files |
| `win32com.client` | Resolve `.lnk` shortcut files to their target executable paths |

---

## 3. App Controller — Opening and Closing Applications

### Opening an Application

The **App Controller** receives a resolved executable name from the App Scanner's mapping dictionary. It first checks whether the process is already running using `psutil.process_iter()`, which returns all active system processes.

If the process is already running, the App Controller does not launch a second instance. Instead it brings the existing window to the foreground using `win32gui`. The sequence is: find the window handle with `win32gui.FindWindow()`, restore it if minimised with `win32gui.ShowWindow(hwnd, win32con.SW_RESTORE)`, then bring it to the front with `win32gui.SetForegroundWindow(hwnd)`.

If the process is not running, the App Controller launches it using `subprocess.Popen()` with the resolved executable path. No terminal window is shown.

---

### Closing an Application

The App Controller checks whether the target process is running before attempting to close it. If the process is not found, the launcher speaks "app is already closed" and takes no further action.

If the process is running, the App Controller attempts graceful termination first by sending `taskkill /IM <process_name>` — this sends a close message to the application, allowing it to save state and exit cleanly. The App Controller waits up to 3 seconds for the process to exit. If the process is still running after 3 seconds, force termination is applied via `taskkill /F /IM <process_name>`, which kills the process immediately without saving state.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `psutil` | Check running processes cross-platform |
| `win32gui` | Find window handles and bring windows to foreground |
| `win32con` | Windows constants for ShowWindow flags |
| `subprocess` | Launch applications and run taskkill commands |

---

## 4. Tab Controller — Browser Tab Management via CDP

### The Core Challenge

Closing a specific browser tab from outside the browser is not a straightforward process control operation. The browser is a single process — killing it closes every tab simultaneously. The correct approach is to connect to the browser's internal debug interface and issue a tab-close command directly to the browser engine.

The **Tab Controller** on Windows uses the Chrome DevTools Protocol (CDP) via the `pychrome` library. CDP is the same protocol used by browser developer tools — it exposes a full API for listing, creating, and closing tabs.

---

### The Debug Port Requirement

CDP requires the browser to be launched with the `--remote-debugging-port=9222` flag. A browser launched normally — by double-clicking its icon or clicking a taskbar shortcut — does not expose this port, and the Tab Controller cannot connect to it.

**Solution:** When the user opens a website through the launcher, the launcher always opens it using a subprocess call that includes the debug port flag:

```python
subprocess.Popen([
    r"C:\Program Files\Google\Chrome\Application\chrome.exe",
    "--remote-debugging-port=9222",
    "https://youtube.com"
])
```

If the user opens Chrome manually before using the launcher, CDP will be unavailable. The Tab Controller detects this by attempting a connection to `http://localhost:9222` — if the connection is refused, it announces the fallback behaviour before acting: "Cannot reach browser debug port. Closing browser window instead." It then closes the Chrome window using `taskkill`. The user is never surprised by a wider close than intended.

---

### Tab Matching and Closing

When a close-tab command arrives, the Tab Controller connects to the CDP endpoint, retrieves the full list of open tabs as JSON, and matches each tab's `title` and `url` fields against the spoken target using partial string matching. A tab whose URL contains "youtube.com" matches the target "YouTube." All matching tabs are closed — not just the most recently opened one.

```python
# Example CDP tab list response
[
    {"id": "abc123", "title": "YouTube", "url": "https://www.youtube.com/"},
    {"id": "def456", "title": "YouTube - My Playlist", "url": "https://www.youtube.com/playlist?list=..."},
    {"id": "ghi789", "title": "GitHub", "url": "https://github.com/"}
]
# "close YouTube" matches and closes abc123 and def456 — not ghi789
```

---

### Supported Browsers

| Browser | CDP Support | Notes |
|---|---|---|
| Google Chrome | ✅ | Primary target |
| Microsoft Edge | ✅ | Same CDP implementation as Chrome |
| Brave | ✅ | Chromium-based, same CDP implementation |
| Firefox | ❌ | Different protocol — not supported in this version |

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pychrome` | Connect to browser via Chrome DevTools Protocol |
| `requests` | Check CDP endpoint availability on port 9222 |
| `subprocess` | Launch browser with debug port flag |

---

## 5. Hotkey — Global Keyboard Shortcut

### Registration

The **Hotkey** module on Windows uses the `keyboard` library to register `Ctrl+Space` as a system-wide shortcut. The `keyboard` library works at the driver level on Windows, which means the hotkey fires regardless of which application has focus — including full-screen games and system dialogs.

On application startup, the Hotkey module attempts to register the combination. If registration fails because another application has already claimed `Ctrl+Space` — common with input method editors and some IDEs — the Hotkey module displays a notification at startup: "Ctrl+Space is already in use by another application. Please close the conflicting application or reassign its shortcut." The launcher continues starting up and all other features remain functional.

---

### Behaviour

Pressing `Ctrl+Space` once activates the launcher: the window appears and the Voice Engine begins listening. Pressing `Ctrl+Space` again while the window is open cancels the current listening session and hides the window without executing any command.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `keyboard` | System-wide hotkey registration on Windows |

---

## 6. Audio Output — Voice Feedback

### pyttsx3 on Windows

The **Audio Output** module uses `pyttsx3` for spoken feedback in Version 1. On Windows, `pyttsx3` uses the SAPI5 voice engine — a component built into every version of Windows since XP. No additional installation is required. SAPI5 voices are available in any language pack installed on the system.

`pyttsx3` on Windows works correctly out of the box with no additional configuration. Voice selection, speech rate, and volume are configurable through the pyttsx3 API.

---

### The Audio Conflict Problem

`pyttsx3` and `pygame` — used in Version 2 for Sarvam AI audio playback — both access the Windows audio device. If both attempt to play audio simultaneously, the result is garbled or silent output.

**Solution:** The Audio Output module maintains a strict queue. Only one audio playback operation runs at a time. Before starting any playback, the module checks whether another playback is in progress and waits for it to complete. `pyttsx3` and `pygame` are never called concurrently — this rule has no exceptions.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `pyttsx3` | Text-to-speech using Windows SAPI5 engine |
| `pygame` | Audio playback for Sarvam AI responses (Version 2 only) |

---

## 7. Permissions

Windows does not require special permissions for microphone access, subprocess execution, window management, or hotkey registration when the application is run as a standard user. The launcher does not require administrator privileges for any Version 1 feature.

> **Note:** If the launcher is installed in `C:\Program Files\` rather than the user's home directory, write access to `commands.json` in Version 2 may require elevated permissions. The recommended installation path is `C:\Users\<username>\AppData\Local\UniversalLauncher\` to avoid this issue entirely.

---

## 8. PyInstaller Packaging — Building the Windows Executable

### Build Command

```bash
pyinstaller --onefile --windowed --name "UniversalLauncher" \
  --add-data "assets/vosk-model;assets/vosk-model" \
  --hidden-import "win32gui" \
  --hidden-import "win32con" \
  --hidden-import "win32com.client" \
  --hidden-import "pychrome" \
  --hidden-import "pyttsx3.drivers" \
  --hidden-import "pyttsx3.drivers.sapi5" \
  windows/src/main.py
```

### Common Packaging Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: win32gui` | PyInstaller misses pywin32 imports | Add `--hidden-import win32gui` and `--hidden-import win32con` |
| `ModuleNotFoundError: pyttsx3.drivers.sapi5` | pyttsx3 driver not auto-detected | Add `--hidden-import pyttsx3.drivers.sapi5` |
| Vosk model not found at runtime | Model path not bundled correctly | Use `--add-data` with correct source;dest syntax |
| Window appears then immediately closes | Exception in main.py before Qt event loop | Run without `--windowed` first to see console errors |
| Antivirus flags the executable | PyInstaller executables are commonly flagged | Code-sign the executable or submit for whitelisting |

### Output

The build produces a single `UniversalLauncher-v1-windows.exe` file in the `dist/` directory. The Vosk model is bundled inside the executable. The total file size is approximately 200 to 400 MB depending on the Vosk model selected.

---

## 9. Known Limitations on Windows

| Limitation | Detail |
|---|---|
| Input Method Editor conflict | Some IME applications claim `Ctrl+Space` — the user must reassign the IME shortcut |
| UWP app control | Windows Store (UWP) apps use a different process model — `taskkill` may not close them correctly |
| Elevated process focus | The launcher cannot bring an administrator-elevated process window to the foreground from a standard user context |
| CDP and browser profiles | If Chrome is running with multiple profiles, CDP connects to the active profile only |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — Windows implementation not yet built*
*This document will be versioned, dated, and updated as the implementation evolves. No silent edits.*
