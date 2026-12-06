# Sakura Point-Lines

An interactive WebGL point-cloud sakura visualizer built in a single HTML file ([`index.html`](index.html)).

## Features

- **3D Point-Cloud Sakura**: Parametric curved petals with natural veining, cupping, calyxes, stamens, buds, and leaves rendered as illuminated 3D point clouds.
- **Zoom-to-Trees Morph**: Zoomed out shows a single sakura flower (with 360° blossoms and the `BLOSSOM` word in the Sarina font); scrolling or pinching in smoothly transforms it into a grove of 5 sakura blossom trees.
- **Physics & Falling Petals**: Spring-damper branch sway, centrifugal petal flare on spin, and continuous drifting petals with gravity, wind gusts, and aerodynamic torque.
- **Background Music**: Plays the included local audio track (`Termula - tender defense — acoustripped (Official Visualizer).mp3`) with a toggle button in the bottom-right corner.

## Controls

| Input | Action |
| --- | --- |
| **Drag** | Spin & tilt the 3D scene |
| **Scroll / Pinch** | Zoom in/out (morphs between single flower and 5 trees) |
| **Tap / Click** | Shake the branch and release a burst of falling petals |
| **Spacebar** | Pause / resume animation |
| **Tilt (Mobile)** | Shift gravity direction for falling petals & bokeh dust |
| **Music Button** | Toggle background music on/off |

## Running Locally

Open `index.html` directly in a modern browser, or serve the folder with any static HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Files

- `index.html` — WebGL shaders, procedural geometry, physics simulation, and UI
- `icons8-blossom-50.png` — Page favicon
- `Termula - tender defense — acoustripped (Official Visualizer).mp3` — Background music track
