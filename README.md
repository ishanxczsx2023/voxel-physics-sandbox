# Voxel Physics Sandbox v2.0 HD (Native Android APK)

100% Native Android 3D Voxel Sandbox built with **Kotlin + OpenGL ES 3.0 (`GLSurfaceView`)** and a deterministic **4-layer real-time voxel physics engine** (`4 ms/frame` mobile budget).

## Direct APK Download (v2.0.0 — ~24.0 MiB / 25.18 MB)
- **Direct Download (v2.0.0):** https://raw.githubusercontent.com/ishanxczsx2023/voxel-physics-sandbox/main/releases/VoxelPhysics-v2.0.0.apk
- **Package:** `com.voxelphysics.sandbox` (`v2.0.0`, `versionCode 2`)
- **Size:** `25,184,272 bytes` (`24.02 MiB` / `25.18 MB` — real bundled HD textures + 44.1 kHz stereo ambient day/night/rain audio!)
- **Compatibility:** Android 8.0 (`minSdk 26`) – Android 14+ (`targetSdk 34`), OpenGL ES 3.0, Landscape
- **Signature:** Verified APK Signature Scheme v2
- **Tests:** 21/21 JVM unit tests passing

### What's New in v2.0.0
- **Startup Crash Fixes:** Moved edge-to-edge `insetsController` after `setContentView()`, added adaptive `SafeEglConfigChooser` fallback for Mali/PowerVR/Adreno GPUs, fixed `ScrollView` `LayoutParams`, moved `SoundEngine` init off UI thread, upgraded shaders to `precision highp float`, and added an on-screen Crash-Guard diagnostic fallback.
- **Huge Multi-Biome World:** 40 blocks (ores, snow, ice, obsidian, bricks, sandstone, cacti, birch, spruce, glowstone, bookshelf, workbench, poppies, dandelions, tall grass), 4 biomes (Plains, Forest, Desert, Snow Peaks), underground 3D caves + lava lakes, and generated Stone Watchtowers.
- **HD Visuals & Atmosphere:** `512×512` HD pixel-art atlas (`64×64`/tile), dynamic Skybox (Sun, Moon, Stars, drifting 3D Clouds), Rain/Snow weather particles, animated First-Person Held Block with walk bob & swing, and live 3D Title Screen.
- **Audio & Controls:** Real 44.1 kHz stereo ambient day/night soundtracks + rain loop streamed via `MediaPlayer`, Creative Flight (`FLY`), full 39-block scrollable Inventory drawer (`•••`), and Bedrock-ergonomics multi-touch controls.
