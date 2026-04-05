# 04 — How It Works
### The complete operational flow of Universal AI Launcher — every step, every decision, every handoff

---

## 1. Overview

Understanding Universal AI Launcher requires tracing a command from the moment the user presses the hotkey to the moment the spoken confirmation ends. This document does that for every command type the application supports. No steps are skipped. Every module that participates is named at the exact point it acts.

The application supports four command types: **OPEN** (launch an app or website), **CLOSE** (terminate an app or close browser tabs), **RUN** (execute a user script), and **ASK** (query the AI assistant). Each follows a shared input pipeline and then branches into its own execution path.

---

## 2. The Shared Input Pipeline

Every command — regardless of type — passes through the same three steps before reaching its specific handler.

---

### Step 1 — Hotkey Activation

The user presses the global hotkey. On Windows and Linux this is `Ctrl+Space`. On macOS this is `Cmd+Shift+Space` (avoiding the Spotlight conflict on `Cmd+Space`).

The **Hotkey** module detects the key combination at the system level — the launcher does not need to be in focus. The module fires an activation event that triggers two simultaneous actions: the launcher window appears at the center of the screen, and the **Voice Engine** begins listening.

Pressing the hotkey a second time fires a cancel event: the **Voice Engine** stops listening and the window hides without executing any command.

---

### Step 2 — Voice Capture and Transcription

The **Voice Engine** opens the microphone and feeds the audio stream to the Vosk speech recognition model running locally. The model processes the stream continuously until it detects the end of an utterance — a pause in speech indicating the command is complete.

The Vosk model applies a minimum confidence threshold. If the transcribed text does not meet the threshold — meaning Vosk is not sufficiently certain about what was said — the Voice Engine discards the result and speaks "command not understood, try again" without passing anything downstream.

If the confidence threshold is met, the Voice Engine returns a clean lowercase text string to the **Intent Parser**. The microphone closes. The waveform animation stops.

---

### Step 3 — Intent Classification

The **Intent Parser** receives the text string and performs two operations: intent detection and target extraction.

Intent detection looks for trigger keywords:

| Keyword detected | Intent assigned |
|---|---|
| "open", "launch", "start" | OPEN |
| "close", "kill", "shut" | CLOSE |
| "run", "execute" | RUN |
| "what", "how", "why", "who", "when", question structure | ASK |
| None of the above | UNKNOWN |

UNKNOWN intent immediately triggers "command not understood, try again" via the **Audio Output** module. No further processing occurs.

Target extraction removes the intent keyword from the string and treats the remainder as the target name. "open chrome" becomes target "chrome". "close YouTube" becomes target "YouTube". "run backup" becomes target "backup".

The Intent Parser then applies disambiguation rules to the target before routing. These rules are documented in the sections below.

---

## 3. OPEN Command Flow

The user says: *"open chrome"* or *"open youtube.com"*

---

### Disambiguation — App or Website?

The **Intent Parser** checks the target against two lists:

1. **Known domain patterns** — targets containing `.com`, `.org`, `.io`, `.dev`, `.net`, or matching a curated list of well-known site names (youtube, github, google, twitter, etc.) are classified as websites
2. **Installed app list** — targets not matching the domain patterns are checked against the scanned app list

If the target matches a known domain pattern, it routes to the **Tab Controller** regardless of whether an app with the same name exists. "open google" routes to google.com, not to a Google app.

If the target matches a known app name, it routes to the **App Controller**.

If the target matches neither, the application speaks "app not found."

---

### OPEN — App Path

The **App Controller** receives the target name and looks it up in the display-name-to-process-name mapping dictionary. This dictionary maps what the user says to the actual system identifier of the application.

Example mappings:
```
"chrome"          → "chrome.exe" (Windows) / "Google Chrome" (macOS) / "google-chrome" (Linux)
"visual studio"   → "devenv.exe" (Windows) / "Visual Studio" (macOS) / "code" (Linux)
"discord"         → "Discord.exe" / "Discord" / "discord"
```

The App Controller then checks if the process is already running using **psutil**. If the process is running, the App Controller brings the window to the foreground using the platform-appropriate method — `win32gui` on Windows, AppleScript on macOS, `xdotool` on Linux. It does not open a second instance.

If the process is not running, the App Controller launches it using `subprocess` on Windows and Linux, and the `open` command on macOS.

The **Audio Output** module speaks "Opening [app name]" or "Switched to [app name]."

---

### OPEN — Website Path

The **Tab Controller** receives the target URL or site name. It resolves partial names to full URLs: "youtube" becomes "https://youtube.com", "github" becomes "https://github.com".

The Tab Controller checks if a Chromium browser is available with an active CDP connection on port 9222. If a CDP connection is available, it opens the URL as a new tab in the existing browser session.

If no CDP connection is available — meaning no browser is currently open with the debug port flag — the Tab Controller launches the default browser with the `--remote-debugging-port=9222` flag and opens the URL. This ensures the debug port is available for future close commands.

The **Audio Output** module speaks "Opening [site name]."

---

## 4. CLOSE Command Flow

The user says: *"close chrome"* or *"close YouTube"*

---

### Disambiguation — App or Tab?

The **Intent Parser** applies the same domain pattern check used in the OPEN flow. If the target matches a known domain or site name, the command routes to the **Tab Controller** for tab closing. If the target matches a known app name, it routes to the **App Controller** for process termination.

The word "tab" in the command forces routing to the **Tab Controller** regardless of the target name.

---

### CLOSE — App Path

The **App Controller** checks if the target process is currently running using **psutil**.

If the process is not running, the **Audio Output** module speaks "App is already closed." No further action is taken.

If the process is running, the App Controller attempts graceful termination first — sending a terminate signal and waiting up to 3 seconds for the process to exit. If the process does not exit within 3 seconds, the App Controller sends a force-kill signal.

On Windows, graceful termination uses `taskkill`. Force kill uses `taskkill /F`.
On macOS, graceful termination uses `pkill` with `osascript` quit command. Force kill uses `kill -9`.
On Linux, graceful termination uses `pkill`. Force kill uses `kill -9`.

The **Audio Output** module speaks "Closed [app name]."

---

### CLOSE — Tab Path

The **Tab Controller** connects to the browser via CDP on port 9222 and retrieves the full list of open tabs. It matches each tab's title and URL against the target name using fuzzy matching — a tab whose URL contains "youtube.com" matches the target "YouTube".

All matching tabs are closed. If three YouTube tabs are open, all three are closed.

If no matching tabs are found, the **Audio Output** module speaks "No open tab found for that site."

If the CDP connection is unavailable — meaning the browser was opened manually without the debug port flag — the Tab Controller announces: "Cannot reach browser debug port. Closing browser window instead." It then closes the entire browser window. This behaviour is announced before it happens — the user is never surprised by a wider close than they requested.

The **Audio Output** module speaks "Closed [site name] tabs" on success.

---

## 5. RUN Command Flow (Developer Edition Only)

The user says: *"run backup"* or *"execute deploy script"*

The **Intent Parser** extracts the target name — "backup" or "deploy script" — and looks it up in `commands.json`. If no binding exists for that name, the **Audio Output** module speaks "No script bound to that command."

If a binding exists, the **Script Runner** receives the script path. It launches the script as a child process using `subprocess` with:
- Silent execution — no terminal window opens
- A 30-second timeout — if the script does not complete within 30 seconds, it is terminated
- Output capture — anything the script prints to stdout is captured

If the script completes successfully and produced output, the **Audio Output** module speaks the captured output.

If the script raises an exception or is terminated by the timeout, the **Audio Output** module speaks "Script failed." The launcher continues running normally — the script failure never affects the launcher process.

---

## 6. ASK Command Flow (Developer Edition Only)

The user says: *"what is a binary tree"* or *"how much RAM do I have"*

The **Intent Parser** classifies the command as ASK and passes the full question string to the **AI Assistant** module.

---

### PC Questions vs General Questions

The **AI Assistant** checks whether the question contains PC-related keywords: "RAM", "storage", "disk", "battery", "CPU", "memory", "processor", "drive". If a PC keyword is detected, the module collects system data using **psutil** — current RAM usage, total RAM, available disk space, CPU model — and injects it into the GPT-4o context as a system message. GPT-4o then answers the question using real data from the user's machine.

For general questions with no PC keywords, the question is sent to GPT-4o directly with no system context injection.

---

### Internet Availability Check

Before every GPT-4o call, the **AI Assistant** checks internet connectivity. If the connection check fails, the module does not attempt the API call. The **Audio Output** module speaks "AI assistant requires internet connection" using pyttsx3. All other launcher features continue working normally.

---

### Response and Voice Output

The GPT-4o response is passed to the **Human Voice** module. The Human Voice module calls the Sarvam AI TTS REST API with the response text and the configured voice and language settings. Sarvam returns an audio file. The **Audio Output** module plays the audio file through the default speaker using pygame.

If the Sarvam API call fails — due to an invalid API key, a rate limit, or a network error — the Human Voice module falls back to pyttsx3 and speaks the GPT-4o response in the robotic TTS voice. The user receives the correct answer regardless of the voice quality.

---

## 7. Startup Sequence

When the application launches, it runs the following checks in order before the main window appears:

```
1. Check Vosk model exists at expected path
   → If missing: display error with download instructions, exit

2. Check hotkey can be registered
   → If conflict detected: display notification with alternative suggestion, continue

3. [Linux only] Check espeak is installed
   → If missing: display install prompt with command, exit

4. [macOS only] Request microphone permission
   → If denied: display permission guide, exit

5. [macOS only] Request accessibility permission
   → If denied: display permission guide, exit

6. Run app scanner on background thread
   → Build installed app cache

7. Check for available Chromium browsers
   → Build browser availability list for Tab Controller

8. Display main window
   → Ready to receive commands
```

Each check either resolves silently, displays a clear actionable message, or exits with instructions. The application never reaches the main window in a broken state.

---

## 8. Complete Command Reference

| User says | Intent | Handler | Outcome |
|---|---|---|---|
| "open chrome" | OPEN | App Controller | Chrome opens or focuses |
| "open youtube" | OPEN | Tab Controller | youtube.com opens in new tab |
| "open youtube.com" | OPEN | Tab Controller | youtube.com opens in new tab |
| "close chrome" | CLOSE | App Controller | Chrome process terminated |
| "close YouTube" | CLOSE | Tab Controller | All YouTube tabs closed |
| "close YouTube tab" | CLOSE | Tab Controller | All YouTube tabs closed |
| "run backup" | RUN | Script Runner | backup.py executes silently |
| "what is docker" | ASK | AI Assistant | GPT-4o answers via Sarvam voice |
| "how much RAM do I have" | ASK | AI Assistant | GPT-4o answers with real system data |
| [unrecognised] | UNKNOWN | Audio Output | "Command not understood, try again" |

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — application not yet built*
*This document will be versioned, dated, and updated as the architecture evolves. No silent edits.*
