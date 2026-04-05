# Flowcharts — Universal AI Launcher
### Reference document for all architecture and flow diagrams used throughout the repository

---

## Overview

This document describes every flowchart and diagram that belongs in this repository. Each entry specifies the filename, where it is referenced in the documentation, what it must show, and the exact content it should contain. When diagrams are produced — whether as PNG exports, SVG files, or embedded Mermaid — they are placed in this directory (`assets/flowcharts/`) and referenced from the relevant doc file.

---

## 1. Main Command Flow
**Filename:** `main-flow.png`
**Referenced in:** `README.md` (Figure 1), `docs/04-how-it-works.md`

**What it shows:** The complete pipeline from hotkey press to spoken confirmation, covering all four intent paths.

**Content:**

```
[User presses hotkey]
        ↓
[Launcher window appears]
[Microphone activates]
        ↓
[Voice Engine — Vosk transcribes speech]
        ↓
[Confidence check]
   Low → [Say "Command not understood"] → END
   Pass ↓
[Intent Parser classifies command]
        ↓
   ┌────┴────┬──────────┬──────────┐
 OPEN     CLOSE      RUN        ASK
   ↓         ↓         ↓          ↓
[App/Web  [App/Tab  [Script    [GPT-4o
 Handler]  Handler]  Runner]    Query]
   ↓         ↓         ↓          ↓
[Audio Output — spoken confirmation]
        ↓
[Window closes after 3 seconds]
```

---

## 2. OPEN Command Flow
**Filename:** `open-flow.png`
**Referenced in:** `docs/04-how-it-works.md`

**What it shows:** The full decision tree for OPEN commands — how the application distinguishes a website from an installed app and handles both paths.

**Content:**

```
[OPEN intent received]
        ↓
[Is target a known domain or site name?]
   YES → [Tab Controller]
            ↓
         [CDP available?]
            YES → [Open new tab in existing browser]
            NO  → [Launch browser with debug port, open URL]
         ↓
         [Say "Opening [site]"]

   NO  → [App Scanner lookup]
            ↓
         [App found in list?]
            NO  → [Say "App not found"] → END
            YES → [Is app already running?]
                     YES → [Focus window] → [Say "Switched to [app]"]
                     NO  → [Launch app]  → [Say "Opening [app]"]
```

---

## 3. CLOSE Command Flow
**Filename:** `close-flow.png`
**Referenced in:** `docs/04-how-it-works.md`

**What it shows:** The full decision tree for CLOSE commands — how the application decides between tab closing and process termination, and handles every state correctly.

**Content:**

```
[CLOSE intent received]
        ↓
[Is target a known site name OR does command contain "tab"?]
   YES → [Tab Controller]
            ↓
         [CDP available?]
            NO  → [Warn user] → [Close entire browser]
            YES → [List all open tabs]
                     ↓
                  [Any tabs match target?]
                     NO  → [Say "No open tab found for that site"]
                     YES → [Close all matching tabs]
                           [Say "Closed [site] tabs"]

   NO  → [App Controller]
            ↓
         [Is app currently running?]
            NO  → [Say "App is already closed"]
            YES → [Attempt graceful close]
                     ↓
                  [Exits within 3 seconds?]
                     YES → [Say "Closed [app]"]
                     NO  → [Force kill] → [Say "Closed [app]"]
```

---

## 4. RUN Command Flow (Developer Edition)
**Filename:** `run-flow.png`
**Referenced in:** `docs/04-how-it-works.md`, `docs/09-developer-edition.md`

**What it shows:** The script execution pipeline from voice command to spoken output, including timeout and failure handling.

**Content:**

```
[RUN intent received]
        ↓
[Look up command in commands.json]
        ↓
[Binding found?]
   NO  → [Say "No script bound to that command"] → END
   YES → [Script Runner launches child process]
            ↓
         [Script completes within 30 seconds?]
            NO  → [SIGTERM → wait 2s → SIGKILL]
                  [Say "Script timed out"] → END
            YES → [Exit code 0?]
                     NO  → [Log stderr] → [Say "Script failed"] → END
                     YES → [Capture stdout]
                              ↓
                           [Any output?]
                              NO  → END
                              YES → [Audio Output speaks stdout]
```

---

## 5. ASK Command Flow (Developer Edition)
**Filename:** `ask-flow.png`
**Referenced in:** `docs/04-how-it-works.md`, `docs/08-ai-layer.md`

**What it shows:** The full AI query pipeline from voice input to spoken answer, including PC data injection, internet check, and all fallback paths.

**Content:**

```
[ASK intent received]
        ↓
[Internet available?]
   NO  → [Say "AI assistant requires internet connection" via pyttsx3] → END
   YES → [Does question contain PC keywords?]
            YES → [Collect system data via psutil]
                  [Inject into GPT-4o system message]
            NO  → [No system context]
        ↓
[Send to GPT-4o]
        ↓
[API response received?]
   NO (401) → [Say "API key is invalid"]           → END
   NO (429) → [Say "AI assistant is busy"]         → END
   NO (5xx) → [Say "AI assistant is unavailable"]  → END
   YES      → [Response text to Human Voice module]
                  ↓
              [Call Sarvam AI TTS API]
                  ↓
              [Sarvam response received?]
                  YES → [Play audio via pygame]
                  NO  → [Fallback: speak via pyttsx3]
```

---

## 6. Startup Sequence
**Filename:** `startup-flow.png`
**Referenced in:** `docs/04-how-it-works.md`, `docs/10-fallbacks-and-solutions.md`

**What it shows:** The complete startup check sequence before the main window appears, including all platform-specific checks and their outcomes.

**Content:**

```
[Application launched]
        ↓
[Check Vosk model exists]
   FAIL → [Error screen: re-download instructions] → EXIT
   PASS ↓
[macOS only: Check microphone permission]
   FAIL → [Permission instruction screen] → WAIT
   PASS ↓
[macOS only: Check Accessibility permission]
   FAIL → [Permission instruction screen] → WAIT
   PASS ↓
[Linux only: Check espeak installed]
   FAIL → [Show install command for detected distro] → EXIT
   PASS ↓
[Attempt global hotkey registration]
   FAIL → [Startup notification: hotkey conflict] → CONTINUE
   PASS ↓
[Run App Scanner on background thread]
        ↓
[Check for available Chromium browsers]
        ↓
[Main window appears — ready to receive commands]
```

---

## 7. Architecture Layer Diagram
**Filename:** `architecture-layers.png`
**Referenced in:** `docs/02-architecture.md`

**What it shows:** The three-layer architecture of the application — Input, Processing, and Output — and which modules live in each layer.

**Content:**

```
┌─────────────────────────────────────────────────────┐
│                  LAYER 1 — INPUT                    │
│                                                     │
│   [Hotkey Listener] ──→ [Voice Engine (Vosk)]       │
│                                                     │
│   Outputs: clean text string                        │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│               LAYER 2 — PROCESSING                  │
│                                                     │
│   [Intent Parser]                                   │
│        ├──→ [App Controller]   (OPEN / CLOSE app)   │
│        ├──→ [Tab Controller]   (OPEN / CLOSE tab)   │
│        ├──→ [Script Runner]    (RUN — V2 only)      │
│        └──→ [AI Assistant]     (ASK — V2 only)      │
│                                                     │
│   Outputs: result + response text                   │
└───────────────────────────┬─────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────┐
│                LAYER 3 — OUTPUT                     │
│                                                     │
│   [Audio Output] ──→ pyttsx3 / Sarvam AI            │
│   [UI Renderer]  ──→ PyQt6 window + waveform        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 8. Version Comparison Diagram
**Filename:** `version-comparison.png`
**Referenced in:** `README.md`, `docs/01-overview.md`, `docs/03-version-roadmap.md`

**What it shows:** A visual side-by-side of V1 Core and V2 Developer Edition, showing the shared foundation and the additional layer in V2.

**Content:**

```
┌─────────────────────────────────────────────────────┐
│            V2 DEVELOPER EDITION                     │
│  ┌───────────────────────────────────────────────┐  │
│  │  AI Assistant (GPT-4o)                        │  │
│  │  Human Voice (Sarvam AI)                      │  │
│  │  Script Manager + Script Runner               │  │
│  │  Voice Command Groups                         │  │
│  │  Settings Panel + Encrypted Key Storage       │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │           V1 CORE LAUNCHER                    │  │
│  │  Global Hotkey    Voice Engine (Vosk)         │  │
│  │  App Scanner      App Controller              │  │
│  │  Tab Controller   Intent Parser               │  │
│  │  Audio Output     PyQt6 UI                    │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 9. Original Planning Flowcharts
**Filenames:** `planning-open-close-flow.png`, `planning-module-descriptions.png`
**Referenced in:** No documentation files — preserved for project history

**What they contain:** The original hand-drawn flowcharts created during the planning phase of this project. The first shows the open and close command flows with the web-vs-app distinction. The second explains the roles of each software identification and app identifier module. These diagrams were the foundation from which the full architecture was designed and are preserved in this directory as a record of the original design thinking.

---

## Production Note

The text diagrams in this document represent the logical content of each flowchart. When the application enters active development, these diagrams should be produced as proper visual assets using a diagramming tool — Excalidraw, draw.io, Mermaid, or Figma — and saved as PNG files at the filenames specified above. The text representations here are sufficient for documentation review and architecture validation before visual production begins.

---

*Document Version: 1.0 — April 2026*
*Status: Flowchart content specifications — visual assets not yet produced*
*This document will be updated as new diagrams are added. No silent edits.*
