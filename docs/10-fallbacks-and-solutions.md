# 10 — Fallbacks and Solutions
### Every known failure mode in Universal AI Launcher — the cause, the detection method, the exact solution, and the user-facing response

---

## 1. Introduction — Why This Document Exists

A production application is not defined by what it does when everything works. It is defined by what it does when something breaks. Universal AI Launcher has a non-negotiable requirement: no failure in any single module causes the application to crash, freeze, or produce a silent outcome. Every failure must produce a spoken or visual response that tells the user exactly what happened and, where applicable, what to do next.

This document is the authoritative reference for every known failure mode across all modules, all platforms, and both versions of the application. Each entry documents the failure precisely, explains why it happens structurally, specifies how it is detected, and defines the exact user-facing response. Developers extending or debugging the application should consult this document before adding any new error handling logic — the patterns here are the ones the codebase follows consistently.

---

## 2. Failure Severity Levels

Every failure in this document is classified at one of three severity levels.

**Critical** — the application cannot reach a functional state without resolving this failure. These failures are caught at startup and prevent the main window from appearing until resolved. Examples: Vosk model missing, microphone permission denied on macOS.

**Degraded** — the application reaches the main window and core features work, but a specific capability is unavailable. These failures are announced once at startup or at the moment the affected feature is first triggered. Examples: CDP unavailable, espeak not installed on Linux.

**Handled** — the application handles the failure silently or with a brief spoken notification and continues operating normally. These are runtime failures that affect a single command and do not impact any subsequent command. Examples: app not found, script timeout, Sarvam API rate limit.

---

## 3. Startup Failures — Critical

These failures are detected before the main window appears. The application does not proceed until each is resolved.

---

### Failure 1 — Vosk Model Missing

**Severity:** Critical — all platforms

**What the user experiences:** The application launches and immediately displays an error screen instead of the main window. Voice recognition is completely unavailable.

**Why it happens:** The Vosk speech recognition model is a large file (500MB to 2GB depending on the selected model) that must be present at a specific path relative to the application executable. If the model was not included in the packaged build, was deleted after installation, or the path is misconfigured, Vosk raises a `ValueError` during initialisation.

**Detection:** At startup, the application checks for the model directory before calling any Vosk API. The check is a simple `os.path.exists()` against the expected model path — no Vosk code runs until this check passes.

**User-facing response:** Error screen displays: "Voice model not found. Please re-download the application from the official release page." The application exits after the user acknowledges the message.

**Prevention:** PyInstaller build scripts include the model directory via `--add-data`. Build validation scripts verify the model is present in the `dist/` output before packaging is considered complete.

> **Note:** This failure should never occur in a correctly built release. If it occurs in production, it indicates a build process failure, not a user environment issue.

---

### Failure 2 — Microphone Permission Denied (macOS)

**Severity:** Critical — macOS only

**What the user experiences:** The application detects that microphone access has been denied in System Settings and displays a permission instruction screen instead of the main window.

**Why it happens:** macOS requires explicit user consent for microphone access. If the user previously denied consent, or if the application's bundle identifier changed between versions (invalidating a previous grant), access is unavailable until manually re-enabled in System Settings.

**Detection:** On startup, the application calls `AVCaptureDevice.authorizationStatus_(AVMediaTypeAudio)` via `pyobjc`. A status of `AVAuthorizationStatusDenied` or `AVAuthorizationStatusRestricted` triggers the error screen.

**User-facing response:** Instruction screen displays: "Microphone access is required. Open System Settings → Privacy and Security → Microphone and enable Universal AI Launcher." A button labelled "Open System Settings" opens the correct pane directly. The application waits on this screen indefinitely until the user grants access and restarts.

---

### Failure 3 — Accessibility Permission Denied (macOS)

**Severity:** Critical — macOS only

**What the user experiences:** The application detects that Accessibility permission has not been granted and displays a permission instruction screen.

**Why it happens:** macOS requires Accessibility permission for any application that registers global hotkeys or controls other application windows. Without it, the hotkey silently fails to register and `AppleScript` window control operations fail.

**Detection:** On startup, the application calls `ApplicationServices.AXIsProcessTrusted()`. If it returns `False`, the error screen is shown.

**User-facing response:** Instruction screen displays: "Accessibility access is required for hotkey and app control. Open System Settings → Privacy and Security → Accessibility, unlock with your password, and enable Universal AI Launcher." A button labelled "Open System Settings" opens the correct pane. The application waits on this screen until permission is granted and the application is restarted.

---

### Failure 4 — espeak Not Installed (Linux)

**Severity:** Critical — Linux only

**What the user experiences:** The application detects that `espeak-ng` is not installed and displays an installation instruction screen instead of the main window.

**Why it happens:** `pyttsx3` on Linux requires `espeak` or `espeak-ng` as its underlying TTS engine. Neither is installed by default on most Linux distributions. Without it, `pyttsx3` initialises silently but produces no audio — a failure mode that is impossible to diagnose without checking for the dependency explicitly.

**Detection:** On startup, the application runs `subprocess.run(["which", "espeak-ng"], capture_output=True)` and checks the return code. If `espeak-ng` is not found, `which espeak` is tried as a fallback. If neither is found, the error screen is shown.

**User-facing response:** Instruction screen displays the install command for the detected Linux distribution:

| Distribution | Displayed Command |
|---|---|
| Ubuntu / Debian | `sudo apt install espeak-ng` |
| Fedora / RHEL | `sudo dnf install espeak-ng` |
| Arch Linux | `sudo pacman -S espeak-ng` |
| Unknown | `sudo apt install espeak-ng` (Ubuntu shown as default) |

The application exits after displaying the command. After installation, the user relaunches and the check passes silently.

---

### Failure 5 — Hotkey Registration Conflict

**Severity:** Degraded — all platforms

**What the user experiences:** The application starts normally but displays a startup notification: the hotkey could not be registered because another application has claimed the same combination.

**Why it happens:** On Windows, Input Method Editors (IMEs) frequently claim `Ctrl+Space`. On macOS, Spotlight owns `Cmd+Space`. On Linux, desktop environments vary. The `keyboard` library on Windows raises a `ValueError` if registration fails. `pynput` on macOS and Linux raises an `InvalidKeyException` or returns without error but fails to fire — detection requires an active registration check.

**Detection:** Registration is attempted and the result is verified by sending a synthetic test event within a 500ms window. If no event is received, registration is considered failed.

**User-facing response:** Startup notification displays: "The hotkey [Ctrl+Space] is already claimed by another application. In the Developer Edition settings, you can reassign the hotkey to any available combination." In Version 1, the notification advises the user to close the conflicting application. Core features remain available — only hotkey activation is affected.

---

## 4. Voice and Input Failures — Handled

These failures occur at runtime during normal command processing. Each is handled without affecting subsequent commands.

---

### Failure 6 — Low Confidence Transcription

**What the user experiences:** The user speaks a command. The launcher responds: "Command not understood, try again."

**Why it happens:** Vosk assigns a confidence score to every transcription. Short commands — one or two words — in noisy environments produce low-confidence scores. Background speech, microphone feedback, and accented speech patterns the model has not seen in training all reduce confidence.

**Detection:** Every Vosk result includes a `conf` field per word. If the average word confidence across the transcription falls below 0.75, the result is discarded before reaching the Intent Parser.

**User-facing response:** "Command not understood, try again." The microphone remains ready — the user does not need to press the hotkey again.

---

### Failure 7 — Unknown Intent

**What the user experiences:** The user speaks a command that does not contain any recognised intent keyword. The launcher responds: "Command not understood, try again."

**Why it happens:** The Intent Parser could not classify the spoken text as OPEN, CLOSE, RUN, or ASK. This typically happens when the user speaks something ambiguous, uses an unrecognised trigger word, or the Vosk transcription captures background noise as words.

**Detection:** The Intent Parser returns an UNKNOWN intent type when no trigger keyword is found.

**User-facing response:** "Command not understood, try again."

---

### Failure 8 — App Not Found in Scanner List

**What the user experiences:** The user says "open [app name]." The launcher responds: "App not found."

**Why it happens:** The spoken app name does not match any display name in the App Scanner's cache — either because the application is not installed, the name was spoken in a form the fuzzy matcher could not resolve, or the app was installed after the last cache refresh.

**Detection:** The App Scanner returns `None` from the name lookup. The App Controller checks for `None` before attempting any system call.

**User-facing response:** "App not found."

---

### Failure 9 — App Already Running (Open Command)

**What the user experiences:** The user says "open [app]" when the app is already open. The window comes to the foreground. The launcher speaks "Switched to [app name]."

**Why it happens:** `psutil.process_iter()` finds the process in the running process list before the open command is executed. This is correct behaviour — not a failure in the traditional sense — but it must be handled distinctly from a fresh open.

**Detection:** `psutil` returns the process before `subprocess.Popen()` is called.

**User-facing response:** "Switched to [app name]." The window is raised to the foreground using the platform-appropriate method.

---

### Failure 10 — App Already Closed (Close Command)

**What the user experiences:** The user says "close [app]" when the app is not running. The launcher responds: "App is already closed."

**Why it happens:** `psutil.process_iter()` finds no matching process before the close command is executed.

**Detection:** The App Controller checks `psutil` before any termination call. If no process is found, it returns the "already closed" response immediately.

**User-facing response:** "App is already closed."

---

### Failure 11 — CDP Connection Unavailable

**What the user experiences:** The user says "close [website]." The launcher announces: "Cannot reach browser debug port. Closing browser window instead." The entire browser window closes.

**Why it happens:** The browser was opened manually without the `--remote-debugging-port=9222` flag. The Tab Controller attempts a connection to `http://localhost:9222` and receives a connection refused error.

**Detection:** `requests.get("http://localhost:9222/json", timeout=1)` raises a `ConnectionRefusedError` or times out.

**User-facing response:** "Cannot reach browser debug port. Closing browser window instead." The browser is then closed using `taskkill` (Windows), `pkill` (macOS/Linux). The user is warned before the wider action is taken — they are never surprised.

---

### Failure 12 — No Matching Browser Tab Found

**What the user experiences:** The user says "close [site]." The launcher responds: "No open tab found for that site."

**Why it happens:** The Tab Controller connects to the browser via CDP successfully but finds no tab whose URL or title matches the spoken target. The user may have already closed the tab, misspoken the site name, or the site may be open in a non-Chromium browser not monitored by CDP.

**Detection:** The Tab Controller iterates all tabs returned by CDP and finds zero matches against the target string.

**User-facing response:** "No open tab found for that site."

---

## 5. Script Execution Failures — Handled (Developer Edition Only)

---

### Failure 13 — No Script Bound to Command

**What the user experiences:** The user says "run [command]." The launcher responds: "No script bound to that command."

**Why it happens:** The spoken command after the "run" trigger word does not match any key in `commands.json`.

**Detection:** The Intent Parser performs a dictionary lookup on `commands.json` and receives `None`.

**User-facing response:** "No script bound to that command."

---

### Failure 14 — Script Execution Failure

**What the user experiences:** The user triggers a script. After a moment, the launcher responds: "Script failed."

**Why it happens:** The script raised an unhandled exception, exited with a non-zero return code, or could not be found at the path stored in `commands.json` — for example, because the file was moved or deleted after the binding was created.

**Detection:** The Script Runner checks the child process exit code. Any non-zero code is treated as a failure. The stderr output is captured and written to the log file.

**User-facing response:** "Script failed." The launcher continues running normally. The full error output is available in the log file for debugging.

---

### Failure 15 — Script Timeout

**What the user experiences:** The user triggers a script that runs for more than 30 seconds. The launcher responds: "Script timed out."

**Why it happens:** The script contains an infinite loop, a blocking network call, or a long-running operation that exceeds the enforced 30-second limit. The Script Runner terminates the child process.

**Detection:** The Script Runner uses `subprocess.run()` with `timeout=30`. A `subprocess.TimeoutExpired` exception triggers the termination sequence.

**User-facing response:** "Script timed out." SIGTERM is sent to the child process, followed by SIGKILL after 2 seconds if it does not exit. The launcher continues running normally.

---

## 6. AI Layer Failures — Handled (Developer Edition Only)

---

### Failure 16 — No Internet Connection

**What the user experiences:** The user asks an AI question. The launcher responds: "AI assistant requires internet connection." All Version 1 features continue working normally.

**Detection:** `requests.get("https://1.1.1.1", timeout=2)` raises a `requests.exceptions.RequestException`.

**User-facing response:** "AI assistant requires internet connection." Spoken via pyttsx3.

---

### Failure 17 — Invalid OpenAI API Key

**What the user experiences:** The user asks an AI question. The launcher responds: "AI assistant API key is invalid."

**Detection:** OpenAI API returns HTTP 401.

**User-facing response:** "AI assistant API key is invalid." Spoken via pyttsx3. The user is directed to the settings panel to update the key.

---

### Failure 18 — OpenAI Rate Limit

**What the user experiences:** The user asks an AI question. The launcher responds: "AI assistant is busy. Try again in a moment."

**Detection:** OpenAI API returns HTTP 429.

**User-facing response:** "AI assistant is busy. Try again in a moment." Spoken via pyttsx3.

---

### Failure 19 — OpenAI Service Unavailable

**What the user experiences:** The user asks an AI question. The launcher responds: "AI assistant is unavailable."

**Detection:** OpenAI API returns HTTP 5xx or the request times out after 10 seconds.

**User-facing response:** "AI assistant is unavailable." Spoken via pyttsx3.

---

### Failure 20 — Sarvam API Failure (Any Reason)

**What the user experiences:** The GPT-4o answer is spoken in the robotic pyttsx3 voice instead of the Sarvam human voice. No error message is spoken.

**Why it happens:** Sarvam AI returned an error for any reason — invalid key, rate limit, service down, or network timeout. The Human Voice module catches all Sarvam exceptions under a single handler and falls back immediately.

**Detection:** Any exception or non-200 response from the Sarvam API call.

**User-facing response:** Silent fallback to pyttsx3. The GPT-4o answer is delivered correctly — only the voice quality degrades.

---

## 7. Complete Failure Reference Table

| # | Failure | Severity | Platform | User-Facing Response |
|---|---|---|---|---|
| 1 | Vosk model missing | Critical | All | Error screen with re-download instruction |
| 2 | Microphone permission denied | Critical | macOS | Permission instruction screen |
| 3 | Accessibility permission denied | Critical | macOS | Permission instruction screen |
| 4 | espeak not installed | Critical | Linux | Install command for detected distro |
| 5 | Hotkey registration conflict | Degraded | All | Startup notification |
| 6 | Low confidence transcription | Handled | All | "Command not understood, try again" |
| 7 | Unknown intent | Handled | All | "Command not understood, try again" |
| 8 | App not found | Handled | All | "App not found" |
| 9 | App already running | Handled | All | "Switched to [app]" + focus window |
| 10 | App already closed | Handled | All | "App is already closed" |
| 11 | CDP unavailable | Handled | All | Warning spoken, then browser closed |
| 12 | No matching tab | Handled | All | "No open tab found for that site" |
| 13 | No script bound | Handled | V2 | "No script bound to that command" |
| 14 | Script execution failure | Handled | V2 | "Script failed" |
| 15 | Script timeout | Handled | V2 | "Script timed out" |
| 16 | No internet | Handled | V2 | "AI assistant requires internet connection" |
| 17 | Invalid OpenAI key | Handled | V2 | "AI assistant API key is invalid" |
| 18 | OpenAI rate limit | Handled | V2 | "AI assistant is busy. Try again in a moment" |
| 19 | OpenAI service down | Handled | V2 | "AI assistant is unavailable" |
| 20 | Sarvam API failure | Handled | V2 | Silent fallback to pyttsx3 voice |

Every failure in this table has a named response. There are no silent failures, no crashes, and no frozen states in this specification.

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — failure handling not yet implemented*
*This document will be versioned, dated, and updated as new failure modes are discovered during implementation. No silent edits.*
