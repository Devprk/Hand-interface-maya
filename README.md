# M.A.Y.A // Hand Gesture Interface

A browser-based 3D particle interface controlled with hand movements. The project combines React, Three.js, and MediaPipe Tasks Vision to render animated particle formations and respond to webcam-based hand tracking.

## Features

- Real-time hand landmark detection using MediaPipe Hand Landmarker.
- 3D particle rendering with Three.js and WebGL.
- Bloom post-processing for a glowing visual effect.
- Four particle formations:
  - Sphere Analysis
  - Lattice Grid
  - Orbital Rings
  - Vortex Field
- One-hand movement controls the scene rotation.
- Pinching the thumb and index finger advances to the next particle formation.
- Using two detected hands controls the camera zoom based on the distance between the hands.
- Automatic rotation when no hand is detected.
- Responsive rendering settings for mobile and desktop devices.
- On-screen status display for hand sensors, current mode, formation, and command.

## Tech Stack

- React 19
- Vite 7
- Three.js
- MediaPipe Tasks Vision
- JavaScript (ES modules)
- HTML and CSS

## Requirements

- Node.js and npm.
- A modern browser with WebGL support (Google Chrome or Microsoft Edge recommended).
- A working webcam.
- Internet access on first run, since the MediaPipe WASM runtime and hand-landmarker model are loaded from CDNs.

## Getting Started

### 1. Download or clone the repository

```bash
git clone <your-repository-url>
cd handinterfacemaya-main
```

If you downloaded the ZIP file, extract it and open the extracted project folder in VS Code.

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your browser. It is usually:

```text
http://localhost:5173/
```

Keep the terminal open while using the application. Press `Ctrl + C` to stop the development server.

## How to Use

1. Open the application in a supported browser.
2. Allow camera access when the browser requests it.
3. Place one or both hands in view of the webcam.
4. Move one hand to rotate the 3D particle scene.
5. Bring the thumb and index finger of one hand close together to move to the next formation. A cooldown prevents rapid repeated changes.
6. Move both hands closer together or farther apart to adjust the camera zoom.
7. Remove your hands from view to return to automatic rotation.

The webcam video is hidden in the page UI; it is used as input for hand tracking.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates an optimized production build in `dist/`. |
| `npm run preview` | Serves the production build locally for preview. |
| `npm run lint` | Runs ESLint checks. |

## Project Structure

```text
handinterfacemaya-main/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   └── StarkLabGestureCommand.jsx
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
├── requirements.txt
├── README.md
└── ARCHITECTURE.md
```

## Troubleshooting

### Camera permission is blocked

- Allow camera access for the local site in your browser's site settings.
- Check that another application is not exclusively using the webcam.
- Reload the page after changing permissions.

### Hand tracking does not initialize

- Check your internet connection; the MediaPipe WASM files and model are fetched remotely.
- Check the browser developer console for MediaPipe or WebGL errors.
- Use a browser with WebGL support and update your graphics drivers if necessary.

### The page is blank or dependencies are missing

Run:

```bash
npm install
npm run dev
```

### Production build

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Author

**Prashant Kumar**

- GitHub: [Devprk](https://github.com/Devprk)
- LinkedIn: [Prashant Kumar](https://www.linkedin.com/in/prashant-kumar-97873624a/)
- Live Link : https://maya-hand-interface.onrender.com

## Notes

- The app requires camera permission for gesture interaction.
- The project does not include a backend server or database.
- The current implementation loads the MediaPipe model and WASM runtime from remote URLs.
- `requirements.txt` is not used by the Node.js/Vite application workflow.
