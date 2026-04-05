# 01 — Project Overview
### What Universal AI Launcher is, why it exists, and what this repository contains

---

## 1. Introduction — What This Project Is

Every developer's desktop is a graveyard of open windows, scattered shortcuts, and repeated mouse clicks. Switching between tools, opening browsers, closing applications, and running scripts are all manual, mouse-dependent actions that interrupt flow dozens of times a day. No existing launcher solves this completely — they either require typing, lack voice control, ignore cross-platform parity, or bolt AI on top of a fragile foundation.

Universal AI Launcher is a voice-controlled desktop application built natively for Windows, macOS, and Linux. The user presses a single hotkey, speaks a command, and the application executes it — opening apps, closing browser tabs, running scripts, or answering questions — then responds with an audio confirmation. The entire critical path functions offline. AI features are additive, not required.

This is not a wrapper around a web app. It is not an Electron application running in a hidden browser. It is a native Python desktop application compiled into a standalone executable for each platform, with no runtime dependencies required from the end user.

---

### What Makes This Different

Most launchers are search tools. They find things. Universal AI Launcher **controls** things. The distinction matters — finding Chrome in a search bar and actually opening it, closing a specific YouTube tab without killing the browser, or running a Python script on voice command are fundamentally different operations that require fundamentally different architecture.

Three decisions separate this project from everything else in the space:

**Voice-first, not voice-added.** The entire interaction model is built around voice from the ground up. The hotkey activates the microphone. The microphone feeds an offline speech engine. The speech engine feeds an intent parser. Every component was designed for this flow — not retrofitted to support it.

**Tab-aware browser control.** When a user says "close YouTube," the application closes the YouTube tab — not the browser. This requires connecting to the browser's debug protocol, not just killing a process. No other open-source launcher implements this correctly.

**Platform-separated codebases.** Windows, macOS, and Linux each have their own implementation for app scanning, process management, hotkey registration, and browser control. Shared logic lives in a shared module. Nothing is cross-platform by assumption — everything is cross-platform by deliberate implementation.

---

### Who This Is For

Universal AI Launcher is built for developers. Specifically, developers who spend their working day switching between tools, running scripts, and managing browser sessions — and who want to do all of it without touching the mouse. The Developer Edition extends this further, allowing users to upload their own scripts and bind them to any voice command, turning the launcher into a fully programmable voice interface for the desktop.

---

### What This Repository Contains

This repository is the complete theoretical and architectural foundation of Universal AI Launcher. It documents every design decision, every module, every platform-specific implementation detail, and every known failure mode with its solution — before a single line of production code is written.

When the application is built, it will be released as a versioned GitHub Release attached to this repository. The documentation here will remain the authoritative reference for how and why the system works the way it does.

---

## 2. The Problem This Solves

### The Mouse Dependency Problem

Every existing launcher — Spotlight, PowerToys Run, Albert, Rofi — reduces mouse usage but does not eliminate it. They require the user to type. Typing is faster than clicking but it is still a manual, attention-consuming input. Voice commands require nothing except speech — the hands stay on the keyboard or away from the desk entirely.

> **Why it persists:** Building reliable offline voice recognition into a desktop app requires integrating a full speech model, managing audio input hardware, handling noise, and mapping imprecise spoken words to precise system commands. Most launcher projects treat this as out of scope.

---

### The "Close Everything" Problem

Existing launchers can open applications. Almost none can close them intelligently. When a user says "close YouTube," the correct action is to close the YouTube browser tab — not terminate the Chrome process. Killing the process destroys every other tab, every session, and every piece of unsaved work in the browser. This distinction — tab versus application — requires the launcher to understand what type of thing is being closed and act accordingly.

> **Why it persists:** Closing a specific browser tab from outside the browser requires connecting to the browser's internal debug protocol. This is significantly more complex than calling a process kill command, and most launchers never attempt it.

---

### The Cross-Platform Assumption Problem

Most cross-platform desktop tools are cross-platform in name only. They use a lowest-common-denominator approach — typically Electron — that works everywhere but integrates nowhere. App scanning on Windows uses the registry and Start Menu shortcuts. On macOS it uses the Applications folder and Spotlight index. On Linux it uses `.desktop` files with Name and Exec fields. These are not interchangeable. A tool that ignores these differences will have unreliable app discovery on at least two of the three platforms.

> **Why it persists:** Building three separate implementations is more work than building one. Most projects choose one implementation and accept degraded behaviour on other platforms.

---

### The Scripting Gap

Developers run scripts constantly. Build scripts, deployment scripts, cleanup scripts, backup scripts. None of these are accessible by voice in any existing launcher. The closest thing is a custom shell alias — which still requires a terminal window and keyboard input. Universal AI Launcher's Developer Edition allows any `.py` or `.bat` script to be bound to a voice command and executed silently in the background, with the result spoken aloud.

> **Why it persists:** Script execution requires a sandboxed runtime, a binding system, a failure handler, and a way to surface output — four separate engineering problems that most launchers never address.

---

## 3. Version Structure

Universal AI Launcher ships in two versions with a clear progression between them.

**Version 1 — Core Launcher** establishes the complete voice-controlled desktop experience with no AI dependency. Every feature in V1 works entirely offline. This version proves the core architecture is sound before any external services are introduced.

**Version 2 — Developer Edition** builds on V1's stable foundation by adding GPT-4o for AI question answering, Sarvam AI for human-quality voice responses, custom script upload and binding, multi-app command groups, and a full settings panel with encrypted API key storage.

There is no intermediate version. The jump from V1 to V2 is intentional — AI features are added only after the core is proven, not built in parallel with it.

| Feature | V1 Core | V2 Developer |
|---|---|---|
| Global hotkey activation | ✅ | ✅ |
| Offline voice recognition | ✅ | ✅ |
| Open installed applications | ✅ | ✅ |
| Close running applications | ✅ | ✅ |
| Open websites in new tab | ✅ | ✅ |
| Close specific browser tabs | ✅ | ✅ |
| Robotic TTS feedback | ✅ | ✅ |
| Visual waveform indicator | ✅ | ✅ |
| GPT-4o AI assistant | ❌ | ✅ |
| Sarvam AI human voice | ❌ | ✅ |
| Custom script upload | ❌ | ✅ |
| Voice command groups | ❌ | ✅ |
| Settings and customization panel | ❌ | ✅ |
| Encrypted API key storage | ❌ | ✅ |

---

## 4. Platform Support

| Platform | App Scanning Method | Hotkey Library | Packaging Output |
|---|---|---|---|
| Windows | Registry + Start Menu `.lnk` | `keyboard` | `.exe` |
| macOS | `/Applications` folder + Spotlight | `pynput` | `.app` |
| Linux | `/usr/share/applications` `.desktop` files | `pynput` + `ydotool` | `.AppImage` |

Each platform has its own dedicated source directory. Shared logic — voice engine, intent parser, audio output — lives in a common module imported by all three.

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — application not yet built*
*This document will be versioned, dated, and updated as the architecture evolves. No silent edits.*
