<div align="center">

# Gemini Speech-to-Text (`gemini-s2t`)

**Native 60fps Push-to-Talk AI Voice HUD & 4-Mode Adaptive Dictation Engine**  
*Cross-Platform Desktop Utility (macOS • Windows • Linux) Powered by Google Gemini Multimodal Audio (`gemini-3.5-flash-lite`)*

[![Release](https://img.shields.io/github/v/release/PNWcoastie/gemini-s2t?style=for-the-badge&color=4285F4)](https://github.com/PNWcoastie/gemini-s2t/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-38BDF8?style=for-the-badge)](#systems-engineering--architecture-highlights)
[![Model](https://img.shields.io/badge/Gemini-3.5%20Flash--Lite-C084FC?style=for-the-badge)](#real-world-production-telemetry--unit-economics-byok)
[![Request Beta Access](https://img.shields.io/badge/Beta-Request%20Access-34A853?style=for-the-badge)](../../issues/new?template=access_request.yml)
[![License](https://img.shields.io/badge/License-Proprietary%20%C2%B7%20All%20Rights%20Reserved-334155?style=for-the-badge)](./LICENSE)

<br />

<img src="assets/hud_animated_demo.webp" alt="Gemini Speech-to-Text v2.0 Live 60fps 3-State HUD & Bilingual Flyout Demo" width="100%" />

</div>

> [!IMPORTANT]
> **Public Showcase & Invite-Only Private Beta**  
> This repository serves as the **engineering showcase, benchmark summary, and issue tracker** for `gemini-s2t`.  
> The full source code is maintained in a private Bring-Your-Own-Key (BYOK) repository for invited collaborators.  
> **[Request Beta Access →](../../issues/new?template=access_request.yml)** · **[Report a Bug or Share Feedback →](../../issues/new?template=feedback_or_bug.yml)**

---

## Visual Overview (2x Retina)

<p align="center">
  <img src="assets/hud_showcase_overview.png" alt="Gemini Speech-to-Text v2.0 5-Panel Mode, Collapsible Orb, Flyout & Security Overview" width="100%" />
</p>

*Clockwise from top-left: (1) Collapsible 48px Logo-Only Orb in Idle Breathing & Recording Circular Bloom states; (5) 440px Frosted-Glass Bilingual Verification Flyout Card above the expanded Translate HUD and built-in Adversarial Egress Guardrail toast; (4) Translate Mode expanded 280px capsule with interactive `ES-MX` target badge; (3) Polish Mode with Cosmic theme bloom; (2) Code Mode with Elgoog Classic 4-color bloom.*

---

## 4-Mode Adaptive Engine & 3-State Collapsible HUD

Hold a global push-to-talk trigger (**Mouse Side Button** or configurable **Keyboard Hotkey**), speak naturally, and release—your voice is trimmed locally with neural VAD, compressed losslessly in memory, processed in a single multimodal Gemini pass, and typed cleanly at your active cursor.

| Mode | HUD Accent | What It Does |
| :--- | :--- | :--- |
| **🎙️ Dictate** | **Google Blue** (`#4285F4`) | **High-Precision Verbatim Transcription** — Converts spoken punctuation (*"period"*, *"comma"*, *"new paragraph"*, *"open quote"*), formats currencies/versions/dates, and resolves technical homophones by sentence context. |
| **`</>` Code** | **Cyan** (`#38BDF8`) | **Voice-to-Code Syntax Transcriber** — Converts spoken casing directives (`snake_case`, `camelCase`, `PascalCase`, `SCREAMING_SNAKE_CASE`), operators, SQL keywords, and CLI flags directly into raw code with zero markdown fences or unwanted completions. |
| **✨ Polish** | **Soft Violet** (`#C084FC`) | **Semantic Voice Backspace & Prosody Mirroring** — Removes fillers (*"um"*, *"uh"*) and false starts, silently applies mid-sentence self-corrections (*"Tuesday at 2 PM—scratch that, Wednesday at 3 PM"*), and mirrors heavy vocal stress as emphasis without expanding length. |
| **🌐 Translate** | **Indigo** (`#818CF8`) | **Zero-Copy Bilingual Dictation + Verification Flyout** — Recognizes zero-pause spoken language overrides (*"In casual Mexican Spanish: ..."*), adapts regional dialects & cultural registers (e.g., *voseo*, *Keigo*), injects the translation at your cursor, and surfaces a 440px frosted-glass verification card with literal English back-translation and cultural nuance notes. |

### 3-State Center-Anchored Pill Dynamics (`48px` ↔ `204px` ↔ `280px`)
* **48px Collapsible Logo-Only Orb:** Double-click the Gemini star, middle-click the pill, or toggle from the tray/context menu to smoothly collapse the mode buttons, divider, and dictionary button down to a sleek 48px circular obsidian orb. Single-click anywhere on the orb to expand back out; right-click still gives full access to mode switching, dictionary additions, and settings.
* **204px Compact Controls:** 4 volumetric vector mode switches, audio-reactive star emblem, and 1-click custom vocabulary modal.
* **280px Translate Expansion:** Smoothly widens around its center anchor to reveal an interactive target language badge (`ES-MX`, `FR • Polite`, `JA • Polite`, or saved custom dialects).

---

## Systems Engineering & Architecture Highlights

Rather than wrapping an Electron browser or chaining separate ASR and LLM stages, `gemini-s2t` is engineered from the ground up as a native desktop utility:

### 1. Native 60fps `QPainter` Compositor & Low-CPU Idle Breathing
* **Zero Electron / WebView Bloat:** Runs on a native frameless, non-focus-stealing translucent PyQt6 surface (~70–95 MB RSS vs. `400–800 MB` for Electron wrappers).
* **Two-Tier Off-Screen Caching & Dirty-Rect Idle Repaints:** Static glass shell and interactive keycap layers are cached off-screen; while resting idle, the 0.5 Hz breathing star repaints only a tight 48×48px region using a pre-rendered high-DPI pixmap, paired with a zero-polling POSIX event-driven signal wakeup bridge.
* **Circular/Stadium Mask & Bounded Gaussian Bloom:** Eliminates rectangular window-mask clipping around the 48px orb so audio-reactive chromatic radiance feathers smoothly to true zero opacity on every edge.

### 2. Local Neural VAD, Lossless FLAC & Single-Pass Multimodal Inference
* **CPU-Only Local Neural VAD:** Runs lightweight local neural Voice Activity Detection (~11–20ms warm inference, with automatic vectorized RMS fallback) to reject desk thumps, keyboard clicks, and room/fan hum before any network call leaves the machine.
* **Lossless In-Memory FLAC Compression:** Encodes trimmed 16 kHz mono audio directly in volatile RAM as lossless FLAC (~40% smaller payloads than WAV) and immediately zeros out every PCM and byte buffer after completion—leaving zero audio remnants on disk or in memory.
* **Single-Pass Multimodal Understanding + Structured Outputs:** Sends audio directly to `gemini-3.5-flash-lite` (`thinking_level=MINIMAL`) with a merged 2-tier custom technical dictionary, native JSON Structured Outputs for Translate mode, and configurable Vertex AI PayGo service tiers (`Standard`, `Priority`, `Flex`).

### 3. Safety Guardrails & Non-Destructive Cross-Platform Injection
* **Focus Guard & Context-Aware Paste:** Tracks active window focus on Linux (X11) so text injection aborts safely if focus shifts mid-request; preserves and restores the user's clipboard atomically across macOS (`Cmd+V`), Windows (`Ctrl+V`), and Linux (terminal-aware `Ctrl+Shift+V` without accidental newline execution).
* **Adversarial Egress & Budget Circuit Breakers:** Quarantines destructive shell commands (`rm -rf`, `sudo`, `mkfs`, `dd`, piped shell execution) in prose modes, enforces a 90-second safety recording cap, and stops requests automatically if today's spend reaches the configurable daily budget cap.
* **Turnkey Standalone Desktop Installation & Automated Verification:** Ships with native desktop app & login auto-start support across macOS (`.app` + `LaunchAgent`), Windows (windowless `pythonw` shortcuts), and Linux (`.desktop` + hardened `systemd --user` sandboxing), backed by **180 automated unit tests**.

---

## Real-World Production Telemetry & Unit Economics (BYOK)

Commercial AI dictation subscriptions typically charge **`$10.00 – $15.00 / month`** (`$120 – $180 / year`). Using a **Bring Your Own Key (BYOK)** architecture directly against Google's `gemini-3.5-flash-lite` pricing keeps real-world costs to fractions of a cent.

Empirical production telemetry recorded across **3.5 months of daily software engineering and writing use** (`2026-09` through `2026-12`):

| Metric | Recorded Production Value |
| :--- | :--- |
| **Total Real-World Dictations** | **`6,039` sessions** |
| **Total Spoken Audio Processed** | **`27.86 hours`** (`1,671.4 minutes` / `16.61s` avg per dictation) |
| **Mode Distribution** | `62.1%` Dictate • `35.2%` Polish • `1.7%` Translate • `1.1%` Code |
| **Cumulative API Spend** | **`$2.67` recorded** (`$3.32` normalized at uniform `3.5 Flash-Lite` rates) |
| **Average Cost per Dictation** | **`$0.00044 – $0.00055`** (~`1/20th` of one cent) |
| **Dictations per `$1.00` of API Spend** | **`~1,819 dictations`** (~`8.4 hours` of continuous speech) |

*Includes built-in **Cost & Quota Telemetry** dashboard (Today's Pulse, Month-to-Date spend, projected monthly run-rate, effective PayGo tier tracking, and mode breakdown), **Custom Dictionary Modal**, and **Acoustic Earcons Settings**.*

---

## Requesting Access / Contact

The full source repository (`gemini-s2t-byok`)—including the cross-platform desktop app installer and turnkey onboarding—is shared via **private repository invitation**.

* **Request Beta Access:** [**Open an Access Request Issue →**](../../issues/new?template=access_request.yml)
* **Bug Reports & Feature Feedback (Invited Testers):** [**Open a Feedback Issue →**](../../issues/new?template=feedback_or_bug.yml)

---

## Disclaimer & Attribution

* **Independent Project:** `gemini-s2t` is an independent Bring-Your-Own-Key (BYOK) software engineering project built using the official Google GenAI SDK (`google-genai`) and the Google Gemini / Vertex AI APIs. It is **not** affiliated with, endorsed by, or sponsored by Google LLC.
* **Trademarks:** "Google", "Gemini", and "Vertex AI" are trademarks of Google LLC.
* **License:** Copyright © 2026 [PNWcoastie](https://github.com/PNWcoastie). All rights reserved. See [`LICENSE`](./LICENSE).
