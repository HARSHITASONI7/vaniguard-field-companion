# VaniGuard — Apna Field Voice Companion

A zero-dependency, browser-native voice-first field companion built for Indian service workers (electricians, plumbers, and technicians) across age groups.

## Key Capabilities
- **Hinglish Self-Correction:** Resolves mid-sentence corrections (such as time shifts) and shows what was replaced vs. kept.
- **Conflict & Uncertainty Guards:** Alerts on schedule/timing clashes and asks for quick confirmation on low-confidence or unclear details.
- **Pre-Work Check:** Delivers a concise 2-line briefing (safety rules, schedule shifts, and pending items) with voice output (`SpeechSynthesis`), mute toggle, `A+` text size, `Undo`, and `Ho Gaya` completion actions.

## Run Locally (No API Keys Required)
1. Open `index.html` in Chrome or Edge (or run via VS Code Live Server / GitHub Pages).
2. Use **Bol Kar Jodein** (`Web Speech API` with `hi-IN`), type/edit in the transcript box, or click a sample preset.
3. Tap **Pre-Work Check** before starting work.
4. "Run with Docker"