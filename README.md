# VaniGuard — Voice Field Companion

**Team:** HARSHITA's TRUST  
**Lead:** Harshita Soni  
**Theme:** Livelihoods and Small Business  

VaniGuard is a zero-API-key, voice-first Hinglish field companion built for electricians, plumbers, repair technicians, and small service businesses. It captures mid-work voice updates, resolves mid-sentence timing self-corrections, detects schedule clashes, and delivers a concise 2-line pre-work safety and timing briefing.

## Key Features

- **Mid-Sentence Self-Correction Parsing:** Automatically discards superseded timings/details and preserves the final intent with a transparent diff view.
- **Schedule Clash Detection:** Alerts technicians immediately when a new update conflicts with an existing site timing.
- **Pre-Work Spoken & Visual Check:** Summarizes critical do-not safety rules, active schedule shifts, and pending confirmations in two clear lines.
- **Accessible & Resilient Fallback Design:** Supports `HI/EN` UI labels, `A+` enlarged text mode, `Voice: ON/OFF` toggle, `Undo`, `Ho Gaya` completion tracking, and full manual transcript editing when browser speech APIs or microphones are unavailable.
- **Zero-Secret-Key Architecture:** Runs completely client-side using browser-native Web Speech APIs (`SpeechRecognition` and `SpeechSynthesis`) with zero external API keys or paid cloud dependencies.

## Run Locally with One Command (Docker)

```bash
docker compose up