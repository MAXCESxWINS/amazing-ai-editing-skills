# AI Video Editor

> Maintained by **maxces**

An end-to-end, 100% local AI talking-head video editor skill. Give your AI coding agent a raw talking-head recording—it asks a few quick questions and handles the rest automatically.

## Features

1. **Local Transcription (English & Hindi):** Uses `faster-whisper` on your machine to transcribe speech with word-level timestamps.
2. **Smart Silence & Mistake Removal:** Automatically cuts dead air, retakes, and false starts.
3. **7 Code-Drawn Motion Graphics Styles (Maxces Style Library):**
   - `clean-tech`
   - `warm-canvas`
   - `chalk-talk`
   - `data-story`
   - `pop-info`
   - `software-walkthrough`
   - `creator-motion-graphics`
4. **Sound Effects, Captions & Loudness:** Synthesizes contextual SFX, adds optional captions, and normalizes audio loudness for YouTube.
5. **Zero Paid APIs:** Runs completely locally using `faster-whisper`, `ffmpeg`, and headless Chromium (Playwright).

## Requirements

- **ffmpeg**
  - Windows: `winget install Gyan.FFmpeg`
  - macOS: `brew install ffmpeg`
  - Linux: `sudo apt install ffmpeg`
- **Python 3.9+**

## Installation

1. Copy or unzip the `ai-video-editor` folder into your AI agent's skills directory:
   - **Claude Code:** `~/.claude/skills/ai-video-editor/` (Windows: `C:\Users\<you>\.claude\skills\ai-video-editor\`)
   - **OpenCode:** `~/.config/opencode/skills/ai-video-editor/` (or `~/.claude/skills/ai-video-editor/`)
   - **Gemini / Codex / Antigravity:** `~/.gemini/skills/ai-video-editor/` or `~/.agents/skills/ai-video-editor/`
2. Start your agent and say:
   > **"Edit my video C:\path\to\video.mp4"**
3. On the first run, `scripts/setup.py` automatically checks/installs the required Python packages and headless Chromium.

## Project Structure

- `SKILL.md` — Agent instructions and editing workflow
- `scripts/` — Setup, transcription, cutting, and rendering scripts (`setup.py`, `transcribe.py`, `cut.py`, `render.py`, `common.py`)
- `engine/` — Headless browser player and HiDPI canvas helpers
- `styles/` — The 7 motion graphics style engines (`base.js`)
- `references/` — Story/graphics writing guide (`story-guide.md`) and worked example
- `assets/fonts/` — Bundled local fonts (English & Devanagari/Hindi)

## Good to Know

- The first transcription downloads a Whisper model once (0.5 to 1.6 GB).
- Hindi uses the larger model; on a laptop without an NVIDIA GPU it can take roughly as long as the video duration.
- Currently tailored for 16:9 videos.
