# Gemini Speech-to-Text (`gemini-s2t`)

> **Native 60fps Push-to-Talk AI Voice HUD & Inline Text Transformation Engine**  
> *Cross-Platform Desktop Client (Linux • macOS • Windows) Powered by Google Gemini Multimodal Audio (`gemini-3.5-flash-lite`)*

<p align="center">
  <img src="assets/hud_animated_demo.webp" alt="Gemini Speech-to-Text Live 60fps HUD Demo" width="560" />
</p>

<p align="center">
  <img src="assets/hud_showcase_overview.png" alt="Gemini Speech-to-Text 5-Mode Overview" width="100%" />
</p>

---

## Overview

**Gemini Speech-to-Text (`gemini-s2t`)** is a lightweight, hardware-accelerated desktop voice HUD and inline text-transformation engine built in Python and PyQt6.

Hold down a global trigger (**Mouse Side Button** `Button 9` / `XButton2` or **Keyboard Hotkey**), speak naturally, and release—your speech is processed locally via **Silero ONNX Neural VAD**, compressed in-memory to **lossless FLAC**, sent directly to **Google Gemini (`gemini-3.5-flash-lite`)** in a single multimodal audio pass, and typed cleanly at your active cursor in ~1 second.

> [!IMPORTANT]
> **Repository Status — Showcase & Invite-Only Private Beta**  
> This public repository serves as the **engineering showcase, benchmark summary, and issue tracker** for `gemini-s2t`.  
> The full source repository is currently in **Invite-Only Private Beta**. To request access or inquire about the project, **[open a Beta Access Request Issue](../../issues/new?template=access_request.yml)**.

---

## Five Specialized Voice Modes + Inline Selection Editing

Click the mode pill on the HUD (or use the context menu) to cycle through **5 specialized processing modes**, each with its own color-graded 60fps shader palette:

| Mode | HUD Palette | What It Does |
| :--- | :--- | :--- |
| **Dictate** | **Google Blue** (`#4285F4`) | **Clean Verbatim Transcription** — Strips vocal fillers (*"um"*, *"uh"*) and false starts while keeping your exact wording, technical terms, and natural cadence intact. |
| **Polish** | **Warm Gold** (`#FBBC04`) | **Executive Rewrite & Tightening** — Transforms rambling spoken thoughts into crisp, publication-ready prose for emails, PR descriptions, Slack messages, and docs. |
| **Code** | **Neon Mint** (`#34A853`) | **Technical & Syntax-Aware Dictation** — Formats spoken identifiers (`snake_case`, `camelCase`, `PascalCase`), CLI flags, file paths, and code snippets accurately inside IDEs and terminals. |
| **Expand** | **Soft Violet** (`#A142F4`) | **Structured Elaboration** — Takes brief spoken bullet points or rough shorthand and expands them into well-structured paragraphs or specifications. |
| **Command** | **Coral Red** (`#EA4335`) | **Inline Cursor & Selection Transformation** — Highlight *any* text or code on screen, hold your trigger, and speak an instruction (e.g., *"make this more concise"*, *"translate to Spanish"*, *"convert this JSON to a TypeScript interface"*). Your highlighted selection is replaced in place. |

---

## Systems Engineering & Architecture Highlights

Rather than wrapping a headless browser or chaining separate speech-to-text and LLM pipelines, `gemini-s2t` was engineered from the ground up as a native desktop utility:

### 1. 60fps Custom `QPainter` Vector HUD & Collapsible 48px Logo Orb
* **Zero Electron / WebView Overhead**: Rendered natively via a frameless, click-through translucent PyQt6 compositor surface (`WA_TranslucentBackground`) with two-tier off-screen `QPixmap` caching, pre-rendered high-DPI star blitting, and 48×48px dirty-rect partial idle repaints—preserving the smooth 0.5 Hz idle breathing pulse at minimal CPU and RAM compared to `400–800 MB` Electron wrappers.
* **3-State Fluid Pill Geometry (`48px` ↔ `204px` ↔ `280px`)**: Smoothly collapses the mode buttons, divider, and dictionary control into a minimal **48px circular obsidian Gemini orb** (via star double-click, middle-click, or HUD/tray menu), expands to `204px` compact controls, or expands to `280px` with an interactive language badge in Translate mode—using a circular/stadium window mask and canvas-bounded Gaussian bloom falloff with zero rectangular glow clipping.
* **Audio-Reactive Bloom & Spring Transitions**: Real-time microphone RMS amplitude drives multi-pass chromatic radial luminescence and spring-damped opacity curves—scaling cleanly across 1x, 2x Retina, and fractional-DPI displays.

### 2. Local Neural VAD (Silero ONNX), Lossless FLAC & Single-Pass Multimodal Inference
* **No Cascaded ASR Bottleneck**: Traditional voice tools run a two-stage pipeline (`Audio → Whisper ASR → Text → LLM Rewrite`), compounding latency and losing vocal inflection or homophone context when the ASR guesses wrong.
* **Local Neural VAD + Lossless FLAC Wire Compression**: Captures 16 kHz mono PCM audio in volatile RAM, trims dead air and rejects fan/keyboard noise locally with CPU-only **Silero VAD ONNX** (~11–20ms inference, with automatic vectorized RMS fallback), encodes in-memory to **lossless `audio/flac`** (~40% smaller than WAV), and sends directly to **`gemini-3.5-flash-lite`** (`thinking_level=MINIMAL`) in a single multimodal pass—paired with native JSON Structured Output for Translate mode and configurable Vertex AI PayGo service tiers (`standard` / `priority` / `flex`).
* **Fast Turnaround**: Because Gemini hears the actual audio alongside your 2-tier custom vocabulary and active mode, it resolves technical homophones, spoken punctuation, and semantic voice backspacing (*"meet at 3 PM—scratch that, make it 4 PM"*) in one shot.

### 3. Cross-Platform OS Input & Non-Destructive Clipboard Hygiene
* **Unified Hardware Push-to-Talk**: Low-overhead global input hooks capture side mouse buttons (`Button 9` on Linux X11/Wayland, `XButton2` on macOS Quartz & Windows Win32) and configurable keyboard hotkeys (`F9`) without blocking normal cursor movement.
* **State-Preserving Cursor Injection**: Before injecting dictated or transformed text into the focused window, the engine snapshots the user's existing clipboard, performs atomic paste injection (with terminal-aware keystroke routing for emulators like GNOME Terminal, Kitty, Alacritty, iTerm2, and Windows Terminal), and restores the original clipboard state afterward.
* **Zero Audio Disk Persistence**: Microphone buffers live strictly in volatile RAM for the duration of the API request and are immediately garbage-collected—never written to disk.

### 4. Modular Python Packaging & One-Prompt Agentic Onboarding
* **Clean Modular Architecture & `pyproject.toml`**: Organized into single-responsibility modules (`config.py`, `prompts.py`, `scrubbers.py`, `audio.py`, `stt_client.py`, `x11_inject.py`, and a `hud/` package) with a standard `pyproject.toml` (`gemini-s2t` entry point) and hardened Linux `systemd --user` service unit.
* **Prompt-to-Desktop-App in 60 Seconds**: Includes a dedicated `.agents` onboarding skill engineered for **Google Antigravity 2.0**—autonomously detecting Linux, macOS, or Windows, wiring the user's BYOK Gemini API key or Vertex AI ADC credentials, running the **180-test verification suite**, and installing a native standalone desktop app (`~/Applications/Gemini Speech-to-Text.app` on macOS, `~/.local/share/applications/*.desktop` or `systemd --user` on Linux, or windowless `pythonw.exe` shortcuts on Windows).

---

## Real-World Production Telemetry & Unit Economics (BYOK)

Commercial AI dictation subscriptions typically charge **`$10.00 – $15.00 / month`** (`$120–$180/year`). Because `gemini-s2t` uses a **Bring Your Own Key (BYOK)** architecture directly against Google's `gemini-3.5-flash-lite` pricing, actual API costs are fractions of a cent.

Below is empirical production telemetry recorded across **3,529 real-world dictations** over 29 days of daily software engineering and writing use:

| Metric | Recorded Production Value |
| :--- | :--- |
| **Total Dictations Analyzed** | `3,529` sessions |
| **Average Dictation Duration** | `15.74 seconds` (~35–45 words spoken) |
| **Mode Distribution** | `70.0%` Polish • `21.7%` Dictate • `8.3%` Command / Expand / Code |
| **Average Cost per Dictation** | **`$0.000461`** (~`1/20th` of one cent) |
| **Dictations per `$1.00` of API Spend** | **`~2,169 dictations`** (~9.5 hours of continuous speech) |
| **Cumulative 29-Day API Spend (Heavy Daily Use)** | **`$1.63 total`** (vs. `$12–$15/mo` SaaS subscription) |

---

## Built-In Cost & Usage Telemetry Dialog

Users can right-click the HUD at any time and open **Usage & Cost Stats** to inspect their local SQLite/JSON session ledger, broken down by time window (**Session**, **Today**, **7 Days**, **30 Days**, **All Time**), token counts, audio duration, and exact USD cost:

* **Custom Dictionary Dialog**: Add domain-specific jargon, product names, internal acronyms, or uncommon proper nouns directly from the HUD right-click menu.
* **Live Microphone & Trigger Switcher**: Hot-swap audio input devices or toggle between Mouse Side Button (`Button 9` / `XButton2`) and Keyboard (`F9`) without restarting the app.

---

## Requesting Access / Contact

The full source repository (`gemini-s2t-byok`)—including the cross-platform desktop app installer and the one-prompt Google Antigravity 2.0 setup skill—is currently shared via **private repository invitation**.

* **Request Beta Access**: [**Open an Access Request Issue →**](../../issues/new?template=access_request.yml)
* **Bug Reports & Feature Feedback (Invited Testers)**: [**Open a Feedback Issue →**](../../issues/new?template=feedback_or_bug.yml)

---

## Disclaimer & Attribution

* **Independent Project**: `gemini-s2t` is an independent software engineering project built using the official Google GenAI SDK (`google-genai`) and the Google Gemini API. It is **not** affiliated with, endorsed by, or sponsored by Google LLC.
* **Trademarks**: "Google" and "Gemini" are trademarks of Google LLC.
* **License**: Copyright © 2026 [PNWcoastie](https://github.com/PNWcoastie). All rights reserved.
