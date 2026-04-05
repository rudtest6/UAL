# 08 — AI Layer — Developer Edition
### Every design decision, integration detail, failure mode, and solution for the AI features in Universal AI Launcher Version 2

---

## 1. Introduction — What the AI Layer Is and When It Activates

The AI layer is not a replacement for the core launcher — it is an extension of it. Every feature in Version 1 continues to work exactly as documented when the AI layer is present. The AI layer adds two capabilities that Version 1 does not have: the ability to answer any question the user asks aloud, and the ability to respond in a natural human voice rather than a robotic TTS voice.

Both capabilities depend on internet connectivity and external API services. Neither is required for the launcher's primary function. The architecture guarantees that if internet is unavailable, if an API key is invalid, or if an external service is down, the Version 1 features continue operating without degradation. The AI layer fails gracefully — it never takes the core launcher down with it.

---

## 2. New Intent — ASK

The **Intent Parser** in Version 2 adds a fourth intent classification: ASK. This intent is triggered when the spoken command contains question words — "what," "how," "why," "who," "when," "where," "is," "can," "does," "tell me" — or when the command does not match any OPEN, CLOSE, or RUN pattern and contains more than three words. The three-word threshold prevents short unrecognised commands from being misclassified as questions.

The Intent Parser passes the full spoken text to the **AI Assistant** module unchanged — no keyword stripping is applied for ASK intent. The complete question is what GPT-4o needs to produce a useful answer.

---

## 3. AI Assistant — GPT-4o Integration

### What the AI Assistant Does

The **AI Assistant** module receives a question string from the Intent Parser, constructs a GPT-4o API request, and returns the model's response as a text string to the **Human Voice** module. The AI Assistant handles two types of questions differently: PC system questions and general questions.

---

### PC System Questions

When the question contains keywords related to the user's computer — "RAM," "memory," "storage," "disk," "CPU," "processor," "battery," "drive," "space" — the AI Assistant collects real-time system data using `psutil` before making the GPT-4o call. This data is injected into the API request as a system message so that GPT-4o can answer with accurate, machine-specific information rather than generic responses.

The system message contains:

```
System data for this user's machine:
- Total RAM: 16.0 GB
- Available RAM: 9.3 GB (58% free)
- CPU: Apple M2 Pro (12 cores)
- Total disk space: 512.0 GB
- Available disk space: 187.4 GB (37% free)
- Platform: macOS 14.3
```

With this context, a question like "how much storage do I have left?" receives an accurate answer rather than a generic explanation of how to check disk space.

---

### General Questions

For questions without PC keywords, the AI Assistant sends the question directly to GPT-4o with no system context. The conversation is stateless — every question is treated as a fresh query with no history from previous questions in the same session. This is a deliberate design decision: maintaining conversation history across voice sessions introduces complexity without meaningful benefit for the primary use case of quick factual questions.

---

### API Request Structure

```python
response = openai_client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "system",
            "content": system_prompt  # Either PC data or empty
        },
        {
            "role": "user",
            "content": question_text
        }
    ],
    max_tokens=300,  # Keep responses concise for voice delivery
    temperature=0.7
)
```

The `max_tokens` limit of 300 is intentional. Voice responses that are too long become difficult to follow. GPT-4o is instructed via the system prompt to keep answers concise and suitable for spoken delivery — avoiding lists, markdown, and formatting that does not translate to audio.

---

### Internet Availability Check

Before every GPT-4o call, the AI Assistant checks internet connectivity by attempting a connection to a reliable endpoint with a 2-second timeout. If the check fails, the AI Assistant does not attempt the API call — it immediately passes "AI assistant requires internet connection" to the **Audio Output** module using pyttsx3, then returns. No error is logged beyond this spoken notification.

```python
def is_internet_available() -> bool:
    try:
        requests.get("https://1.1.1.1", timeout=2)
        return True
    except requests.exceptions.RequestException:
        return False
```

---

### Libraries Used

| Library | Purpose |
|---|---|
| `openai` | GPT-4o API client |
| `psutil` | Collect system data for PC questions |
| `requests` | Internet connectivity check |

---

## 4. Human Voice — Sarvam AI TTS Integration

### Why Sarvam AI

The **Human Voice** module uses Sarvam AI's text-to-speech API to convert GPT-4o's text response into natural human-quality audio. Sarvam AI is chosen for three reasons: its voice quality is significantly more natural than pyttsx3, it supports English and major Indian languages in a single API, and its REST interface is straightforward to integrate without a dedicated SDK.

---

### API Call Structure

The Human Voice module makes a POST request to the Sarvam TTS endpoint with the response text, the configured voice ID, and the configured language code. The API returns an audio file — typically MP3 — which is written to a temporary file and played through the default speaker using `pygame`.

```python
response = requests.post(
    "https://api.sarvam.ai/text-to-speech",
    headers={
        "api-subscription-key": sarvam_api_key,
        "Content-Type": "application/json"
    },
    json={
        "inputs": [response_text],
        "target_language_code": "en-IN",  # Default: English
        "speaker": "meera",               # Default voice
        "speech_sample_rate": 22050,
        "enable_preprocessing": True
    }
)

audio_data = response.json()["audios"][0]
# Decode base64 audio and play via pygame
```

---

### Fallback to pyttsx3

If the Sarvam AI API call fails for any reason — invalid API key, rate limit exceeded, service unavailable, or network timeout — the Human Voice module falls back to pyttsx3 immediately. The GPT-4o response text is passed to the **Audio Output** module and spoken in the robotic pyttsx3 voice. The user receives the correct answer regardless of voice quality. No error message is spoken — the fallback is silent and transparent.

The fallback decision tree:

```
Sarvam API call attempted
→ Success: play Sarvam audio via pygame
→ Failure (any reason): speak via pyttsx3 immediately
```

---

### Language and Voice Configuration

In the Developer Edition settings panel, users can configure:

- **Voice:** Any Sarvam AI voice ID (default: "meera" for English)
- **Language:** Any Sarvam-supported language code (default: "en-IN" for English)
- **Speech sample rate:** 8000, 16000, or 22050 Hz (default: 22050)

Changes apply immediately — the next AI response uses the newly configured voice without requiring a restart.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `requests` | Sarvam AI TTS REST API call |
| `pygame` | Play the returned audio file through the default speaker |
| `tempfile` | Write audio response to a temporary file for playback |
| `base64` | Decode the base64-encoded audio data in the Sarvam response |

---

## 5. API Key Storage — Encrypted at Rest

Both the OpenAI API key and the Sarvam API key are stored encrypted on the user's machine. They are never stored as plain text in any configuration file, log file, or environment variable file.

The **Key Storage** module uses the `cryptography` library's Fernet symmetric encryption. A unique encryption key is generated on first launch and stored in the user's operating system keychain — the macOS Keychain, Windows Credential Manager, or Linux Secret Service — using the `keyring` library. The API keys are encrypted with this Fernet key before being written to `config.json`.

```python
from cryptography.fernet import Fernet
import keyring

# On first launch: generate and store encryption key
fernet_key = Fernet.generate_key()
keyring.set_password("universal-launcher", "fernet-key", fernet_key.decode())

# When storing an API key
cipher = Fernet(fernet_key)
encrypted_key = cipher.encrypt(api_key.encode())
config["openai_key_encrypted"] = encrypted_key.decode()

# When retrieving an API key
fernet_key = keyring.get_password("universal-launcher", "fernet-key").encode()
cipher = Fernet(fernet_key)
api_key = cipher.decrypt(config["openai_key_encrypted"].encode()).decode()
```

The Fernet key never touches disk in plain text — it lives exclusively in the OS keychain. Even if `config.json` is accessed by another application or copied to another machine, the encrypted API keys cannot be decrypted without the Fernet key from the original machine's keychain.

---

### Libraries Used

| Library | Purpose |
|---|---|
| `cryptography` | Fernet symmetric encryption for API keys |
| `keyring` | Store and retrieve the Fernet key from the OS keychain |

---

## 6. Complete AI Layer Failure Mode Reference

| Failure | Detection | Response | Core Features Affected |
|---|---|---|---|
| No internet connection | requests.get timeout | "AI assistant requires internet connection" via pyttsx3 | None — V1 features unaffected |
| Invalid OpenAI API key | 401 response from OpenAI | "AI assistant API key is invalid" via pyttsx3 | None |
| OpenAI rate limit | 429 response from OpenAI | "AI assistant is busy, try again in a moment" via pyttsx3 | None |
| OpenAI service down | 5xx response or timeout | "AI assistant is unavailable" via pyttsx3 | None |
| Invalid Sarvam API key | 401 response from Sarvam | Silent fallback to pyttsx3 voice | None — answer still spoken |
| Sarvam rate limit | 429 response from Sarvam | Silent fallback to pyttsx3 voice | None — answer still spoken |
| Sarvam service down | 5xx response or timeout | Silent fallback to pyttsx3 voice | None — answer still spoken |
| GPT response too long | max_tokens limit hit | Truncated response spoken naturally | None |

Every failure mode in this table results in a spoken notification or a silent fallback — never a crash, never a frozen UI, never a silent failure with no feedback.

---

*Document Version: 1.0 — April 2026*
*Status: Architecture specification — AI layer not yet built*
*This document will be versioned, dated, and updated as the implementation evolves. No silent edits.*
