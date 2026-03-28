---
name: video-production
description: >-
  AI-powered video production suite — three MCP servers that let you control
  DaVinci Resolve, process video files, and generate images with AI, all from
  natural language. 243 tools total. Works on DaVinci Resolve Free. No Studio
  license needed. Local AI replaces Studio-only features. Image generation runs
  entirely on your machine with zero API keys.
---

# Video Production Suite

A complete AI-driven video production pipeline built on three MCP servers working together.

**What you can do:** Edit timelines, color grade, render, transcribe audio, isolate vocals, remove backgrounds, generate images from text, overlay graphics on video — all by talking to your AI assistant.

**What makes this different:**
- Works on **DaVinci Resolve Free** (every other Resolve MCP requires Studio)
- Local AI replaces $295 Studio features (voice isolation, background removal, subtitles)
- Image generation with **zero API keys** — runs locally via OpenVINO
- Three servers orchestrate together: generate an image → import into Resolve → place on timeline, all automated

---

## The Three Servers

| Server | What it does | Tools |
|--------|-------------|-------|
| `project-0-work-davinci-resolve` | Control DaVinci Resolve — timelines, clips, color, rendering, local AI | 162 |
| `project-0-work-video-editor` | File-based video processing — ffmpeg, overlays, transitions, TTS | 79 |
| `mcp-image-gen` | Generate images locally — backgrounds, textures, overlays | 2 |

Pick the right server based on the task:
- **Editing inside Resolve?** → DaVinci Resolve MCP
- **Processing video files without Resolve?** → Video Editor MCP
- **Need a visual asset generated?** → Image Gen MCP (then pipe it to either of the above)

---

## Before You Start

**DaVinci Resolve MCP** — start the bridge inside Resolve:
1. Open DaVinci Resolve → **Workspace > Scripts > CursorBridge**
2. Console shows: `Bridge is running (read + write)`
3. If tools return connection errors, remind the user to start the bridge script.

**Video Editor MCP** — needs API keys for some features:
- `ELEVENLABS_API_KEY` for TTS/voice cloning
- `OPENAI_API_KEY` for GPT-4V scene analysis

**Image Gen MCP** — one-time setup:
1. Run `bash /home/viani/mcp-image-gen/setup.sh`
2. Models download from HuggingFace on first use (~1-5 GB each, cached in `~/.cache/huggingface/`)
3. No API keys needed — everything runs locally via OpenVINO

---

## Rules You Must Follow

### DaVinci Resolve

- **Always `get_resolve_status` first** to confirm the bridge is running.
- **Always `get_timeline_info` before editing** to know track count, frame rate, duration.
- **Track indices are 1-based** (track 1, 2, ...). **Clip indices are 0-based** (first clip = 0). **Node indices are 1-based**.
- **File paths must be Windows paths** when Cursor runs in WSL but Resolve runs on Windows (e.g. `C:\\Users\\...\\clip.mp4`).
- **Render order**: `set_render_settings` → `set_render_format` → `add_render_job` → `start_rendering`. Or use `quick_export` for one-step export.
- **Color grading** requires being on the Color page. Use `open_page` to switch first.
- **Gallery still grabs** require being on the Color page.
- **155 of 162 tools work on Free**. 7 tools are Studio-only (tagged `[STUDIO ONLY]`). Each has a local AI alternative.
- AI tools (`voice_isolate`, `remove_background`, `transcribe_timeline`) download models on first use and run on CPU.

### Video Editor

- All operations work on **file paths** — input files are never modified in place.
- **Timeline operations** need a project ID from `create_timeline` or `create_multi_take_project`.
- `describe_scene` and `analyze_video_content` use **GPT-4 Vision** (requires OpenAI API key).
- `generate_speech` and `clone_voice_from_audio` use **ElevenLabs** (requires API key).

### Image Gen

- **Default to `sdxl-turbo`** for most requests — best balance of speed and quality.
- **Use `sdxs-512`** when speed matters more than detail (quick placeholders, textures, solid backgrounds).
- **Use `sana-sprint`** only when the user explicitly wants premium quality or has GPU/NPU hardware.
- **Output path**: Always use absolute Linux paths. For Resolve import, convert to Windows path (see below).
- **Output directory**: Use `/home/viani/work/generated-assets/` as the default output directory. Create descriptive filenames.
- **WSL → Windows path conversion**: Resolve runs on Windows, image gen runs in WSL. Convert paths: `/home/viani/...` → `\\\\wsl$\\Ubuntu\\home\\viani\\...` (or `\\\\wsl.localhost\\Ubuntu\\home\\viani\\...`).
- **Pipeline caching**: First generation with a model is slower (model download + load). Subsequent generations reuse the cached pipeline.

---

## The Automated Asset Pipeline (Cross-MCP)

When a user asks for a visual asset (background, overlay, texture, graphic), chain the servers together:

```
Step 1: Generate the image (Image Gen MCP)
  → generate_image {
      "prompt": "...",
      "output": "/home/viani/work/generated-assets/<descriptive-name>.png",
      "model": "sdxl-turbo"
    }

Step 2a (DaVinci Resolve): Import and add to timeline
  → import_media { "file_paths": ["\\\\wsl$\\Ubuntu\\home\\viani\\work\\generated-assets\\<name>.png"] }
  → get_timeline_info  (to know current frame count, tracks)
  → insert_to_timeline { "clip_name": "<name>.png", "track_index": 2, "record_frame": <position> }
  → set_clip_properties { ... "properties": { "Scaling": 2, "Opacity": 100 } }

Step 2b (Video Editor): Overlay on existing video
  → add_image_overlay {
      "input": "/path/to/video.mp4",
      "output": "/path/to/output.mp4",
      "image": "/home/viani/work/generated-assets/<name>.png",
      "position": "center", "scale": 1.0, "duration": 5
    }
```

For more end-to-end workflow examples, see [workflows.md](workflows.md).

---

## DaVinci Resolve — 162 Tools

### Querying (31 tools)

| Tool | Purpose |
|------|---------|
| `get_resolve_status` | Check bridge connection |
| `get_project_info` | Project name, resolution, frame rate |
| `get_project_list` | List all projects in current database |
| `get_database_list` | List available databases |
| `get_current_page` | Active page (Edit, Color, Fusion, Deliver, etc.) |
| `get_timeline_info` | Timeline name, duration, track counts, frame rate |
| `get_timeline_clips` | Clips on a track — name, duration, position, file path, color, enabled |
| `get_timeline_markers` | All timeline markers |
| `get_current_video_item` | Clip at current playhead position |
| `get_clip_properties` | Transform/compositing properties of a timeline clip |
| `get_clip_info` | Media pool clip info (resolution, fps, codec, file path) |
| `get_clip_metadata` | Media pool clip metadata fields |
| `get_clip_thumbnail` | Clip thumbnail image |
| `get_clip_markers` | Markers on a specific clip |
| `get_clip_flags` | Flags on a specific clip |
| `get_linked_items` | Items linked to a clip (audio↔video) |
| `get_takes` | Takes associated with a clip |
| `get_media_pool` | Media pool contents (current folder) |
| `get_media_pool_structure` | Full folder tree of media pool |
| `get_media_storage` | Media storage volumes and paths |
| `get_render_settings` | Current render configuration |
| `get_render_formats` | Available format/codec combinations |
| `get_render_resolutions` | Available render resolutions |
| `get_render_job_status` | Status of render jobs in queue |
| `get_quick_export_presets` | Available quick export presets |
| `get_node_graph` | Color node graph for a clip or timeline |
| `get_lut` | LUT applied to a specific node |
| `get_color_versions` | Local/remote color versions for a clip |
| `get_color_groups` | All color groups in the project |
| `get_fusion_comps` | Fusion compositions on a clip |
| `get_fairlight_presets` | Available Fairlight audio presets |
| `get_voice_isolation_state` | Voice isolation state (Studio only) |
| `get_keyframe_mode` | Current keyframe mode |
| `get_gallery_albums` | Gallery albums list |
| `get_album_stills` | Stills in a gallery album |

### Navigation

| Tool | Purpose |
|------|---------|
| `open_page` | Switch to Edit, Color, Fusion, Fairlight, Deliver, Media, Cut |
| `set_playhead` | Move playhead to frame or timecode |

### Timelines

| Tool | Purpose |
|------|---------|
| `create_timeline` | New empty timeline |
| `rename_timeline` | Rename current timeline |
| `duplicate_timeline` | Copy current timeline |
| `switch_timeline` | Switch to another timeline by name |
| `export_timeline` | Export to AAF, EDL, FCPXML, OTIO, CSV, DRT, ALE, Dolby Vision |
| `set_timeline_mark_in_out` | Set mark in/out points |
| `clear_timeline_mark_in_out` | Clear mark in/out points |

### Clips on Timeline

| Tool | Purpose |
|------|---------|
| `delete_timeline_clips` | Delete clips (with optional ripple) |
| `link_timeline_clips` | Link/unlink clips together |
| `create_compound_clip` | Merge clips into a compound clip |
| `create_fusion_clip` | Convert clip to a Fusion clip |
| `replace_clip` | Replace a media pool clip's source file |
| `set_clip_cache` | Set render cache mode on a clip |

### Markers & Flags

| Tool | Purpose |
|------|---------|
| `add_marker` | Add colored marker at frame with name/note |
| `delete_markers` | Delete markers by frame, color, or all |
| `add_clip_marker` | Add marker on a specific clip |
| `get_clip_markers` | Get markers on a clip |
| `delete_clip_markers` | Delete clip markers |
| `add_clip_flag` | Add flag to a clip |
| `get_clip_flags` | Get flags on a clip |
| `clear_clip_flags` | Clear all flags on a clip |

### Tracks

| Tool | Purpose |
|------|---------|
| `add_track` | Add video/audio/subtitle track |
| `delete_track` | Remove a track |
| `set_track_name` | Rename a track |
| `set_track_lock` | Lock/unlock a track |
| `set_track_enable` | Enable/disable a track |

### Media & Import

| Tool | Purpose |
|------|---------|
| `import_media` | Import files into media pool (Windows paths if WSL) |
| `import_media_from_storage` | Import from media storage volumes |
| `append_to_timeline` | Append media pool clips to end of timeline |
| `insert_to_timeline` | Insert clips at a specific frame |
| `set_clip_properties` | Set Pan, Tilt, Zoom, Rotation, Opacity, Crop, Composite Mode, Scaling |
| `set_clip_color` | Set clip color label |
| `set_clip_enabled` | Enable/disable a clip |

### Media Pool

| Tool | Purpose |
|------|---------|
| `navigate_media_pool` | Navigate to a specific folder |
| `create_media_pool_folder` | Create a subfolder |
| `get_clip_metadata` / `set_clip_metadata` | Read/write clip metadata fields |
| `set_pool_clip_property` | Set clip property in media pool |
| `move_media_pool_clips` | Move clips between folders |
| `delete_media_pool_clips` | Delete clips from media pool |
| `relink_media_pool_clips` | Relink offline clips to new paths |
| `unlink_media_pool_clips` | Unlink clips from source media |
| `auto_sync_audio` | Auto-sync audio to video clips |
| `import_timeline_from_file` | Import timeline from AAF/EDL/FCPXML/OTIO |
| `export_metadata` | Export metadata to CSV |
| `reveal_in_storage` | Reveal clip in media storage panel |
| `update_sidecar` | Update BRAW/R3D sidecar metadata |

### Titles & Generators

| Tool | Purpose |
|------|---------|
| `insert_title` | Insert Text+, Scroll, Lower Third at playhead |
| `insert_generator` | Insert generator (solid color, gradient, etc.) |
| `insert_fusion_composition` | Insert a Fusion composition |

### Color Grading

| Tool | Purpose |
|------|---------|
| `get_node_graph` | Get node graph for clip or timeline (nodes, LUTs, labels) |
| `set_lut` | Apply a LUT to a node (`node_index` 1-based, `lut_path` to .cube file) |
| `get_lut` | Get LUT path on a node |
| `export_lut` | Export LUT from a node |
| `refresh_lut_list` | Refresh Resolve's LUT discovery |
| `set_cdl` | Set CDL values (Slope, Offset, Power, Saturation) on a node |
| `apply_arri_cdl_lut` | Apply ARRI CDL + LUT to a clip |
| `apply_grade_from_drx` | Apply grade from a DRX (still) file |
| `copy_grades` | Copy grade from one clip to others |
| `reset_all_grades` | Reset all grades on a clip |
| `reset_node_colors` | Reset node label colors |
| `set_node_enabled` | Enable/disable a specific node |

### Color Versions & Groups

| Tool | Purpose |
|------|---------|
| `add_color_version` | Create a new local or remote color version |
| `get_color_versions` | List color versions for a clip |
| `load_color_version` | Switch to a specific version |
| `rename_color_version` | Rename a version |
| `delete_color_version` | Delete a version |
| `add_color_group` | Create a color group |
| `get_color_groups` | List all color groups |
| `assign_to_color_group` | Assign clip to a group |
| `remove_from_color_group` | Remove clip from group |
| `delete_color_group` | Delete a group |

### Fusion

| Tool | Purpose |
|------|---------|
| `get_fusion_comps` | List Fusion comps on a clip |
| `add_fusion_comp_to_clip` | Add a new comp |
| `load_fusion_comp_on_clip` | Load/switch to a comp |
| `rename_fusion_comp_on_clip` | Rename a comp |
| `delete_fusion_comp_on_clip` | Delete a comp |
| `export_fusion_comp_from_clip` | Export comp to file |
| `import_fusion_comp_to_clip` | Import comp from file |

### Audio

| Tool | Purpose |
|------|---------|
| `get_fairlight_presets` | List available Fairlight presets |
| `apply_fairlight_preset` | Apply preset to timeline |
| `insert_audio_at_playhead` | Insert audio file at playhead (Fairlight page) |
| `get_voice_isolation_state` | Get voice isolation state `[STUDIO ONLY]` |
| `set_voice_isolation_state` | Set voice isolation state `[STUDIO ONLY]` |

### Takes

| Tool | Purpose |
|------|---------|
| `add_take` | Add media pool clip as a take on a timeline clip |
| `get_takes` | List takes on a clip |
| `select_take` | Switch active take |
| `delete_take` | Remove a take |
| `finalize_take` | Finalize take selection |

### Proxy Media

| Tool | Purpose |
|------|---------|
| `link_proxy_media` | Link proxy file to a media pool clip |
| `unlink_proxy_media` | Unlink proxy from a clip |

### Gallery & Stills

| Tool | Purpose |
|------|---------|
| `get_gallery_albums` | List gallery albums |
| `create_gallery_album` | Create new album |
| `set_current_album` | Switch active album |
| `get_album_stills` | List stills in an album |
| `grab_still` | Grab still from current clip (Color page required) |
| `grab_all_stills` | Grab stills from all clips |
| `export_stills` / `import_stills` | Export/import DRX files |
| `delete_stills` | Delete stills |
| `set_still_label` | Set still label text |

### Rendering

| Tool | Purpose | Typical order |
|------|---------|---------------|
| `set_render_settings` | TargetDir, CustomName, resolution, frame rate, audio | 1st |
| `set_render_format` | Format (MP4, QuickTime...) and codec (H.264, H.265...) | 2nd |
| `set_render_mode` | Render mode (individual clips, single clip, etc.) | — |
| `add_render_job` | Queue the job | 3rd |
| `start_rendering` | Begin render | 4th |
| `get_render_job_status` | Poll job progress | — |
| `stop_rendering` | Abort render | — |
| `delete_render_job` | Remove job from queue | — |
| `get_render_resolutions` | Available output resolutions | — |
| `quick_export` | One-step export using a preset | — |
| `get_quick_export_presets` | List quick export presets | — |

### Presets

| Tool | Purpose |
|------|---------|
| `render_preset` | Load/save/delete/list/import/export render presets |
| `burnin_preset` | Manage burn-in overlay presets |
| `layout_preset` | Load/save/update/delete/export/import UI layout presets |
| `get_keyframe_mode` / `set_keyframe_mode` | Get/set keyframe mode |

### Project Management

| Tool | Purpose |
|------|---------|
| `get_project_list` | List all projects |
| `create_project` | Create a new project |
| `load_project` | Open a project by name |
| `delete_project` | Delete a project |
| `export_project` | Export project to .drp file |
| `import_project` | Import project from file |
| `archive_project` | Archive with media, cache, proxies |
| `navigate_project_folder` | Navigate project folder structure |
| `get_database_list` | List databases |
| `set_database` | Switch to a different database |
| `save_project` | Save current project |

### Project & Timeline Settings

| Tool | Purpose |
|------|---------|
| `set_project_setting` | Modify project settings |
| `set_timeline_setting` | Modify timeline settings |
| `export_current_frame` | Export current frame as image |
| `detect_scene_cuts` | Detect scene cuts in a clip |
| `create_subtitles_from_audio` | Auto-generate subtitle track |

### Studio-Only Features `[STUDIO ONLY]`

| Tool | What it does | Free Alternative |
|------|-------------|-----------------|
| `create_magic_mask` | Magic Mask (Neural Engine) | `remove_background_clip` (rembg/BiRefNet) |
| `regenerate_magic_mask` | Re-process Magic Mask | `remove_background_clip` |
| `stabilize_clip` | Neural Engine stabilization | — |
| `smart_reframe_clip` | Auto aspect ratio reframe | — |

### Local AI (Free replacements for Studio features)

| Tool | Replaces | Powered by |
|------|----------|-----------|
| `transcribe_timeline` | Studio subtitle generation | faster-whisper |
| `transcribe_file` | Studio subtitle generation | faster-whisper |
| `voice_isolate` | Studio Voice Isolation | Demucs v4 (Meta) |
| `voice_isolate_timeline` | Studio Voice Isolation | Demucs v4 |
| `remove_background` | Magic Mask (image) | rembg + BiRefNet |
| `remove_background_video` | Magic Mask (video) | rembg + BiRefNet |
| `remove_background_clip` | Magic Mask (timeline clip) | rembg + BiRefNet |

---

## Image Gen — 2 Tools

Three model tiers — pick based on speed vs. quality:

| | Model | Resolution | CPU Time | RAM | Best for |
|---|-------|-----------|----------|-----|----------|
| 🟢 Fast | `sdxs-512` | 512x512 | ~20s | ~2 GB | Backgrounds, textures, gradients |
| 🔵 Quality | `sdxl-turbo` | 512x512 | ~30s | ~11 GB | Detailed assets, good prompt adherence |
| 🟣 Premium | `sana-sprint` | 1024x1024 | ~2.5min | ~13 GB | Highest quality, best with GPU/NPU |

| Tool | Purpose |
|------|---------|
| `generate_image` | Generate an image from a text prompt. Params: `prompt` (str), `output` (file path), `model` (sdxs-512/sdxl-turbo/sana-sprint), `width`, `height`, `seed` |
| `list_image_models` | List available models with tier info, resolution, timing, and loaded status |

---

## Video Editor — 79 Tools

### Video Operations

`trim_video`, `resize_video`, `adjust_speed`, `convert_video`, `concatenate_videos`, `crossfade_videos`, `create_split_screen`, `create_picture_in_picture`, `create_side_by_side`, `create_video_from_images`, `transcode_video`, `transcode_for_web`

### Visual Effects

`add_text_overlay`, `add_animated_text`, `add_image_overlay`, `add_shape`, `add_transition`, `apply_blur_effect`, `apply_vignette`, `apply_sharpen`, `apply_ken_burns`, `apply_chroma_key`, `apply_color_grade`, `burn_subtitles`

### Audio

`extract_audio`, `trim_audio`, `concatenate_audio`, `mix_audio`, `fade_audio`, `adjust_audio_volume`, `adjust_audio_speed`, `normalize_audio`, `reverse_audio`, `split_audio`, `extract_audio_channel`, `convert_audio`, `remove_audio_section`, `get_audio_stats`

### AI / Analysis (requires API keys)

`describe_scene` (GPT-4V), `analyze_video_content` (GPT-4V), `search_visual_content`, `find_objects_in_video`, `compare_video_frames`, `generate_speech` (ElevenLabs), `clone_voice_from_audio` (ElevenLabs), `replace_spoken_word`, `list_cached_voices`, `clear_cached_voice`, `clear_all_cached_voices`

### Transcript-Based Editing

`extract_transcript`, `get_word_timestamps`, `find_in_transcript`, `trim_to_script`, `remove_by_transcript`

### Multi-Take Workflow

`create_multi_take_project` → `add_takes_to_project` → `analyze_takes` → `select_best_takes` → `assemble_best_takes` → `export_final_video`. Also: `list_multi_take_projects`.

### Timeline & Export

`create_timeline`, `add_to_timeline`, `view_timeline`, `list_timelines`, `jump_to_timeline_point`, `get_timeline_stats`, `generate_timeline`, `export_final_video`, `undo`, `redo`

### Diagrams

`generate_flowchart`, `generate_mind_map`, `generate_org_chart`

---

## Quick Reference

### Common Workflows

For detailed step-by-step workflows, see [workflows.md](workflows.md).

**Render to MP4:**
```
get_resolve_status → set_render_settings → set_render_format → add_render_job → start_rendering
```
Or one-step: `quick_export` with a preset name.

**Color Grade a Clip:**
```
open_page { "page": "color" }
→ get_node_graph { "track_type": "video", "track_index": 1, "clip_index": 0 }
→ set_lut { ... "node_index": 1, "lut_path": "C:\\LUTs\\my_look.cube" }
→ set_cdl { ... "cdl": { "NodeIndex": "1", "Slope": "1.1 1.0 0.9", ... } }
→ copy_grades { "source": {...}, "targets": [...] }
```

### Key Parameters

**`set_clip_properties`**: Pan, Tilt, ZoomX/Y (0-100), RotationAngle (-360-360), Opacity (0-100), CropLeft/Right/Top/Bottom, FlipX/Y (bool), CompositeMode (0=Normal, 4=Multiply, 5=Screen, 6=Overlay), Scaling (0=Project, 1=Crop, 2=Fit, 3=Fill, 4=Stretch).

**`set_cdl`**: NodeIndex (string, 1-based), Slope/Offset/Power (space-separated RGB, e.g. `"1.0 1.0 1.0"`), Saturation (string, e.g. `"1.0"`).

**`export_timeline` formats**: AAF, DRT, EDL, FCP_7_XML, FCPXML_1_8/1_9/1_10, HDR_10_PROFILE_A/B, TEXT_CSV, TEXT_TAB, DOLBY_VISION_VER_2_9/4_0/5_1, OTIO, ALE, ALE_CDL.

---

## Limitations

- **Resolve**: No keyframe animations via API — only static property values
- **Resolve**: Fusion node parameters (text content, effect values) require Fusion page UI
- **Resolve**: Transitions must be added manually from Effects Library
- **Resolve**: Gallery still grabs require Color page
- **Video Editor**: Background removal on video is CPU-bound — slow for long clips
- **Video Editor**: AI features (GPT-4V, ElevenLabs) require respective API keys
