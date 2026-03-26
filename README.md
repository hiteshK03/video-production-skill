# Video Production Skill for Cursor

An [Agent Skill](https://docs.cursor.com/context/skills) that teaches Cursor's AI assistant how to do professional video production using **241 MCP tools** across two servers: DaVinci Resolve (162 tools) and a file-based Video Editor (79 tools).

Think of it as a domain-expert cheat sheet that lives in Cursor's context — the agent automatically loads it whenever you mention video editing, color grading, rendering, transcription, or any video/audio production task, and uses the right tools with the right parameters.

## What's Covered

### DaVinci Resolve MCP — 162 tools

Full read/write control of DaVinci Resolve via an HTTP bridge:

- **Timeline editing** — create, rename, duplicate, switch, export (AAF/EDL/FCPXML/OTIO), mark in/out
- **Clip manipulation** — delete (with ripple), link/unlink, compound clips, Fusion clips, transform properties (pan, tilt, zoom, rotation, opacity, crop, composite mode)
- **Color grading** — node graph, LUTs (.cube), CDL (Slope/Offset/Power/Saturation), copy grades, color versions, color groups, DRX import
- **Fusion compositions** — per-clip comp management (add, load, rename, export, import)
- **Fairlight audio** — presets, insert audio at playhead, voice isolation state
- **Rendering** — full render pipeline, quick export, render presets, burn-in presets, job status polling
- **Media pool** — import, navigate folders, metadata, relink, auto-sync audio, export metadata to CSV
- **Project manager** — create/load/delete/export/import/archive projects, database switching
- **Gallery & stills** — albums, grab stills, export/import DRX, labels
- **Take selector** — add, select, delete, finalize takes
- **Proxy management** — link/unlink proxy media
- **AI tools (local, open-source)** — voice isolation (Demucs v4), background removal (rembg/BiRefNet), transcription (faster-whisper) as free replacements for Studio-only features
- **Smart features (Studio only)** — Magic Mask, stabilization, Smart Reframe

### Video Editor MCP — 79 tools

File-based video processing without DaVinci Resolve:

- **Video operations** — trim, resize, speed, convert, concatenate, crossfade, split screen, PiP
- **Visual effects** — text overlays, animated text, image overlays, transitions, blur, vignette, sharpen, Ken Burns, chroma key, color grade, burn subtitles
- **Audio** — extract, trim, concatenate, mix, fade, volume, speed, normalize, reverse, split, channel extraction
- **AI analysis** — scene description (GPT-4V), video content analysis, visual search, object detection
- **Transcript-based editing** — extract transcript, word timestamps, search, trim to script, remove by text
- **Multi-take workflow** — create project with script sections, add takes, AI-select best takes, assemble, export
- **Voice cloning & TTS** — clone voice from audio (ElevenLabs), generate speech, replace spoken words

## Installation

### As a personal skill (all projects)

```bash
# Clone to your Cursor skills directory
git clone https://github.com/hiteshK03/video-production-skill.git ~/.cursor/skills/video-production
```

### As a project skill (shared with team)

```bash
# Clone into your project
git clone https://github.com/hiteshK03/video-production-skill.git .cursor/skills/video-production
```

### Prerequisites

You need the underlying MCP servers configured in your `.cursor/mcp.json`:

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
    }
  }
}
```

## File Structure

```
video-production/
├── SKILL.md        # Main skill — tool catalog, critical rules, parameter references
└── workflows.md    # 16 end-to-end workflow examples
```

| File | Purpose |
|------|---------|
| [`SKILL.md`](SKILL.md) | The agent reads this first. Contains all 241 tools organized into 22 categories, critical rules (index conventions, render order, page requirements), key parameter references, and Free vs Studio compatibility notes. |
| [`workflows.md`](workflows.md) | 16 step-by-step workflows: full edit pipeline, color grading, project management, Fusion comps, subtitles, voice isolation, background removal, takes, Fairlight, quick export, timeline interchange, file-based editing, transcript editing, multi-take, voice cloning, and combined Resolve + Video Editor. |

## Built With

This skill is built on top of two MCP servers:

| MCP Server | Repository |
|------------|-----------|
| DaVinci Resolve MCP Bridge | [hiteshK03/davinci-resolve-mcp](https://github.com/hiteshK03/davinci-resolve-mcp) |
| MCP Video Editor | [chandler767/mcp-video-editor](https://github.com/chandler767/mcp-video-editor) |

## License

MIT
