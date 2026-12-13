<h1 align="center">Capo - Live Clip Launching and Arrangement for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat" alt="Version 2026"></p>

<p align="center"><i>Capo - clip launching, scene grid, live performance, session arrangement</i></p>

<p align="center"><img src="./assets/cover.png" alt="Capo on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Click to Install</h2>

<p align="center">
  <a href="https://brucejain.github.io/capo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Capo

Capo is a Windows application for organizing clip-launching sessions into scenes and arranging them on a live performance grid. It is developed by NCH Software, a maker of audio and media tools.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Audio | Any DirectSound output device | Low-latency ASIO interface |
| Storage | 500 MB free space | 2 GB free space for clip libraries |
| Grid | 8x8 launch grid | Expanded grid with 16+ scenes |

## Recipes

### Recipe 1: Create a scene from scratch

Build a fresh scene and populate it with the clips you need for a set.

1. Click File > New Session and name the project.
2. In the grid, right-click the first free scene column and choose Add Scene.
3. Drag audio files from the browser onto the empty clip slots in that column.
4. Press the scene's launch arrow to audition the whole column at once.

**Gotcha:** Clips dropped into different rows stay synced only when each row's launch mode is set to Beat, not Trigger.

### Recipe 2: Assign clips to launch rows

Route overlapping loops to separate rows so they play together without cutting each other off.

1. Open the Grid Settings dialog from the View menu.
2. Set the number of rows to match your instrument groups.
3. Drag each clip to its dedicated row, keeping one type of loop per row.
4. Set the row mode to Beat and confirm the sync interval.

**Gotcha:** Two clips on the same row will always interrupt each other, so keep simultaneous loops on distinct rows.

### Recipe 3: Build a performance set from saved scenes

Chain finished scenes into a running order you can trigger live.

1. Switch to the Arrangement view with the tab at the top.
2. Drag scenes from the library into the arrangement timeline.
3. Set the gap between scenes in the Scene Properties panel.
4. Save the arrangement as a session file from File > Save As.

**Gotcha:** Scene gaps shorter than one bar can clip the tail of a reverb-heavy loop, so audition before saving.

### Recipe 4: Record a live launch session

Capture a performance as you trigger scenes by hand and turn it into an editable sequence.

1. Arm recording from the transport bar with the Capture button.
2. Launch scenes and clips in the order you want them recorded.
3. Press Stop when the performance ends.
4. Open the captured sequence in the arranger and adjust timing.

**Gotcha:** Recording captures launches only, so any live automation you tweak by hand must be re-recorded separately.

### Recipe 5: Map a MIDI controller to the grid

Bind hardware pads to clip slots so you can launch without touching the mouse.

1. Open Settings > MIDI and select your connected controller.
2. Click MIDI Learn and then click a clip slot in the grid.
3. Press the hardware pad you want to bind to that slot.
4. Repeat across the grid and save the mapping profile.

**Gotcha:** Switching controller profiles overwrites stored mappings unless you save each as a named profile first.

### Recipe 6: Export the arrangement to audio
​
Render your finished arrangement to a single audio file for sharing.

1. Choose File > Export > Audio Mixdown.
2. Select the WAV or MP3 format and set sample rate and bit depth.
3. Set the export range to the full arrangement timeline.
4. Click Export and pick a destination folder.

**Gotcha:** Export uses the master output bus, so muted tracks stay silent in the file even if they appear in the grid.

## FAQ

### How do scenes differ from the arrangement timeline?

A scene is a vertical column of clips launched as one unit. The arrangement timeline is a separate view where scenes are chained end to end into a full set order.

### Can Capo work without an external audio interface?

Yes. Capo runs on the default Windows audio device, and an ASIO interface is only needed for lower latency during live triggering.

### What file formats can I drop into clip slots?

WAV, AIFF, MP3, and FLAC files import into clip slots. Capo stores references to the originals rather than copying them into the session.

### Does MIDI Learn persist between sessions?

MIDI mappings save to the active controller profile. If you change profiles without saving, the previous grid bindings are lost.
​
## Notes

Capo is a product of NCH Software. Windows is a trademark of Microsoft Corporation. Other product and company names mentioned may be trademarks of their respective owners.

<!-- m:6dcc25440b -->

