# Blender Story Shorts

> Maintained by **maxces**

An automated 3D animated story video pipeline for **Blender** (Pixar / Zack D. Films aesthetic). Turn a story idea into a finished, narrated, captioned MP4 rendered directly in Blender—supporting vertical Shorts/Reels/TikTok (`9:16`, default), landscape YouTube (`16:9`), or square/portrait (`1:1`, `4:5`) formats with zero screen recording.

## Features

- **Full End-to-End Pipeline:** Story script → Voiceover with word-level timings → 3D cast & props → Retargeted animations → Camera shots & lighting → Particles & sky → Captions, music & SFX → Final MP4.
- **Free Local Voiceover (or ElevenLabs):** Uses local **Kokoro TTS** (`am_michael`, `am_onyx`, `bm_george`, `af_heart`) by default, or optional ElevenLabs with word timestamps.
- **Bundled CC0 Animation Library:** Includes 43 animations (`assets/animations/UAL1_Standard.glb`) automatically retargeted onto Forge/Meshy, Mixamo, or UE/Quaternius humanoid rigs.
- **Flexible Asset Sourcing:** Supports **ForgeGUI MCP** (optional, for AI-generated T-pose characters, props, music, and SFX) or bring-your-own models (Mixamo FBX, Sketchfab, etc.).
- **Repeatable & Deterministic:** Every scene is a Python script run headless by Blender (`blender -b --factory-startup -P story.py`).

## Requirements

- **Blender 4.4+** (tested on 5.2)
- **ffmpeg** on your `PATH`
- **Python 3.10–3.12** (for local Kokoro TTS voiceover)
- **Optional:** ForgeGUI MCP connector for AI-generated 3D characters, props, music, and SFX

## Installation

1. Copy or unzip the `blender-story-shorts` folder into your skills directory:
   - **Claude Code:** `~/.claude/skills/blender-story-shorts/`
   - **Gemini / Codex / Antigravity:** `~/.gemini/skills/blender-story-shorts/` or `~/.agents/skills/blender-story-shorts/`
2. Start a session and ask:
   > **"Make me a Blender 3D story short about a world where everyone has a glowing number above their head."**

## Project Structure

- `SKILL.md` — Complete agent workflow and Blender kit reference
- `scripts/kit.py` — Core Blender scene, camera, character, prop, sky, particle, and render toolkit
- `scripts/rig.py` — Automatic skeleton detection and animation retargeting
- `scripts/voiceover.py` & `scripts/vo_elevenlabs.py` — Local Kokoro TTS and optional ElevenLabs voiceover
- `scripts/captions.py`, `scripts/finish.py`, `scripts/stills.py` — Word-synced captions, audio mixing, encoding, and contact-sheet still checks
- `assets/animations/` — Bundled CC0 Universal Animation Library (`UAL1_Standard.glb`)
- `templates/story_template.py` — Starter template for new stories
- `examples/one_spell/` — Complete 17-shot reference story
- `references/` — Clip guide (`clips.md`), asset sourcing (`assets.md`), and rendering gotchas (`gotchas.md`)
