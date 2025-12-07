Project Architecture Overview
This document explains the technical construction of the Grand Luxury Interactive Christmas Tree.

🛠️ Tech Stack
- **Framework**: React 19 + Vite
- **3D Engine**: Three.js + React Three Fiber (R3F)
- **Helpers**: `@react-three/drei` (OrbitControls, Environment, etc.)
- **Post-processing**: `@react-three/postprocessing` (Bloom, Vignette)
- **Computer Vision**: MediaPipe (Hand tracking)
- **Styling**: Tailwind CSS
🏗️ Core Architecture
The application is built around a Dual-State System driven by a single state variable `mode`.

### 1. State Machine (`App.tsx`)
- `mode`: Can be `FORMED` (Tree shape) or `CHAOS` (Exploded).
- `handPosition`: Tracks normalized (x, y) coordinates of the user's hand for camera control.
- `uploadedPhotos`: Manages the list of photo textures.
### 2. The Dual-Position System
All 3D elements (Needles, Ornaments, Photos) are initialized with two sets of coordinates:

- `targetPos`: The position in the formed cone (Spiral/Cone math).
- `chaosPos`: A random position in 3D space (Spherical/Random distribution).

In every frame (`useFrame`), the elements interpolate (Lerp) between these two positions based on the current `mode`.

🧩 Key Components

### `App.tsx` (The Brain)
- Sets up the R3F Canvas.
- Manages global state.
- Handles the `GestureController` and `UIOverlay`.
### `components/Experience.tsx` (The Scene)
- Contains the 3D world.
- Sets up Lighting (Spotlights, Ambient) and Environment (HDRI).
- Applies Post-processing (Bloom for the "Luxury" glow).
- Controls the Camera based on `handPosition`.
### `components/GestureController.tsx` (The Eyes)
Uses MediaPipe to analyze the webcam feed.

**Logic:**
- Open Hand (4+ fingers extended) → Triggers `CHAOS` mode.
- Closed Fist (0-1 fingers extended) → Triggers `FORMED` mode.
- Palm Position → Mapped to Camera Rotation (Azimuth/Polar angles).
### `components/Foliage.tsx` (The Tree)
- Renders thousands of pine needles using `THREE.Points`.
- Uses a custom `ShaderMaterial` for performant wind animation and color gradients.
### `components/Ornaments.tsx` (The Bling)
- Uses `InstancedMesh` for high performance (rendering 1000+ items with 1 draw call).
- Three types: Balls (Reflective), Gifts (Cubes), Lights (Emissive).
### `components/Polaroids.tsx` (The Memories)
Renders photos hanging on strings.

**Dynamic Physics:**
- **Formed**: They sway gently as if blown by wind.
- **Chaos**: They scatter widely and tumble randomly in space.
🔄 Data Flow
1. User moves hand → Webcam captures video.
2. MediaPipe detects landmarks → Updates `handPosition` & `mode` in `App.tsx`.
3. `App.tsx` passes state down to `Experience`.
4. `Experience` updates Camera.
5. `Foliage`/`Ornaments`/`Polaroids` read `mode` and interpolate positions in `useFrame`.
🎨 Aesthetics
- **Colors**: Deep Emerald Green (`#004422`), Gold (`#D4AF37`), Velvet Red (`#8B0000`).
- **Lighting**: Warm, dramatic spotlighting with a "Lobby" HDRI for reflections.
- **Post-processing**: Strong Bloom effect creates the "magical" glowing look.