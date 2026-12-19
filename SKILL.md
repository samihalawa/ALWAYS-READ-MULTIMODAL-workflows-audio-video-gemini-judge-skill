---
name: ALWAYS-READ-MULTIMODAL-workflows-audio-video-gemini-judge-skill
description: Mandatory cross-agent multimodal judging workflow for every task that creates, modifies, tunes, debugs, or audits audio, video, voice agents, TTS, podcasts, phone calls (Telnyx), screen recordings, PostHog/Jam.dev replays, or animated UI flows. Forces native direct media ingestion on Gemini/Antigravity (read_file, never ffmpeg frame grids or STT-only proxies) and forces non-multimodal agents (Claude Code, Codex, etc.) to send every produced or inspected audio/video file to Gemini as a strict multimodal judge via agy CLI on Mac4 (or gemini-web-cli / Gemini Files API fallback) before claiming pass or shipping.
---

# Always Read Multimodal — Audio & Video Gemini Judge

Never judge audio, voice, video, or animated UI solely from text transcripts, `whisper-cli` or any STT proxy outputs, turn-cut metadata, HTTP 200s, file size, duration, or `ffmpeg` frame grids. Every audio or video artifact created, modified, tuned, or audited must be **directly listened to or watched by Gemini** as a strict multimodal judge before claiming completion or `PASS`.

## 1. Mandatory Trigger Scope

Apply this skill automatically whenever a task involves:
- **Voice & Audio:** Telnyx AI secretary / phone call recordings (`.mp3`, `.wav`, `.m4a`, dual-channel calls), TTS/podcast editions (`dinero-y-estado`, Kokoro, Deepgram, Gemini TTS, NotebookLM), background-noise/pacing/prosody tuning, WhatsApp/GOWA voice notes, or audio enhancement.
- **Video & Motion UI:** Playwright / VUDA (`record_user_flow_video`) / `chrome-devtools-mcp` (`screencast_start`) recordings, iOS Simulator (`xcrun simctl recordVideo`) or Android (`scrcpy --record`) captures, PostHog (`posthog.megawebs.com`) MP4/`rrvideo` session replays, `jam.dev` recordings, or video edits.

## 2. Route Selection (Native First, Non-Multimodal Delegation)

### A. If you ARE Antigravity / Gemini (natively multimodal)
- Call **`read_file` directly** on the local audio or video file (`.mp3`, `.wav`, `.m4a`, `.mp4`, `.webm`, `.mov`, `.png`, `.pdf`).
- **Forbidden:** never use `whisper-cli`, STT-only proxy scripts, `ffmpeg` frame grids, contact sheets, or extracted frame dumps to inspect or verify media.
- For remote recordings (Telnyx recordings, PostHog replays, `jam.dev`, WhatsApp/GOWA voice notes), download/export the media file locally first, then call `read_file` directly on it.

### B. If you are a non-multimodal agent (Claude Code, Codex, etc.)
You cannot truly hear prosody/silences/noise or watch 60 fps motion yourself. Always send the actual media file(s) to Gemini in this strict fallback order:

1. **Primary on Mac4 — `agy` CLI (native Gemini Ultra + `read_file`):**
   ```bash
   agy --dangerously-skip-permissions --disable-slash-commands --output-format text \
     --add-dir "$(dirname "/ABS/PATH/TO/MEDIA")" \
     -p "Call read_file DIRECTLY on /ABS/PATH/TO/MEDIA (never use ffmpeg frame grids or STT proxies). Act as a strict multimodal judge for <CONTEXT/GOAL>. Inspect every second in detail and return: (1) VERDICT: PASS | REVISE | FAIL, (2) overall score X/10, (3) timestamped defects (MM:SS — exact audio/visual symptom, severity), and (4) exact root-cause fixes."
   ```
   - For multiple recordings (e.g., dual-channel Telnyx test calls or before/after renders), pass all absolute file paths in one `agy -p` call so Gemini compares them directly.
2. **From Remote / Cloud Claude Code or Codex:**
   - Bridge to Mac4 via Desktop Commander (`DeskopCommander-NEW`) or authorized SSH, ensure the media file is on Mac4, and run the exact `agy` command above.
3. **Fallback when `agy` is unavailable or quota-blocked:**
   - Use **`gemini-web-cli`** (with authenticated `.google.com` cookies per `seven-platform-chat-cli`) or the **Gemini Files API** (`google-genai` SDK `ai.files.upload` + latest frontier Gemini model with `$GEMINI_API_KEY` from `/Users/samihalawa/.env`, deleting the remote file after judging).

## 3. Strict Multimodal Judge Rubric

Require Gemini to evaluate and report every applicable dimension with **exact `MM:SS` timestamps**:

### Audio / Voice / Telnyx / TTS / Podcast Rubric
1. **Naturalness & Human Realism (`X/10`):** Robotic cadence, over-acted/pitchy intonation, unnatural emphasis, or synthetic artifacts.
2. **Real Wait Silences & Turn-Taking:** Measure actual caller-wait gaps (end of caller speech to start of agent speech in seconds — never trust turn-cut logs alone), dead air, premature cutoffs, barge-in collisions, or overlapping speech.
3. **Audio Engineering & Background Noise:** Microcuts, clicks, pops, clipping, echo, volume imbalance between channels, or background/office/keyboard noise that sounds fake, distracting, or degrades STT/transcription.
4. **Language, Accent & Script Fidelity:** Natural Spain Spanish (or target language) pronunciation, numbers/acronyms read correctly, no leaked prompt examples or instructions, and whether tone/pacing matches the goal.

### Video / Animated UI / Replay Rubric
1. **Motion & Animation Quality (`X/10`):** Jank, dropped frames, stuttering drawers/modals/sheets, abrupt layout shifts (CLS), hydration flicker, or black frames on rotation/foldable posture changes.
2. **Layout & Overlay Collisions:** Floating FABs/tab bars overlapping CTAs or content, delayed cookie/promo banners obscuring controls, clipped text, broken thumbnails, or wrong theme (`dark`/`light`).
3. **Audio/Video Sync & Media Playback:** Broken players, silent tracks, or A/V drift.

## 4. Closed-Loop Completion Gate

- **No shipping without `VERDICT: PASS`:** After any prompt, voice-setting, background-audio, TTS, CSS/animation, or video change, generate/record a fresh artifact and re-run Gemini Multimodal Judge on the new file.
- **Record the proof:** Include the exact media path(s), route used (`read_file` / `agy -p` / fallback), Gemini's score, timestamped findings, and final `VERDICT` in your closeout. Never mark a voice/audio/video test `PASS` from transcript text alone.
