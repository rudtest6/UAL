# 02 — System Architecture
### The complete structural blueprint of Universal AI Launcher — every module, every boundary, every data flow

---

## 1. Architectural Philosophy

Universal AI Launcher is built around one constraint: the critical path must never fail because of an external dependency. Voice input, intent parsing, app control, and audio feedback must all work with zero internet connectivity. Everything else — AI answers, human-quality voice, remote APIs — is layered on top of that guaranteed foundation.

This constraint shapes every architectural decision. It is why Vosk is used instead of a cloud speech API. It is why pyttsx3 is the default voice output and Sarvam AI is the upgrade. It is why the application is packaged as a standalone executable rather than requiring a Python environment. The foundation holds regardless of what breaks above it.

---

## 2. High-Level Structure

The application is divided into three layers. Each layer has a single responsibility and communicates with adjacent layers through defined interfaces — never by reaching across.

**Layer 1 — Input Layer** handles everything from the moment the user presses the hotkey to the moment a clean text string representing the user's spoken command is available. It contains the hotkey listener and the voice engine.

**Layer 2 — Processing Layer** takes the text string from Layer 1, determines what the user wants, and executes the appropriate action. It contains the intent parser, the app identifier, the tab controller, and the script runner.

**Layer 3 — Output Layer** handles all feedback to the user — spoken audio confirmation, visual waveform during listening, and status text in the UI. It contains the audio output module and the UI renderer.

```
┌─────────────────────────────────────────────┐
│              LAYER 1 — INPUT                │
│   Hotkey Listener → Voice Engine (Vosk)     │
└────────────────────┬────────────────────────┘
                     │ clean text string
┌────────────────────▼────────────────────────┐
│            LAYER 2 — PROCESSING             │
│   Intent Parser → App Identifier            │
│                 → Tab Controller            │
│                 → Script Runner             │
│                 → AI Assistant (V2 only)    │
└────────────────────┬────────────────────────┘
                     │ result + response text
┌────────────────────▼────────────────────────┐
│             LAYER 3 — OUTPUT                │
│   Audio Output (pyttsx3 / Sarvam)           │
│   UI Renderer (PyQt6)                       │
└─────────────────────────────────────────────┘
```

---

## 3. Repository Structure

```
universal-ai-launcher/
│
├── shared/                      # Logic shared across all platforms
│   ├── voiceEngine.py           # Vosk speech-to-text base class
│   ├── intentParser.py          # OPEN/CLOSE/RUN/ASK detection
│   └── audioOutput.py           # Audio queue management
│
├── windows/
│   └── src/
│       ├── main.py              # Entry point, startup checks
│       ├── hotkey.py            # keyboard library, Ctrl+Space
│       ├── appScanner.py        # winreg + Start Menu scanning
│       ├── appController.py     # subprocess, win32gui, taskkill
│       ├── tabController.py     # CDP via pychrome
│       ├── voiceEngine.py       # Inherits shared, Windows audio device
│       ├── intentParser.py      # Inherits shared, Windows paths
│       └── audioOutput.py       # pyttsx3, Windows voice selection
│
├── macos/
│   └── src/
│       ├── main.py              # Entry point, permission prompts
│       ├── hotkey.py            # pynput, Cmd+Shift+Space
│       ├── appScanner.py        # /Applications + Spotlight
│       ├── appController.py     # open command, AppleScript, pkill
│       ├── tabController.py     # CDP via pychrome
│       ├── voiceEngine.py       # Inherits shared, macOS mic permission
│       ├── intentParser.py      # Inherits shared
│       └── audioOutput.py       # pyttsx3 via say command
│
├── linux/
│   └── src/
│       ├── main.py              # Entry point, espeak check
│       ├── hotkey.py            # pynput (X11) / ydotool (Wayland)
│       ├── appScanner.py        # .desktop file parser, Flatpak/Snap
│       ├── appController.py     # subprocess, xdotool, pkill
│       ├── tabController.py     # CDP via pychrome
│       ├── voiceEngine.py       # Inherits shared, ALSA/PulseAudio
│       ├── intentParser.py      # Inherits shared
│       └── audioOutput.py       # pyttsx3 + espeak install prompt
│
└── docs/                        # This documentation
```

---

## 4. Module Responsibilities

### Shared Modules

#### voiceEngine.py — Offline speech-to-text base

The **Voice Engine** wraps the Vosk speech recognition library and handles all audio input from the microphone to a clean text string. It is the first module activated after the hotkey fires and the last module in the input layer.

**Special capabilities:**
- Loads the Vosk model from a bundled local path — no internet required
- Detects model load failure and surfaces a clear error before the app reaches the main window
- Handles short command accuracy by applying minimum confidence thresholds before returning a result
- Runs in a dedicated thread to avoid blocking the UI during listening

**Operating rules:**
- This module never returns a partial result — it waits for a complete utterance before passing text downstream
- If the model fails to load, this module stops the application startup with a diagnostic message — it never silently falls back to nothing
- This module never performs intent parsing — it returns raw text only

---

#### intentParser.py — Command classification and routing

The **Intent Parser** receives the raw text string from the Voice Engine and determines what the user wants to do. It classifies every command into one of four intents: OPEN, CLOSE, RUN, or ASK. It then extracts the target — the app name, website name, script name, or question — and passes both the intent and the target to the appropriate handler.

**Special capabilities:**
- Detects ambiguous commands where a name could be either an app or a website (e.g. "open google") using a priority rule: known domain names are treated as websites first
- Applies the "tab" keyword rule — commands containing "tab" route to the Tab Controller regardless of intent
- Returns a structured object containing intent type, target name, and confidence score

**Operating rules:**
- If no intent keyword is detected, this module returns a UNKNOWN intent — it never guesses
- UNKNOWN intent always triggers the "command not understood, try again" audio response
- This module never executes any action — it classifies and routes only

---

#### audioOutput.py — Sequential audio queue

The **Audio Output** module manages all spoken feedback from the application to the user. It maintains a strict first-in-first-out queue to ensure that two audio responses never play simultaneously — a failure mode that produces unintelligible overlapping speech.

**Special capabilities:**
- Queues responses so that rapid sequential commands each receive their own spoken confirmation
- Detects audio device conflicts between pyttsx3 and pygame and prevents both from accessing the device at the same time
- In V2, routes to Sarvam AI TTS when internet is available and falls back to pyttsx3 when it is not

**Operating rules:**
- Only one audio response plays at a time — this rule has no exceptions
- This module never drops a queued response — if three commands fire in sequence, all three confirmations are spoken in order
- Sarvam AI is never called if internet connectivity is not confirmed first

---

### Platform-Specific Modules

#### appScanner.py — Installed application discovery

The **App Scanner** builds and maintains the list of installed applications available for voice control. It runs once at startup and refreshes every 30 minutes in a background thread.

| Platform | Scanning Method |
|---|---|
| Windows | `winreg` registry keys + Start Menu `.lnk` shortcut files |
| macOS | `/Applications` directory traversal + Spotlight index fallback |
| Linux | `/usr/share/applications` `.desktop` file parsing, including Flatpak and Snap paths |

**Operating rules:**
- The scanner always caches results — it never scans live on every voice command
- The cache is invalidated and rebuilt every 30 minutes, not on every app installation
- This module builds and maintains the display-name-to-process-name mapping dictionary

---

#### appController.py — Application open and close

The **App Controller** receives a resolved app name from the Intent Parser and either opens or closes it. Opening an already-running application brings its window to the foreground rather than launching a second instance.

| Action | Windows | macOS | Linux |
|---|---|---|---|
| Open app | `subprocess` | `open` command | `subprocess` |
| Focus running app | `win32gui` | `AppleScript` | `xdotool` |
| Close app | `taskkill` | `pkill` + `osascript` | `pkill` |

**Operating rules:**
- If an app is already running, this module focuses it — it never opens a second instance
- If an app is not found in the scanned list, this module returns "app not found" — it never attempts to open an unrecognised name
- Close operations attempt graceful termination first and force-kill only if graceful termination fails within 3 seconds

---

#### tabController.py — Browser tab management

The **Tab Controller** connects to a running Chromium-based browser via the Chrome DevTools Protocol (CDP) and manages individual tabs. It is the most technically complex module in the application.

The CDP connection requires the browser to be launched with the `--remote-debugging-port=9222` flag. When a user opens a website through the launcher, the launcher opens it using this flag automatically. If the user opens the browser manually without this flag, CDP connection is unavailable and the tab controller falls back to closing the entire browser window.

**Special capabilities:**
- Connects to Chrome, Edge, and Brave via their shared CDP implementation
- Lists all open tabs and matches against the user's spoken target using fuzzy title and URL matching
- Closes all tabs matching a given site when instructed — not just the most recent one

**Operating rules:**
- This module never closes the entire browser unless CDP is unavailable and the fallback is explicitly confirmed
- If CDP connection fails, this module announces the fallback behaviour before acting — it never silently closes more than the user intended
- Tab matching uses both page title and URL — a match on either is sufficient to identify the tab

---

#### hotkey.py — Global keyboard shortcut

The **Hotkey** module registers a system-wide keyboard shortcut that activates the launcher from any context — even when the application window is not in focus.

| Platform | Library | Default Shortcut | Conflict Handling |
|---|---|---|---|
| Windows | `keyboard` | `Ctrl+Space` | Detect conflict on registration, notify user |
| macOS | `pynput` | `Cmd+Shift+Space` | Avoid `Cmd+Space` (Spotlight conflict) |
| Linux X11 | `pynput` | `Ctrl+Space` | Detect conflict on registration |
| Linux Wayland | `ydotool` | `Ctrl+Space` | Wayland input protocol requires ydotool |

**Operating rules:**
- Press once to begin listening — press again to cancel and hide the window
- If the hotkey cannot be registered due to a conflict, the application notifies the user immediately on startup — it never silently fail to register
- This module never intercepts keystrokes beyond the registered combination

---

## 5. Data Flow — Complete Trace

A full trace of a single command from hotkey press to spoken confirmation:

```
1. User presses Ctrl+Space
   → hotkey.py fires activation event

2. Activation event received
   → UI window appears at center screen
   → Visual waveform activates
   → voiceEngine.py begins listening

3. User says "close YouTube"
   → Vosk processes audio stream
   → Returns text string: "close YouTube"
   → voiceEngine.py stops listening

4. Text string passed to intentParser.py
   → Detects intent: CLOSE
   → Checks: is "YouTube" a known installed app? → NO
   → Routes to: tabController.py with target "YouTube"

5. tabController.py receives target "YouTube"
   → Connects to browser via CDP on port 9222
   → Lists all open tabs
   → Finds tabs where URL contains "youtube.com"
   → Closes all matching tabs

6. Result passed to audioOutput.py
   → Speaks: "Closed YouTube"
   → Visual waveform deactivates

7. UI window auto-closes after 3 seconds
```

---

## 6. Threading Model

The application uses four threads to prevent any single operation from blocking the UI.

| Thread | Responsibility |
|---|---|
| Main thread | PyQt6 UI rendering and event loop |
| Voice thread | Vosk microphone listening and transcription |
| Action thread | App control, tab control, script execution |
| Audio thread | pyttsx3 / Sarvam playback queue |

PyQt6 signals and slots handle all communication between threads. No thread ever updates the UI directly — all UI changes are emitted as signals from worker threads and handled on the main thread.

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — application not yet built*
*This document will be versioned, dated, and updated as the architecture evolves. No silent edits.*
