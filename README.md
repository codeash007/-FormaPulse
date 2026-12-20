# FormaPulse

**FormaPulse** is an interactive 3D laboratory that turns scientific, mechanical, architectural and vehicle forms into explorable particle-based scenes. Users can browse 3D objects, inspect their parts, and control the scene with hand gestures and a snap/flick interaction through the camera and microphone.

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20FormaPulse-c9a66b?style=for-the-badge&logo=vercel&logoColor=11151a)](https://3-d-animated-ml.vercel.app/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-f7df1e?style=for-the-badge&logo=javascript&logoColor=11151a)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Three.js](https://img.shields.io/badge/3D-Three.js-black?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/Hand%20Tracking-MediaPipe-4285f4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/web_js)

</div>

## Overview

FormaPulse combines a dark glass-style interface with a particle-based 3D scene. It includes selectable collections of objects from anatomy, biology, engines, vehicles, machines and landmarks. Each object includes a short factual description and inspectable parts that can be highlighted with a pointing gesture.

The public repository contains the compiled, publicly served Vite export of the application inside [`formapulse-public-files.zip`](formapulse-public-files.zip). The original editable source repository is not included in the export.

## Key Features

- Interactive particle-based 3D forms rendered in the browser.
- Six object collections: Wonders, Anatomy, Biology, Engines, Vehicles and Machines.
- Camera-based hand landmark tracking using MediaPipe Tasks Vision.
- Gesture controls for assembling, exploding, selecting, navigating and transforming objects.
- Snap/flick interaction using the Web Audio API microphone analyser.
- Part inspection through the pointing gesture.
- Optional hand-marker modes: Off, Subtle and Full.
- On-screen scene state, current gesture, hand openness and exploded-view meters.
- Local-first privacy model: camera and microphone data are processed in the browser and are not recorded or uploaded by the app.
- Responsive dark interface with a collapsible information panel and object picker.

## 🎬 Project Demo

The original FormaPulse demo video is hosted on Google Drive. Click the real video thumbnail below to open and play the MP4:

[![Play the FormaPulse project demo](docs/assets/formapulse-demo-thumbnail.webp)](https://drive.google.com/file/d/1D4MQwA08sX9GbsjXFFqNdcaPN-mbT2Bt/view?usp=drivesdk)

This thumbnail was extracted from the user-provided original MP4 demo. The video is approximately 107 seconds long in 4K/60fps format. It remains hosted at the supplied Google Drive URL because the original file is approximately 663 MB, exceeding GitHub's standard 100 MB repository file limit.

The live application is also available at the [FormaPulse Vercel deployment](https://3-d-animated-ml.vercel.app/).

FormaPulse requests camera and microphone permission only after the user selects **Enable camera & mic**. Without permission, visitors can still browse the object picker and inspect the interface.

## Technologies and Tools

| Area | Technology |
| --- | --- |
| 3D rendering | Three.js, WebGL, particle geometry and canvas rendering |
| Hand tracking | MediaPipe Tasks Vision `HandLandmarker` |
| Gesture processing | Hand landmarks, openness scoring, pinch distance and gesture classification |
| Audio interaction | Web Audio API, `AudioContext`, analyser and high-pass filtering |
| Background processing | Web Worker in `hand-worker.js` |
| Front end | HTML, CSS and modern JavaScript ES modules |
| Build/export | Vite production bundle |
| Runtime assets | MediaPipe Vision bundle, WASM files and `hand_landmarker.task` |
| Deployment | Static hosting; the current public deployment is on Vercel |

## How Hand Gesture Detection Works

1. The user selects **Enable camera & mic**. The app requests camera and microphone access with browser APIs.
2. Camera frames are read from the local video element and sent to `hand-worker.js`.
3. The worker loads MediaPipe Tasks Vision and runs the Hand Landmarker model using the bundled WASM runtime and `hand_landmarker.task` model.
4. The detected 21-point hand landmarks are converted into normalized hand features, including palm position, index-finger position, pinch distance and openness.
5. The application classifies the current pose as `open`, `relaxed`, `fist`, `peace`, `three`, `point`, `pinch` or `none`.
6. The scene controller maps those gestures to particle and object actions:

| Gesture | Interaction |
| --- | --- |
| Snap / flick | Summon or dismiss the current object |
| Fist | Close the object and follow the fist position |
| Open hand | Pull the object apart according to hand openness |
| Both hands | Spread to explode, move to reposition and twist to rotate |
| Point | Highlight a model part and show its description |
| Peace sign | Move to the next object |
| Three fingers | Move to the previous object |
| Pinch with both hands | Stretch to zoom and move hands together to spin |

7. Separately, the microphone analyser listens for a snap-like transient. If audio permission is unavailable, the app falls back to a hand flick interaction.

## Object Collections

The deployed interface exposes the following collections:

- **Wonders:** Eiffel Tower, Great Pyramid of Giza, Taj Mahal, Colosseum, Great Wall of China, Stonehenge, Chichén Itzá, Machu Picchu, Christ the Redeemer, Petra and Statue of Liberty.
- **Anatomy:** Human Heart, Human Brain, Lungs, Human Eye, Human Ear, Kidney, Human Molar, Human Skull, Human Skeleton and Knee Joint.
- **Biology:** DNA Double Helix and Animal Cell.
- **Engines:** Turbofan Jet Engine, V8 Car Engine, Steam Locomotive and F-1 Rocket Engine.
- **Vehicles:** Wind Turbine, Mechanical Watch, Airliner, Saturn V Rocket, Sports Car, Motorcycle and other selectable vehicle/machine forms exposed by the bundle.
- **Machines:** Additional mechanical forms exposed through the object picker.

The object picker and compiled bundle are the source of truth for the currently available items.

## Running the Public Build Locally

Because the application uses ES modules, workers, WASM files and model assets, serve it over HTTP rather than opening `index.html` directly with `file://`.

### 1. Clone the repository

```bash
git clone https://github.com/codeash007/-FormaPulse.git
cd -FormaPulse
```

### 2. Extract the public build

```bash
unzip formapulse-public-files.zip
cd formapulse-public
```

### 3. Start a local static server

With Python:

```bash
python3 -m http.server 8080
```

Or with Node.js:

```bash
npx serve .
```

Open `http://localhost:8080` in a modern browser such as Chrome or Edge. Allow camera and microphone access when prompted to use gesture controls.

> This repository contains a compiled production export, so there is no `package.json` or development build command in the current archive. Do not remove or rename the bundled `mediapipe/`, `models/`, `hand-worker.js` or `assets/` paths.

## Project Screenshots

### Start screen

![FormaPulse start screen](docs/assets/formapulse-start-screen.webp)

The start screen explains the camera and microphone interactions and lets users enter the interactive 3D laboratory. The live application provides the complete rendered scene after the interface is opened.

## Folder Structure

### Repository

```text
-FormaPulse/
├── README.md
├── docs/
│   └── assets/
│       ├── formapulse-demo-thumbnail.webp
│       └── formapulse-start-screen.webp
└── formapulse-public-files.zip
```

### Contents of `formapulse-public-files.zip`

```text
formapulse-public/
├── index.html                         # Application shell and UI controls
├── hand-worker.js                     # Worker that runs hand tracking off the UI thread
├── README.txt                         # Public-export provenance note
├── assets/
│   ├── index-CNP8x7Ks.js              # Compiled application bundle
│   └── index-CIFvMWqR.css             # Compiled application styles
├── mediapipe/
│   ├── vision_bundle.js               # MediaPipe Vision runtime
│   └── wasm/
│       ├── vision_wasm_internal.js
│       ├── vision_wasm_internal.wasm
│       ├── vision_wasm_nosimd_internal.js
│       └── vision_wasm_nosimd_internal.wasm
└── models/
    └── hand_landmarker.task             # Hand Landmarker model
```

## Privacy and Browser Requirements

FormaPulse needs a modern browser with WebGL, camera access and microphone access for full interaction. The application displays a privacy message in the start screen and states that video and audio are not recorded or uploaded. Permissions can be denied; object browsing remains available without hand control.

## Author

**Created by Ashish Dubey**

- GitHub: [@codeash007](https://github.com/codeash007)
- LinkedIn: **Add your LinkedIn profile URL here**

## License and Export Notes

No license file or editable source code was present in the inspected repository export. Add a license before accepting external contributions or redistributing the bundle.
