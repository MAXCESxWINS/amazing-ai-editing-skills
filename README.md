# Maxces Video Skills

> Maintained by **maxces**

A collection of 5 local-first AI agent skills for end-to-end video creation, editing, 3D animation, faceless shorts, Roblox cinematics, and livestream clipping.

---

## Skills Overview

| Skill | Folder | Purpose | Core Stack | Default Output |
|---|---|---|---|---|
| **AI Video Editor** | [`ai-video-editor/`](./ai-video-editor/) | Edit talking-head videos: silence/retake removal, 7 motion-graphics styles, SFX, captions, loudness | Python, `faster-whisper`, `ffmpeg`, Playwright Chromium | `16:9` MP4 |
| **Blender Story Shorts** | [`blender-story-shorts/`](./blender-story-shorts/) | Narrated 3D animated stories in Blender with retargeted CC0 animations, camera shots, particles, captions | Blender 4.4+, Python, Kokoro TTS / ElevenLabs, `ffmpeg` | `9:16` MP4 (`16:9`, `1:1`, `4:5` supported) |
| **Faceless Shorts** | [`faceless-shorts/`](./faceless-shorts/) | 100% code-drawn faceless Shorts in 6 visual styles (2D/3D Canvas & Three.js) with local voice & sound | Node.js 22+, Python, Kokoro TTS, `faster-whisper`, Chrome, `ffmpeg` | `9:16` MP4 |
| **Roblox Story Shorts** | [`roblox-story-shorts/`](./roblox-story-shorts/) | Deterministic timeline-driven Roblox Studio cinematics with local voiceover and OBS capture workflow | Roblox Studio MCP, Lua, Python, Kokoro TTS, `faster-whisper`, `ffmpeg`, OBS | `9:16` MP4 |
| **Stream Clips** | [`stream-clips/`](./stream-clips/) | Discover top Twitch/YouTube/Kick streams, transcribe locally, detect hype peaks, render split-screen clips | Python, `yt-dlp`, `faster-whisper`, `deno`, `ffmpeg` | `9:16` MP4 + `POSTING.md` |

---

## Quick Installation

Copy any skill folder (or unzip its `.zip` archive) into your AI coding agent's skills directory:

| Agent / Tool | Skills Directory |
|---|---|
| **Claude Code** | `~/.claude/skills/<skill-name>/` (Windows: `C:\Users\<you>\.claude\skills\<skill-name>\`) |
| **OpenCode** | `~/.config/opencode/skills/<skill-name>/` (or `~/.claude/skills/<skill-name>/`) |
| **Codex** | `~/.codex/skills/<skill-name>/` |
| **Gemini CLI** | `~/.gemini/skills/<skill-name>/` |
| **Shared / Agents** | `~/.agents/skills/<skill-name>/` |

Each skill includes a `SKILL.md` that the agent reads automatically, plus setup scripts to install local Python/Node dependencies on first run.

---

## Skill Details & How Each Works

### 1. AI Video Editor (`ai-video-editor`)
Turns a raw talking-head recording into a finished, YouTube-ready video—completely locally with zero paid APIs.
- **Workflow:** `setup.py` → `transcribe.py` (Whisper, English & Hindi) → `cut.py` (removes dead air, retakes, false starts) → `story.js` (motion graphics + SFX) → `render.py` (headless Chromium + `ffmpeg` + loudness normalization).
- **7 Styles (Maxces Style Library):** `clean-tech`, `warm-canvas`, `chalk-talk`, `data-story`, `pop-info`, `software-walkthrough`, `creator-motion-graphics`.
- **Prerequisites:** Python 3.9+, `ffmpeg`.
- **Example Prompt:** `"Edit my video C:\path\to\raw.mp4"`
- **Docs:** [`ai-video-editor/README.md`](./ai-video-editor/README.md) · [`ai-video-editor/SKILL.md`](./ai-video-editor/SKILL.md)

### 2. Blender Story Shorts (`blender-story-shorts`)
Directs and renders narrated 3D animated story videos (Pixar / Zack D. Films look) headlessly in Blender—no OBS or manual editing required.
- **Workflow:** Story script & cast approval → Local Kokoro TTS (or ElevenLabs) with word timings → Character & prop sourcing (ForgeGUI MCP optional, or Mixamo/Sketchfab) → Retargeting 43 bundled CC0 animations (`UAL1_Standard.glb`) via `scripts/rig.py` → Scene & camera assembly via `scripts/kit.py` → Still contact-sheet checks → Final Eevee render & `scripts/finish.py` audio/caption mix.
- **Prerequisites:** Blender 4.4+ (tested on 5.2), Python 3.10–3.12, `ffmpeg`.
- **Example Prompt:** `"Make me a Blender 3D story short about a world where everyone has a glowing timer above their head."`
- **Docs:** [`blender-story-shorts/README.md`](./blender-story-shorts/README.md) · [`blender-story-shorts/SKILL.md`](./blender-story-shorts/SKILL.md)

### 3. Faceless Shorts (`faceless-shorts`)
Generates complete narrated vertical Shorts/Reels/TikToks purely in code—no AI image/video generation credits required.
- **6 Built-in Styles:**
  1. `deep-dive` — 3D "What happens if...?" body/science explainers
  2. `night-file` — Dark 3D mystery & true-crime scenes
  3. `inside-out` — Flat 2D x-ray explainers
  4. `stick-story` — Stick-figure survival guides
  5. `paper-atlas` — Cut-paper & map history shorts
  6. `tall-tale` — Sunny 3D world with flat 2D cartoon characters
- **Workflow:** `script.json` → Kokoro TTS (`scripts/voice.py`) → Whisper word timings (`scripts/words.py`) → Procedural Canvas/Three.js shots + numpy SFX/music → Headless Chrome frame capture → `ffmpeg` MP4 render.
- **Prerequisites:** Node.js 22+, Python 3.10+, Google Chrome, `ffmpeg` (Git Bash on Windows).
- **First-Time Setup:** `bash scripts/setup.sh` then `bash scripts/selftest.sh`.
- **Example Prompt:** `"Make a Deep Dive 3D short: what happens if you crack your knuckles?"`
- **Docs:** [`faceless-shorts/README.md`](./faceless-shorts/README.md) · [`faceless-shorts/SKILL.md`](./faceless-shorts/SKILL.md)

### 4. Roblox Story Shorts (`roblox-story-shorts`)
Builds and animates a ~50-second vertical story Short inside **Roblox Studio** using deterministic time-synced Lua scripts.
- **Workflow:** Story script → Local Kokoro TTS + Whisper timings → Props/clothing/faces (ForgeGUI MCP optional, or free Roblox Catalog + `DrawFace.lua`) → Cast & world assembly via Roblox Studio MCP (`CastKit.lua`, `Cinematic.template.lua`) → Preview checks → One-take 60 fps OBS recording + `scripts/make_preview.sh` audio mix.
- **Prerequisites:** Roblox Studio with Roblox Studio MCP connected, Python 3.10–3.12, `ffmpeg`, OBS.
- **Example Prompt:** `"Make me a Roblox story short about a world where everyone can see how many days they have left."`
- **Docs:** [`roblox-story-shorts/README.md`](./roblox-story-shorts/README.md) · [`roblox-story-shorts/SKILL.md`](./roblox-story-shorts/SKILL.md)

### 5. Stream Clips (`stream-clips`)
Automatically discovers top livestreams/VODs on Twitch, YouTube, and Kick, transcribes them locally, finds viral moments, and renders ready-to-post vertical clips.
- **Workflow:** `streamclips.py setup` → `find` (by topic or `watchlist.txt`) → `listen` (audio download + Whisper + audio/chat hype peaks) → `pick` (AI selects top viral moments) → `render` (facecam top + gameplay bottom, title bar, word-by-word captions, `POSTING.md`).
- **Prerequisites:** Python 3.9+, `ffmpeg`, `deno` (or Node.js), ~1 GB free disk space.
- **Example Prompt:** `"Find today's biggest Valorant streams and make 3 clips from each."`
- **Docs:** [`stream-clips/README.md`](./stream-clips/README.md) · [`stream-clips/SKILL.md`](./stream-clips/SKILL.md)

---

## Repository Structure

```text
maxces-video-skills/
├── README.md                  # Repository overview & setup guide
├── LICENSE                    # MIT License (maxces)
├── .gitignore                 # Ignore temp renders, caches, venvs, and OS files
├── ai-video-editor/           # Talking-head video editor skill
├── blender-story-shorts/      # 3D animated story shorts skill (Blender)
├── faceless-shorts/           # Code-drawn faceless shorts skill (6 styles)
├── roblox-story-shorts/       # Roblox Studio cinematic shorts skill
└── stream-clips/              # Livestream & VOD vertical clipper skill
```

---

## License

Maintained by **maxces**. See [`LICENSE`](./LICENSE) for repository terms. Bundled third-party assets and open-source tools (such as Three.js, Kokoro-82M, Whisper, `ffmpeg`, and the CC0 Universal Animation Library) remain under their respective open-source licenses.
