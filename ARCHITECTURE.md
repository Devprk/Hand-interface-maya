# Architecture — M.A.Y.A Hand Gesture Interface

## 1. Overview

The application is a client-side React experience. It uses the webcam as input to MediaPipe Hand Landmarker, interprets detected hand landmarks as control signals, and updates a Three.js scene containing an animated particle system.

There is no application backend or database in the supplied source. Rendering, gesture interpretation, and UI status updates run in the browser.

## 2. High-Level Architecture

The diagram below summarizes the main browser, React, hand-tracking, Three.js rendering, and HUD layers.

![M.A.Y.A system architecture](docs/images/system-architecture.png)

```text
Browser
  |
  +-- React entry point
  |     |
  |     +-- App
  |           |
  |           +-- StarkLabGestureCommand
  |                 |
  |                 +-- Webcam video element
  |                 |      |
  |                 |      +-- MediaPipe Hand Landmarker
  |                 |              |
  |                 |              +-- Hand landmarks
  |                 |                      |
  |                 |                      +-- Gesture interpretation
  |                 |
  |                 +-- Gesture / camera state
  |                 |
  |                 +-- Three.js scene
  |                        |
  |                        +-- Particle geometry and shader material
  |                        +-- Perspective camera
  |                        +-- WebGL renderer
  |                        +-- EffectComposer
  |                               |
  |                               +-- RenderPass
  |                               +-- UnrealBloomPass
  |
  +-- HUD status elements
```

## 3. Application Startup

1. `index.html` provides the root DOM element.
2. `src/main.jsx` imports the global stylesheet and mounts the React application using `createRoot`.
3. `src/App.jsx` renders `StarkLabGestureCommand`.
4. `StarkLabGestureCommand.jsx` initializes the Three.js scene and MediaPipe hand tracking inside a React `useEffect`.
5. The animation loop renders the particle scene while the prediction loop processes webcam frames.

## 4. Main Modules

### `src/main.jsx`

- React application entry point.
- Imports `src/index.css`.
- Mounts the `App` component inside the HTML root element.

### `src/App.jsx`

- Root React component.
- Renders `StarkLabGestureCommand`.
- Applies the dark page background.

### `src/StarkLabGestureCommand.jsx`

This is the main feature module. It owns the webcam element, hand tracking, 3D scene, gesture state, animation loop, and heads-up display.

Main responsibilities:

- Creates a Three.js scene, perspective camera, and WebGL renderer.
- Creates a particle `BufferGeometry` and custom `ShaderMaterial`.
- Configures `EffectComposer`, `RenderPass`, and `UnrealBloomPass`.
- Defines particle formations and transitions between them.
- Loads MediaPipe Tasks Vision and creates a `HandLandmarker`.
- Requests webcam access with `navigator.mediaDevices.getUserMedia`.
- Processes video frames and interprets detected hand landmarks.
- Updates the camera and particle positions.
- Displays current formation, control mode, hand status, and command status.
- Cleans up animation frames, rendering resources, event listeners, and webcam tracks when the component unmounts.

### `src/index.css` and `src/App.css`

- Contain the global and application styles.
- The primary interface HUD and canvas layout are also styled inline in `StarkLabGestureCommand.jsx`.

### `vite.config.js`

- Configures Vite with the React plugin.

### `package.json`

- Defines development, build, preview, and lint scripts.
- Declares React, Three.js, and MediaPipe Tasks Vision dependencies.

## 5. Hand Tracking and Gesture Flow

The following visual shows the webcam-to-landmark pipeline and the three gesture-control branches.

![Gesture processing flow](docs/images/gesture-processing-flow.png)

```text
Webcam stream
    |
    v
HTML video element
    |
    v
MediaPipe HandLandmarker
    |
    v
Landmark results (up to two hands)
    |
    v
handleGestures()
    |
    +-- No hand detected
    |      +-- Set auto-pilot mode
    |      +-- Allow automatic scene rotation
    |
    +-- One hand detected
    |      +-- Use hand position to control scene rotation
    |      +-- Measure thumb-tip / index-finger-tip distance
    |      +-- Pinch detected: advance to next formation
    |
    +-- Two hands detected
           +-- Measure distance between the two wrist landmarks
           +-- Map distance to camera zoom
```

### Controls implemented in the source

| Input | Result |
| --- | --- |
| No hand detected | Auto-pilot rotation |
| One hand moving | Controls scene rotation |
| Thumb and index finger brought close together | Advances to the next particle formation, subject to cooldown |
| Two hands moving closer or farther apart | Controls camera zoom |

The source uses the hand landmark at index `9` for one-hand position, landmarks `4` and `8` for pinch distance, and landmark `0` on each hand for the two-hand distance calculation.

## 6. Particle Rendering Pipeline

1. A `THREE.Scene` and `THREE.PerspectiveCamera` are created.
2. A `THREE.BufferGeometry` stores particle positions and per-particle random values.
3. A custom `THREE.ShaderMaterial` animates small particle offsets and calculates glowing point appearance.
4. `THREE.Points` adds the particle system to the scene.
5. `EffectComposer` runs the render pass and Unreal Bloom post-processing pass.
6. The animation loop interpolates current particle positions toward the active formation's target positions.
7. The camera is updated from hand-control state or auto-pilot state.
8. The composer renders the final frame.

The desktop configuration uses 25,000 particles; the mobile configuration uses 8,000 particles.

## 7. Particle Formations

The source defines four formations:

- **SPHERE ANALYSIS** — arranges particles over a sphere.
- **LATTICE GRID** — places particles in a three-dimensional grid.
- **ORBITAL RINGS** — arranges particles in several circular rings.
- **VORTEX FIELD** — arranges particles along a rising spiral/vortex.

A pinch advances the formation index, wrapping around to the first formation after the last one. The particle positions are interpolated toward the new target positions to create a transition.

## 8. External Runtime Assets

MediaPipe runtime assets are loaded from remote URLs in the component:

- MediaPipe WASM files: jsDelivr CDN.
- Hand Landmarker model: Google Cloud Storage.

The browser therefore needs network access for these assets unless the implementation is changed to serve them locally.

## 9. Resource Lifecycle

The component's effect cleanup:

- Removes the window resize listener.
- Cancels the rendering and prediction animation frames.
- Disposes particle geometry and shader material.
- Disposes the WebGL renderer and effect composer.
- Removes the renderer canvas from its container.
- Stops webcam media tracks.

## 10. Current Scope and Limitations

- The application is a frontend-only demo; no backend API or persistent data store is present.
- Camera access is required for hand gesture controls.
- MediaPipe initialization errors are written to the browser console.
- The source requests the GPU delegate for MediaPipe; device/browser support may affect initialization.
- The app depends on WebGL and remotely loaded MediaPipe assets.
- Gesture thresholds and camera/particle settings are currently defined in the main component rather than a separate configuration module.
