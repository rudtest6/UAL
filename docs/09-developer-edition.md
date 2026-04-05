# 09 — Developer Edition
### The complete specification for Version 2 of Universal AI Launcher — custom scripts, command groups, settings, and deep customization

---

## 1. Introduction — What the Developer Edition Adds

The Developer Edition is Version 2 of Universal AI Launcher. It inherits every feature from Version 1 without modification and adds four capabilities that transform the launcher from a voice-controlled desktop tool into a fully programmable voice interface for the development environment.

Those four capabilities are: custom script execution triggered by voice commands, voice command groups that launch multiple applications simultaneously, a full settings panel for deep customisation of every configurable aspect of the launcher, and the AI assistant and human voice features documented in `08-ai-layer.md`. This document covers the first three — the script and customisation layer — in full.

---

## 2. Script Manager — Upload, Bind, and Execute Custom Scripts

### What It Is

The **Script Manager** allows users to upload any `.py` or `.bat` file and bind it to a spoken voice command. Once bound, saying that command causes the **Script Runner** to execute the script silently in the background. The script's output — anything printed to stdout — is captured and spoken aloud through the Audio Output module.

This turns the launcher into a programmable automation layer. A deployment script, a database backup, a git status check, a system cleanup — any repeatable developer task can become a voice command.

---

### The commands.json Structure

All script bindings are stored in `commands.json` in the launcher's data directory. The file is a flat JSON object mapping spoken command strings to script file paths. Both `.py` and `.bat` extensions are supported.

```json
{
  "run backup": "scripts/backup.py",
  "clean temp": "scripts/cleanup.bat",
  "deploy project": "scripts/deploy.py",
  "git status": "scripts/git_status.py",
  "start servers": "scripts/start_all_servers.bat"
}
```

The key is the exact spoken phrase the user says after the "run" or "execute" trigger word. The value is the path to the script file, relative to the launcher's scripts directory. Absolute paths are also accepted.

---

### The Script Manager UI

The Script Manager is accessible from the Developer Edition main window via a dedicated panel. It displays all current bindings in a list and provides controls to add, remove, and rename bindings.

Adding a script:
1. User clicks "Upload Script" — a file picker opens filtered to `.py` and `.bat` files
2. User selects the script file — it is copied to the launcher's `scripts/` directory
3. User types the voice command phrase they want to bind it to
4. User confirms — the binding is written to `commands.json` immediately

Removing a script: User selects a binding from the list and clicks "Remove." The binding is deleted from `commands.json`. The script file itself is not deleted — only the binding is removed.

---

### Script Runner — Execution Details

The **Script Runner** receives a script path from the Intent Parser and executes it as a child subprocess. Execution is completely silent — no terminal window opens, no console output is visible. The script runs in the background while the launcher remains fully responsive.

**Python scripts** are executed with the system Python interpreter: `python3 /path/to/script.py`. On Windows, `python` is used if `python3` is not available.

**Batch scripts** are executed with `cmd.exe /c /path/to/script.bat` on Windows. Batch scripts are not supported on macOS or Linux — on those platforms, a `.bat` binding silently speaks "batch scripts are not supported on this platform" and takes no action.

**Timeout enforcement:** Every script execution has a hard 30-second timeout. If the script does not complete within 30 seconds, the Script Runner sends SIGTERM to the child process, waits 2 seconds, then sends SIGKILL if the process is still alive. After termination, the launcher speaks "script timed out." The launcher process itself is unaffected.

**Failure handling:** If the script raises an exception or exits with a non-zero return code, the Script Runner captures the error output, speaks "script failed," and logs the error to the launcher's log file for debugging. The launcher continues running normally.

**Output capture:** Anything the script writes to `stdout` using `print()` is captured by the Script Runner. After the script exits successfully, the captured output is passed to the Audio Output module and spoken aloud. If the script produces no output, no confirmation is spoken beyond the initial "running [command name]."

---

#### Script Runner — Component Specification

**Special capabilities:**
- Executes `.py` and `.bat` files as isolated child processes with no shared state with the launcher
- Enforces a 30-second timeout on every execution with two-stage termination (SIGTERM then SIGKILL)
- Captures stdout for spoken output and stderr for log file recording
- Returns the launcher to full responsiveness immediately after launching the child process — the launcher does not wait for script completion before accepting the next command

**Operating rules:**
- The Script Runner never executes a script path that is not present in `commands.json` — it never runs arbitrary file paths from voice input
- The Script Runner never allows a script failure to propagate to the launcher process — all exceptions from child processes are caught and handled
- The Script Runner always logs the script path, start time, exit code, and any captured stderr to the log file, regardless of success or failure
- Batch scripts are never executed on macOS or Linux — the platform check occurs before any subprocess call

---

## 3. Voice Command Groups — Multi-App Activation

### What Command Groups Are

A voice command group is a named set of applications and websites that all open simultaneously when the user speaks the group's name. Groups are defined in the Developer Edition settings panel and stored in `commands.json` alongside individual script bindings.

A group called "gaming mode" might open Steam, Discord, and a specific browser tab. A group called "work setup" might open VS Code, Slack, a browser tab with the project board, and Spotify.

---

### Group Definition Structure

Command groups are stored in `commands.json` under a `groups` key:

```json
{
  "run backup": "scripts/backup.py",
  "groups": {
    "gaming mode": {
      "apps": ["Steam", "Discord"],
      "websites": ["https://twitch.tv"]
    },
    "work setup": {
      "apps": ["Visual Studio Code", "Slack", "Spotify"],
      "websites": ["https://linear.app", "https://github.com"]
    },
    "design mode": {
      "apps": ["Figma"],
      "websites": ["https://dribbble.com", "https://fonts.google.com"]
    }
  }
}
```

The `apps` array contains display names exactly as they appear in the App Scanner's list. The `websites` array contains full URLs. Both arrays are optional — a group can contain only apps, only websites, or both.

---

### Execution Behaviour

When the Intent Parser identifies a command that matches a group name, it passes the group definition to a dedicated **Group Runner** — a thin coordinator that calls the App Controller and Tab Controller in sequence for each item in the group. Apps are opened first, then websites. Each open call is independent — if one application fails to open, the remaining items continue opening. The launcher speaks "Setting up [group name]" at the start and "Done" when all items have been processed.

---

## 4. Settings Panel — Full Customisation

### Overview

The settings panel is a PyQt6 window accessible from the Developer Edition interface. Every configurable aspect of the launcher is exposed here. Changes apply immediately without requiring a restart — the launcher reads from its in-memory configuration object, and the settings panel updates that object directly. The updated configuration is written to `config.json` after every change.

---

### Hotkey Configuration

The user can assign any key combination as the global hotkey. The settings panel displays the current hotkey and provides a "Record new hotkey" button. When pressed, the next key combination the user types is captured and registered as the new hotkey. The old hotkey is deregistered before the new one is registered. If the new combination conflicts with a system shortcut, the settings panel displays a warning and retains the old hotkey.

---

### AI Model Configuration

The user can select the GPT model used for AI questions. Available options are `gpt-4o`, `gpt-4`, and `gpt-3.5-turbo`. The model selector is a dropdown. Changing the model takes effect on the next AI query — no restart required.

---

### AI System Prompt Configuration

The user can provide a custom system prompt that is prepended to every GPT-4o request. This controls the AI's personality, verbosity, and response style. The system prompt is a free-text field in the settings panel. Changes apply instantly — the next AI query uses the updated prompt. The default prompt instructs GPT-4o to keep responses concise and suitable for voice delivery.

---

### Sarvam Voice and Language Configuration

The user can configure the Sarvam AI voice ID and language code used for AI responses. The settings panel provides a text field for the voice ID and a dropdown for the language code. Sarvam-supported language codes include `en-IN` (English), `hi-IN` (Hindi), `ta-IN` (Tamil), `te-IN` (Telugu), `kn-IN` (Kannada), and others. Changes apply to the next AI response.

---

### API Key Management

The settings panel provides input fields for the OpenAI API key and the Sarvam API key. Both fields mask the key after entry — the full key is never displayed again after it is saved. Saving a key encrypts it immediately using the Fernet encryption described in `08-ai-layer.md`. A "Test key" button beside each field makes a minimal API call to verify the key is valid and displays "Key is valid" or "Key is invalid" in response.

---

### Complete Settings Reference

| Setting | Type | Default | Applies |
|---|---|---|---|
| Global hotkey | Key combination | Ctrl+Space (Win/Linux), Cmd+Shift+Space (macOS) | Immediately |
| GPT model | Dropdown | gpt-4o | Next AI query |
| AI system prompt | Free text | Concise voice-optimised prompt | Next AI query |
| Sarvam voice ID | Text field | meera | Next AI response |
| Sarvam language code | Dropdown | en-IN | Next AI response |
| OpenAI API key | Masked text field | Empty | Next AI query |
| Sarvam API key | Masked text field | Empty | Next AI response |

---

## 5. Developer Edition — Complete Feature Reference

| Feature | Available In | Notes |
|---|---|---|
| Global hotkey activation | V1 + V2 | Configurable in V2 |
| Offline voice recognition | V1 + V2 | Vosk, always offline |
| Open installed applications | V1 + V2 | Identical behaviour |
| Close running applications | V1 + V2 | Identical behaviour |
| Open websites in new tab | V1 + V2 | Identical behaviour |
| Close specific browser tabs | V1 + V2 | Identical behaviour |
| Robotic TTS feedback | V1 + V2 | pyttsx3, always available |
| Visual waveform | V1 + V2 | Identical behaviour |
| GPT-4o AI assistant | V2 only | Requires internet + API key |
| Sarvam AI human voice | V2 only | Requires internet + API key |
| pyttsx3 fallback for AI | V2 only | Automatic when Sarvam fails |
| Custom script upload | V2 only | .py and .bat |
| Script spoken output | V2 only | stdout captured and spoken |
| Voice command groups | V2 only | Defined in settings panel |
| Settings panel | V2 only | All configurable options |
| Encrypted API key storage | V2 only | Fernet + OS keychain |
| Custom hotkey | V2 only | Any key combination |
| Custom AI model | V2 only | gpt-4o, gpt-4, gpt-3.5-turbo |
| Custom AI system prompt | V2 only | Applies instantly |
| Custom Sarvam voice | V2 only | Any Sarvam voice ID |
| Custom Sarvam language | V2 only | Any Sarvam language code |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — Developer Edition not yet built*
*This document will be versioned, dated, and updated as the implementation evolves. No silent edits.*
