# 03 — Version Roadmap
### The staged delivery plan for Universal AI Launcher — what ships, when, and how each stage is validated

---

## 1. Roadmap Philosophy

Universal AI Launcher is built in two versions with a deliberate gap between them. Version 1 proves the core works. Version 2 builds the advanced layer on top of that proven foundation. Nothing in Version 2 is attempted until Version 1 is stable, packaged, and validated on all three platforms.

This sequencing is not a compromise — it is the correct engineering order. AI features built on top of a broken voice engine produce a broken AI launcher. A stable voice engine with no AI produces a useful tool. The roadmap reflects this priority.

---

## 2. Version 1 — Core Launcher

> **Version 1 goal:** A fully functional, completely offline, voice-controlled desktop launcher that works identically on Windows, macOS, and Linux.

Version 1 contains no AI, no external APIs, and no network dependency of any kind. Every feature in this version works the moment the executable is launched — no setup, no API keys, no internet connection required.

---

### Stage 1 — Voice Input and Hotkey

*The goal: prove that a global hotkey can activate offline voice recognition and return a clean text string on all three platforms.*

This stage is the foundation of everything else. If the hotkey cannot register reliably, or if Vosk cannot transcribe short commands accurately, nothing downstream works. This stage is validated before any app control logic is written.

| Component | What it delivers |
|---|---|
| hotkey.py | Global Ctrl+Space (Windows/Linux) and Cmd+Shift+Space (macOS) registration |
| voiceEngine.py | Vosk model loading, microphone capture, text output |
| audioOutput.py | pyttsx3 queue, basic spoken confirmation |
| UI (PyQt6) | Frameless center-screen window, visual waveform during listening |

Stage 1 is validated when: pressing the hotkey opens the window, speaking "open chrome" returns the exact string "open chrome" in the console, and speaking again after pressing the hotkey again cancels listening — on all three platforms.

---

### Stage 2 — App Discovery and Control

*The goal: prove that the application can find, open, focus, and close any installed application on all three platforms using only the app's display name.*

This stage introduces the display-name-to-process-name mapping system — the core of reliable app control. The mapping dictionary is built and tested against the 20 most commonly installed developer applications on each platform before any user-facing feature is enabled.

| Component | What it delivers |
|---|---|
| appScanner.py | Platform-specific app discovery with 30-minute refresh cache |
| appController.py | Open, focus, and close apps via platform-appropriate system calls |
| intentParser.py | OPEN and CLOSE intent detection with ambiguity rules |
| Name mapping dictionary | Display name to process name for top 20 developer apps per platform |

Stage 2 is validated when: saying "open chrome" opens Chrome, saying "open chrome" again when Chrome is running brings it to the foreground, and saying "close chrome" terminates the Chrome process — on all three platforms.

---

### Stage 3 — Browser Tab Control

*The goal: prove that the application can open a URL in a new browser tab and close specific tabs by site name without closing the browser.*

This stage implements the CDP connection to Chromium-based browsers. It is the most technically complex stage in Version 1 and is developed separately from app control to isolate its complexity.

| Component | What it delivers |
|---|---|
| tabController.py | CDP connection via pychrome, tab listing, tab matching, tab closing |
| intentParser.py | Website vs app disambiguation rule, "tab" keyword detection |
| Browser launch wrapper | Opens Chrome/Edge/Brave with --remote-debugging-port=9222 |

Stage 3 is validated when: saying "open youtube.com" opens YouTube in a new tab, saying "close YouTube" closes all YouTube tabs without closing the browser, and the fallback warning plays correctly when CDP is unavailable — on all three platforms.

---

### Stage 4 — Error Handling and Edge Cases

*The goal: make every failure mode produce a clear, spoken response rather than a crash or silent failure.*

This stage does not add new features. It adds robustness to every module built in Stages 1 through 3.

| Failure Mode | Response |
|---|---|
| Command not understood | "Command not understood, try again" |
| App not found in list | "App not found" |
| App already running | Brings window to front, no error |
| App already closed | "App is already closed" |
| Website tab not found | "No open tab found for that site" |
| CDP unavailable | "Cannot reach browser debug port, closing browser instead" |
| Hotkey conflict detected | Startup notification with instructions |
| Vosk model missing | Startup error with download instructions |
| espeak not installed (Linux) | Startup prompt with install command |

Stage 4 is validated when: every failure mode in the table above produces its exact spoken response and the application remains running — on all three platforms.

---

### Stage 5 — Packaging and Distribution

*The goal: produce a single downloadable executable for each platform that a developer can run with no Python installation.*

| Platform | Tool | Output |
|---|---|---|
| Windows | PyInstaller | `UniversalLauncher-v1-windows.exe` |
| macOS | PyInstaller | `UniversalLauncher-v1-macos.app` |
| Linux | PyInstaller | `UniversalLauncher-v1-linux.AppImage` |

Stage 5 is validated when: the packaged executable launches in under 2 seconds, uses less than 150MB of RAM at idle, and passes every validation criterion from Stages 1 through 4 — on a clean machine with no Python installation.

---

## 3. Version 2 — Developer Edition

> **Version 2 goal:** Extend the stable V1 core with AI capabilities, custom script execution, voice command groups, and a full settings panel — targeting developers who want a programmable voice interface for their entire desktop environment.

Version 2 is built after Version 1 has been packaged and validated. No V2 feature is developed in parallel with V1. The V2 codebase inherits all V1 modules and extends them — it does not replace them.

---

### Stage 6 — AI Assistant and Human Voice

*The goal: allow users to ask any question and receive a GPT-4o answer spoken in a natural human voice via Sarvam AI.*

| Component | What it delivers |
|---|---|
| aiAssistant.py | GPT-4o API integration, fresh context per query, PC system data injection |
| humanVoice.py | Sarvam AI TTS REST call, pygame audio playback, pyttsx3 fallback |
| internetChecker.py | Connectivity check before every API call |
| intentParser.py (updated) | ASK intent detection alongside existing OPEN/CLOSE |

Internet dependency handling: if internet is unavailable, ASK intent returns "AI assistant requires internet connection" via pyttsx3. All other features continue working normally.

Stage 6 is validated when: asking "what is a kernel?" returns a GPT-4o answer spoken in Sarvam AI's voice, asking the same question with no internet returns the offline message in pyttsx3 voice, and all V1 features continue working correctly — on all three platforms.

---

### Stage 7 — Custom Script Execution

*The goal: allow users to upload Python and batch scripts, bind them to voice commands, and execute them silently in the background with spoken output.*

| Component | What it delivers |
|---|---|
| scriptManager.py | Script upload UI, commands.json read/write, binding management |
| scriptRunner.py | Silent subprocess execution, 30-second timeout, output capture |
| intentParser.py (updated) | RUN intent detection, commands.json lookup |
| audioOutput.py (updated) | Speak script return value if provided |

The `commands.json` file maps every voice command to a script path:

```json
{
  "run backup": "scripts/backup.py",
  "clean temp": "scripts/cleanup.bat",
  "deploy project": "scripts/deploy.py"
}
```

Failure handling: if a script raises an exception or exceeds the 30-second timeout, the launcher speaks "script failed" and continues running. The script process is terminated — the launcher process is never affected.

Stage 7 is validated when: uploading a script, binding it to "run test script," saying the command executes the script silently, the script's return value is spoken aloud, and a deliberately broken script causes "script failed" with no launcher crash — on all three platforms.

---

### Stage 8 — Settings Panel and Customization

*The goal: give developers full control over every configurable aspect of the launcher through a PyQt6 settings panel.*

| Setting | Options |
|---|---|
| Global hotkey | Any key combination |
| AI model | GPT-4o, GPT-4, GPT-3.5-turbo |
| AI system prompt | Free text, applied instantly |
| AI response length | Short / Detailed |
| Sarvam voice | Any available Sarvam voice ID |
| Sarvam language | English, Hindi, Tamil, Telugu, and others |
| OpenAI API key | Stored encrypted via Fernet |
| Sarvam API key | Stored encrypted via Fernet |
| Voice command groups | Named groups that open multiple apps in sequence |

Voice command groups allow commands like "gaming mode" to open Steam, Discord, and a browser tab simultaneously. Groups are defined in the settings panel and stored in `commands.json` alongside individual script bindings.

Stage 8 is validated when: every setting in the table above can be changed through the UI, changes apply without restarting the application, API keys are stored in encrypted form and never written as plain text — on all three platforms.

---

### Stage 9 — V2 Packaging and Distribution

*The goal: produce a separate V2 executable for each platform, distinct from the V1 release.*

| Platform | Output |
|---|---|
| Windows | `UniversalLauncher-v2-developer-windows.exe` |
| macOS | `UniversalLauncher-v2-developer-macos.app` |
| Linux | `UniversalLauncher-v2-developer-linux.AppImage` |

Stage 9 is validated when: the V2 executable passes every V1 validation criterion plus every V2 validation criterion — on a clean machine with no Python installation.

---

## 4. What Is Never Built

Some features were considered and explicitly ruled out. They are documented here to prevent them from being re-raised without context.

| Feature | Reason Not Built |
|---|---|
| Auto-update system | Adds distribution infrastructure complexity with no user benefit in V1/V2 |
| Command history log | Adds privacy concerns with no meaningful productivity benefit |
| Wake word activation | Always-listening mode creates privacy concerns and battery drain |
| Firefox tab control | Firefox does not use CDP — separate protocol adds disproportionate complexity |
| Intermediate AI-only version | AI on an unstable core produces an unstable AI launcher — skipped deliberately |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — application not yet built*
*This document will be versioned, dated, and updated as the architecture evolves. No silent edits.*
