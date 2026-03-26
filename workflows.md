# Video Production Workflows

End-to-end workflows combining DaVinci Resolve and Video Editor MCP tools.

## Workflow 1: Full Resolve Edit Pipeline

**Scenario**: Import footage, build a timeline, add titles, and render.

```
Step 1: Verify connection
  → get_resolve_status

Step 2: Import footage
  → import_media { "file_paths": ["/path/to/clip1.mp4", "/path/to/clip2.mp4"] }

Step 3: Check media pool
  → get_media_pool

Step 4: Create a new timeline
  → create_timeline { "name": "Main Edit" }

Step 5: Append clips in order
  → append_to_timeline { "clip_names": ["clip1.mp4", "clip2.mp4"] }

Step 6: Review what's on the timeline
  → get_timeline_info
  → get_timeline_clips { "track_type": "video", "track_index": 1 }

Step 7: Add a title card
  → set_playhead { "frame": 0 }
  → insert_title { "title_name": "Text+" }

Step 8: Transform a clip (zoom in, reposition)
  → set_clip_properties {
      "track_type": "video", "track_index": 1, "clip_index": 1,
      "properties": { "ZoomX": 120, "ZoomY": 120, "Pan": -50 }
    }

Step 9: Add markers for review
  → add_marker { "frame": 150, "color": "Green", "name": "Intro ends" }
  → add_marker { "frame": 500, "color": "Red", "name": "Fix audio" }

Step 10: Render
  → set_render_settings { "settings": { "TargetDir": "/path/to/output", "CustomName": "v1", "SelectAllFrames": true } }
  → set_render_format { "format": "MP4", "codec": "H265" }
  → add_render_job
  → start_rendering
```

## Workflow 2: Color Grading Pipeline

**Scenario**: Apply LUTs, set CDL values, copy grades across clips.

```
Step 1: Switch to Color page
  → open_page { "page": "color" }

Step 2: Inspect the node graph
  → get_node_graph { "track_type": "video", "track_index": 1, "clip_index": 0 }

Step 3: Apply a LUT to node 1
  → set_lut {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "node_index": 1, "lut_path": "/path/to/LUTs/cinematic_look.cube"
    }

Step 4: Fine-tune with CDL on the same node
  → set_cdl {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "cdl": { "NodeIndex": "1", "Slope": "1.1 1.0 0.9", "Offset": "0.02 0 -0.01",
               "Power": "1.0 1.0 1.0", "Saturation": "1.15" }
    }

Step 5: Save this look as a version
  → add_color_version {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "version_name": "Warm Look", "version_type": "local"
    }

Step 6: Copy grade to other clips
  → copy_grades {
      "source": { "trackType": "video", "trackIndex": 1, "clipIndex": 0 },
      "targets": [
        { "trackType": "video", "trackIndex": 1, "clipIndex": 1 },
        { "trackType": "video", "trackIndex": 1, "clipIndex": 2 }
      ]
    }

Step 7: Grab a still for reference
  → grab_still

Alternative — apply from a DRX file:
  → apply_grade_from_drx {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "drx_path": "/path/to/grades/my_look.drx", "grade_mode": 0
    }
```

## Workflow 3: Project Management

**Scenario**: Create project, work on it, archive for backup.

```
Step 1: List existing projects
  → get_project_list

Step 2: Create a new project
  → create_project { "project_name": "Client Video 2026" }

Step 3: Load an existing project
  → load_project { "project_name": "Client Video 2026" }

Step 4: Export project as .drp
  → export_project { "project_name": "Client Video 2026", "file_path": "/path/to/exports/client_2026.drp" }

Step 5: Full archive with media
  → archive_project {
      "project_name": "Client Video 2026",
      "file_path": "/path/to/archives/client_2026.dra",
      "archive_src_media": true,
      "archive_render_cache": true,
      "archive_proxy_media": false
    }

Step 6: Switch database
  → get_database_list
  → set_database { "database_name": "Production DB" }
```

## Workflow 4: Fusion Compositions

**Scenario**: Manage Fusion compositions on clips.

```
Step 1: List existing comps on a clip
  → get_fusion_comps { "track_type": "video", "track_index": 1, "clip_index": 0 }

Step 2: Add a new comp
  → add_fusion_comp_to_clip {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "comp_name": "Title Animation"
    }

Step 3: Load a specific comp
  → load_fusion_comp_on_clip {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "comp_name": "Title Animation"
    }

Step 4: Export comp for reuse
  → export_fusion_comp_from_clip {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "comp_name": "Title Animation",
      "file_path": "/path/to/comps/title_anim.setting"
    }

Step 5: Import comp to another clip
  → import_fusion_comp_to_clip {
      "track_type": "video", "track_index": 1, "clip_index": 3,
      "file_path": "/path/to/comps/title_anim.setting"
    }
```

## Workflow 5: Transcribe and Create Subtitles

**Scenario**: Auto-generate subtitles from timeline audio.

```
Step 1: Transcribe
  → transcribe_timeline { "model_size": "small", "language": "en" }

Step 2: Auto-create subtitle track
  → create_subtitles_from_audio { "model_size": "small", "language": "en" }

Alternative — transcribe a standalone file:
  → transcribe_file { "file_path": "/path/to/narration.wav", "model_size": "small" }
```

## Workflow 6: Voice Isolation

**Scenario**: Separate vocals from background music/noise.

```
Step 1: Isolate from timeline audio
  → voice_isolate_timeline { "model": "htdemucs", "stems": "vocals" }
  Returns: paths to vocals.wav and no_vocals.wav

Step 2: Import isolated vocals back
  → import_media { "file_paths": ["/path/to/vocals.wav"] }

Step 3: Add to a new audio track
  → add_track { "track_type": "audio" }
  → append_to_timeline { "clip_names": ["vocals.wav"] }

Alternative — isolate from any file:
  → voice_isolate { "file_path": "/path/to/interview.wav", "stems": "vocals" }
```

## Workflow 7: Background Removal

**Scenario**: Remove background from a clip.

```
For a single image:
  → remove_background { "file_path": "/path/to/photo.jpg", "model": "birefnet-general" }

For video (~1-2s per frame on CPU):
  → remove_background_video {
      "file_path": "/path/to/talker.mp4",
      "model": "birefnet-general",
      "output_format": "matte_video"
    }

For a timeline clip:
  → remove_background_clip {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "model": "birefnet-general"
    }

With Studio: create_magic_mask for Neural Engine segmentation
  → create_magic_mask {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "mode": "BI"
    }
```

## Workflow 8: Take Management in Resolve

**Scenario**: Manage alternate takes on timeline clips.

```
Step 1: Add a take from media pool
  → add_take {
      "track_type": "video", "track_index": 1, "clip_index": 0,
      "media_pool_clip_name": "interview_take2.mp4"
    }

Step 2: List takes
  → get_takes { "track_type": "video", "track_index": 1, "clip_index": 0 }

Step 3: Switch to a different take
  → select_take { "track_type": "video", "track_index": 1, "clip_index": 0, "take_index": 1 }

Step 4: Finalize selection
  → finalize_take { "track_type": "video", "track_index": 1, "clip_index": 0 }
```

## Workflow 9: Fairlight Audio

**Scenario**: Apply audio presets and insert audio on the Fairlight page.

```
Step 1: Switch to Fairlight page
  → open_page { "page": "fairlight" }

Step 2: List available presets
  → get_fairlight_presets

Step 3: Apply a preset
  → apply_fairlight_preset { "preset_name": "Dialogue Enhance" }

Step 4: Insert audio at playhead
  → insert_audio_at_playhead { "media_path": "/path/to/sfx.wav" }
```

## Workflow 10: Quick Export & Render Presets

**Scenario**: One-step export or preset-based rendering.

```
Quick Export:
  → get_quick_export_presets
  → quick_export { "preset_name": "H.265 Master", "params": { "TargetDir": "/path/to/output" } }

Render Presets:
  → render_preset { "action": "list" }
  → render_preset { "action": "load", "preset_name": "YouTube 4K" }
  → add_render_job
  → start_rendering
  → get_render_job_status

Save current settings as preset:
  → render_preset { "action": "saveAs", "preset_name": "My Custom Preset" }
```

## Workflow 11: Timeline Export & Interchange

**Scenario**: Export timeline for use in other NLEs.

```
Export as FCPXML (for Final Cut Pro):
  → export_timeline { "file_name": "/path/to/edit.fcpxml", "export_type": "FCPXML_1_10" }

Export as AAF (for Pro Tools / Avid):
  → export_timeline { "file_name": "/path/to/edit.aaf", "export_type": "AAF", "export_subtype": "EXPORT_AAF_NEW" }

Export as EDL:
  → export_timeline { "file_name": "/path/to/edit.edl", "export_type": "EDL", "export_subtype": "EXPORT_CDL" }

Export as OTIO:
  → export_timeline { "file_name": "/path/to/edit.otio", "export_type": "OTIO" }

Import from file:
  → import_timeline_from_file { "file_path": "/path/to/external.fcpxml" }
```

## Workflow 12: File-Based Video Edit (Video Editor MCP)

**Scenario**: Trim, add text, apply effects, and export — no Resolve needed.

```
Step 1: Get video info
  → get_video_info { "input": "/path/to/raw.mp4" }

Step 2: Trim to the good part
  → trim_video { "input": "/path/to/raw.mp4", "output": "/path/to/trimmed.mp4", "startTime": 5.0, "endTime": 60.0 }

Step 3: Add a title overlay
  → add_text_overlay {
      "input": "/path/to/trimmed.mp4", "output": "/path/to/titled.mp4",
      "text": "My Video Title", "position": "top-center",
      "fontSize": 48, "fontColor": "white", "startTime": 0, "duration": 5
    }

Step 4: Apply color grade
  → apply_color_grade { "input": "/path/to/titled.mp4", "output": "/path/to/graded.mp4", ... }

Step 5: Optimize for web
  → transcode_for_web { "input": "/path/to/graded.mp4", "output": "/path/to/web.mp4" }
```

## Workflow 13: Transcript-Based Editing (Video Editor MCP)

**Scenario**: Edit video by editing text.

```
Step 1: Extract transcript
  → extract_transcript { "input": "/path/to/video.mp4" }

Step 2: Search for sections
  → find_in_transcript { "transcriptPath": "/path/to/transcript.json", "query": "um" }

Step 3: Remove unwanted text
  → remove_by_transcript {
      "input": "/path/to/video.mp4", "output": "/path/to/cleaned.mp4",
      "transcriptPath": "/path/to/transcript.json", "textToRemove": "um so basically"
    }

Step 4: Or keep only matching script
  → trim_to_script {
      "input": "/path/to/video.mp4", "output": "/path/to/scripted.mp4",
      "transcriptPath": "/path/to/transcript.json",
      "script": "Welcome to the show. Today we're going to talk about..."
    }
```

## Workflow 14: Multi-Take Production (Video Editor MCP)

**Scenario**: Multiple takes of a script, AI picks the best.

```
Step 1: Create project with sections
  → create_multi_take_project {
      "name": "Product Demo",
      "sections": [
        { "name": "Intro", "script": "Welcome to our product demo" },
        { "name": "Features", "script": "Let me show you the key features" },
        { "name": "Outro", "script": "Thanks for watching" }
      ]
    }

Step 2: Add takes → analyze → select → assemble → export
  → add_takes_to_project { "projectId": "...", "takes": [...] }
  → select_best_takes { "projectId": "..." }
  → assemble_best_takes { "projectId": "..." }
  → export_final_video { "projectId": "...", "quality": "high" }
```

## Workflow 15: Voice Cloning + TTS (Video Editor MCP)

**Scenario**: Clone a voice, generate new narration.

```
Step 1: Clone voice (needs 30-60s clear speech)
  → clone_voice_from_audio { "audioPath": "/path/to/sample.wav", "voiceName": "Narrator" }

Step 2: Generate speech
  → generate_speech {
      "text": "Welcome to our channel...", "output": "/path/to/narration.mp3",
      "voiceID": "<voice-id>", "stability": 0.6, "similarity": 0.8
    }

Step 3: Replace a word in existing audio
  → replace_spoken_word { "input": "...", "output": "...", "word": "mistake", "replacement": "correction", "voiceID": "..." }
```

## Workflow 16: Combined — Video Editor AI + Resolve

**Scenario**: Use Video Editor for AI processing, bring results into Resolve.

```
Step 1: Extract and process audio (Video Editor)
  → extract_audio { "input": "/path/to/footage.mp4", "output": "/path/to/audio.wav" }
  → clone_voice_from_audio { "audioPath": "/path/to/audio.wav", "voiceName": "Host" }
  → generate_speech { "text": "New intro...", "output": "/path/to/narration.mp3", "voiceID": "..." }

Step 2: Import into Resolve
  → import_media { "file_paths": ["/path/to/footage.mp4", "/path/to/narration.mp3"] }

Step 3: Build timeline + color grade
  → create_timeline { "name": "Final Cut" }
  → append_to_timeline { "clip_names": ["footage.mp4"] }
  → open_page { "page": "color" }
  → set_lut { ... }

Step 4: Render
  → quick_export { "preset_name": "H.265 Master" }
```
