# 🎬 Video Production Skill for Cursor

### Give your AI assistant the knowledge of a video editor, colorist, and VFX artist — in one install.

> "Transcribe my timeline." "Generate a cyberpunk background and put it on track 2." "Apply this LUT and render to MP4."
>
> The agent knows 243 tools across three MCP servers. It picks the right one for each task.

[![Tools](https://img.shields.io/badge/MCP%20Tools-243-blue.svg)](#whats-inside)
[![Resolve Free](https://img.shields.io/badge/DaVinci%20Resolve-Free%20%2B%20Studio-00b359.svg)](https://github.com/hiteshK03/davinci-resolve-mcp)
[![Local AI](https://img.shields.io/badge/Image%20Gen-No%20API%20Keys-brightgreen.svg)](https://github.com/hiteshK03/mcp-image-gen)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 🤔 What Is This?

A [Cursor Agent Skill](https://docs.cursor.com/context/skills) — a knowledge file that teaches your AI assistant how to do professional video production. When you mention anything about video editing, rendering, color grading, image generation, or audio processing, Cursor automatically loads this skill and uses it.

Think of it as hiring a domain expert that lives inside your AI assistant. It knows which tool to use, what parameters to pass, what order to call things in, and how to chain multiple servers together for complex workflows.

---

## ⚡ What Makes This Different?

**Most video MCP setups** are a single server doing one thing. This is a **three-server production suite** that works together:

| Server | What it does | Tools |
|--------|-------------|-------|
| 🎬 [**DaVinci Resolve MCP**](https://github.com/hiteshK03/davinci-resolve-mcp) | Control Resolve — timelines, clips, color, rendering, local AI | 162 |
| 🎞️ **Video Editor MCP** | File-based video processing — ffmpeg, overlays, transitions, TTS | 79 |
| 🎨 [**MCP Image Gen**](https://github.com/hiteshK03/mcp-image-gen) | Generate images locally — backgrounds, textures, overlays | 2 |

The skill file teaches the agent how to **orchestrate across all three**. For example:

```
You: "I need a gradient background for my intro"

Agent:
  1. Calls mcp-image-gen → generates the image on your machine
  2. Converts the path from WSL to Windows format
  3. Calls DaVinci Resolve MCP → imports into media pool
  4. Inserts on the timeline at the right position
  5. Scales to fit the frame

All from one request.
```

**Other highlights:**
- **Works on DaVinci Resolve Free** — the only Resolve MCP that does (others require Studio)
- **Local AI replaces $295 Studio features** — voice isolation, background removal, transcription
- **Image generation with zero API keys** — three quality tiers, runs entirely on your CPU
- **21 end-to-end workflows** documented — from basic renders to cross-MCP asset pipelines

---

## 🚀 Installation

### As a personal skill (available in all projects)

```bash
git clone https://github.com/hiteshK03/video-production-skill.git ~/.cursor/skills/video-production
```

### As a project skill (shared with your team)

```bash
git clone https://github.com/hiteshK03/video-production-skill.git .cursor/skills/video-production
```

### Set up the MCP servers

You need the underlying servers configured in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "davinci-resolve": {
      "command": "python",
      "args": ["path/to/davinci-resolve-mcp/src/resolve_mcp_bridge.py"]
    },
    "video-editor": {
      "command": "path/to/mcp-video-editor/bin/mcp-video-editor",
      "env": {
        "FFMPEG_PATH": "/usr/bin/ffmpeg",
        "FFPROBE_PATH": "/usr/bin/ffprobe"
      }
    },
    "mcp-image-gen": {
      "command": "path/to/mcp-image-gen/venv/bin/python",
      "args": ["path/to/mcp-image-gen/server.py"]
    }
  }
}
```

Each server works independently — you can use any subset. The skill adapts to whatever's available.

---

## 📦 What's Inside

### The Skill File ([`SKILL.md`](SKILL.md))

This is what the agent reads. It contains:

- **All 243 tools** organized by server and category
- **Critical rules** — index conventions, render order, page requirements, path conversion
- **Model selection guidance** for image generation (fast vs. quality vs. premium)
- **The cross-MCP asset pipeline** — how to chain image gen → Resolve → timeline
- **Free vs Studio compatibility** — which tools work on Free, which need Studio, and the local AI alternatives
- **Parameter references** — clip properties, CDL values, export formats

### Workflow Examples ([`workflows.md`](workflows.md))

21 step-by-step workflows covering:

| # | Workflow | Servers Used |
|---|---------|-------------|
| 1 | Full Resolve edit pipeline | Resolve |
| 2 | Color grading pipeline | Resolve |
| 3 | Project management | Resolve |
| 4 | Fusion compositions | Resolve |
| 5 | Transcribe & create subtitles | Resolve |
| 6 | Voice isolation | Resolve |
| 7 | Background removal | Resolve |
| 8 | Take management | Resolve |
| 9 | Fairlight audio | Resolve |
| 10 | Quick export & render presets | Resolve |
| 11 | Timeline export & interchange | Resolve |
| 12 | File-based video edit | Video Editor |
| 13 | Transcript-based editing | Video Editor |
| 14 | Multi-take production | Video Editor |
| 15 | Voice cloning + TTS | Video Editor |
| 16 | Combined — Video Editor + Resolve | Both |
| 17 | **Generate asset → Resolve timeline** | **Image Gen + Resolve** |
| 18 | **Generate asset → Video Editor overlay** | **Image Gen + Video Editor** |
| 19 | **Batch asset generation for reel** | **Image Gen + Resolve** |
| 20 | **Generate + remove background + composite** | **Image Gen + Resolve** |
| 21 | **Image-to-video slideshow** | **Image Gen + Video Editor** |

Workflows 17–21 are the cross-MCP pipelines that chain image generation with video editing.

---

## 🏗️ Built On

| Component | Repository |
|-----------|-----------|
| DaVinci Resolve MCP Bridge | [hiteshK03/davinci-resolve-mcp](https://github.com/hiteshK03/davinci-resolve-mcp) |
| MCP Image Gen | [hiteshK03/mcp-image-gen](https://github.com/hiteshK03/mcp-image-gen) |
| MCP Video Editor | [chandler767/mcp-video-editor](https://github.com/chandler767/mcp-video-editor) |

---

## 📄 License

MIT — use it however you want.
