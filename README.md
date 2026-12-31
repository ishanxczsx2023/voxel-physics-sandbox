# Voxel Physics Sandbox v2.0.1 HD (Native Android APK)

100% Native Android 3D Voxel Sandbox built with **Kotlin + OpenGL ES 3.0 (`GLSurfaceView`)** and a deterministic **4-layer real-time voxel physics engine** (`4 ms/frame` mobile budget).

## Direct APK Download (v2.0.1 — 25.18 MB)
- **Direct Download (v2.0.1 — Latest Fixed):** https://raw.githubusercontent.com/ishanxczsx2023/voxel-physics-sandbox/main/releases/VoxelPhysics-v2.0.1.apk
- **Package:** `com.voxelphysics.sandbox` (`v2.0.1`, `versionCode 3`)
- **Size:** `25,184,248 bytes` (`24.02 MiB` / `25.18 MB`)
- **Compatibility:** Android 8.0 (`minSdk 26`) – Android 14+ (`targetSdk 34`), OpenGL ES 3.0, Landscape
- **Fix in v2.0.1:** Fixed ARM Mali GLSL ES 3.00 linker error `L0001` (`uPass` integer precision mismatch between vertex `highp int` and fragment `mediump int`) across **all 5 shader programs** (`VoxelRenderer`, `DebrisPool`, `DynamicBlockRenderer`, `SkyRenderer`, `WeatherSystem`).
