# Voxel Physics Sandbox — Native Android APK Build & Verification Report

## 1. Deliverable APK Artifact

| Property | Value |
| :--- | :--- |
| **APK Path** | `/home/antigravity/voxel-physics-android/app/build/outputs/apk/debug/app-debug.apk` |
| **File Size** | `1,016,424 bytes` (`993 KB` / `0.97 MiB` / `1.02 MB`) |
| **Application ID** | `com.voxelphysics.sandbox` |
| **Version** | `1.0.0` (`versionCode = 1`) |
| **App Label** | `Voxel Physics` |
| **SDK Range** | `minSdk = 26` (Android 8.0) · `targetSdk = 34` (Android 14) · `compileSdk = 34` |
| **Graphics API** | Pure Native **OpenGL ES 3.0** (`0x30000`, `GLSurfaceView`, GLSL ES 3.00) |
| **Orientation** | Locked `sensorLandscape`, Edge-to-Edge Immersive Sticky, display cutout `shortEdges` |
| **APK Signature** | Verified (`APK Signature Scheme v2: true`, 1 debug signer via `apksigner`) |
| **Web / Browser Deps** | **None** — 100% pure Kotlin + Android SDK (`android.useAndroidX=false`) |

---

## 2. How to Install on an Android Device

1. Copy `/home/antigravity/voxel-physics-android/app/build/outputs/apk/debug/app-debug.apk` to your phone (or connect via USB debugging).
2. Install via ADB:
   ```bash
   adb install -r /home/antigravity/voxel-physics-android/app/build/outputs/apk/debug/app-debug.apk
   ```
   *Or tap the `.apk` file in your Android Files app and allow installing from that source.*
3. Launch **Voxel Physics** in landscape orientation (locks automatically).

---

## 3. Sequential Integrity Gate Summary

| Gate | Scope | Test Result | APK Size |
| :--- | :--- | :--- | :--- |
| **Task 0** | Toolchain verification (Java 21, Gradle 8.8, Android SDK 34), `ARCHITECTURE.md`, blank GLES 3.0 smoke build | `BUILD SUCCESSFUL` | `781 KB` |
| **Task 1** | `BlockRegistry` (18 blocks), 16×16 procedural `Bitmap` atlas, `TerrainGenerator`, `GreedyMesher` (4-level AO + diagonal flip), GLSL ES 3.00 renderer, `SweptAABB` player, Bedrock multi-touch overlay, `WorldStorage` | `ChunkMathTest`, `GreedyMesherTest`, `SweptAABBTest` **PASS** | `889 KB` |
| **Task 2** | `CellularPhysicsEngine` (sand/gravel avalanches, water/lava levels 1–8, stone reaction, fire spread), instanced `DebrisPool` (`glDrawElementsInstanced`), procedural PCM `SoundEngine` | `CellularPhysicsTest` **PASS** *(fixed `stepFire` downward fuel check caught by test)* | `916 KB` |
| **Task 3** | `StructuralSolver` (bounded BFS + cantilever limits + stress sampling), `DynamicBlockSystem` (tumbling rigid bodies, settle/shatter), `DynamicBlockRenderer` (`PHYS` stress cubes) | `StructuralSolverTest` **PASS** | `984 KB` |
| **Task 4** | `ExplosionSystem` (162-ray Fibonacci TNT blasts, chain fuses, thrown bombs, player knockback), Day/Night sky/sun cycle, torch BFS light propagation, `ExplosionStressTest`, binary save/load | **20 / 20 unit tests PASS** (`0` failures, `0` errors) | **`993 KB` (`1.02 MB`)** |

---

## 4. Full JUnit Test Report (`./gradlew testDebugUnitTest`)

- **`ChunkMathTest` (5/5 passed, 0.118s)**
  - `blockRegistryHasMinimum16Blocks`
  - `negativeWorldCoordinatesRoundTrip`
  - `chunkKeyRoundTripNegativeCoords`
  - `metaNibblesPackIndependently`
  - `terrainBordersMatchAcrossChunks`
- **`GreedyMesherTest` (2/2 passed, 0.321s)**
  - `flatLayerMergesIntoSingleTopQuad` *(16×16×1 slab merges to 12 triangles total)*
  - `generatedChunkHasValidCCWWindingAndFiniteAttrs`
- **`SweptAABBTest` (2/2 passed, 0.016s)**
  - `preventsFloorAndWallTunneling`
  - `ddaRaycastHitsWallWithExactNormal`
- **`CellularPhysicsTest` (4/4 passed, 0.120s)**
  - `sandFallsVerticallyAndSlidesDiagonally`
  - `waterFlowsDownhillAndSpreads`
  - `waterAndLavaFormStoneAndTriggerSteam`
  - `fireConsumesAdjacentFlammablePlanks`
- **`StructuralSolverTest` (4/4 passed, 0.016s)**
  - `choppingBaseOfTenBlockTowerDetachesAllFloatingBlocks`
  - `unsupportedDirtCantileverSnapsBeyondStrength`
  - `dynamicBlocksSettleSoftlyOrShatterOnHardImpact`
  - `bodyCapClampsGracefullyUnderMassiveCollapse`
- **`ExplosionStressTest` (3/3 passed, 0.061s)**
  - `chainTntCarvesCraterAndRespectsBedrock`
  - `hundredBlockCollapseAndChainExplosionStayBounded`
  - `binaryWorldStorageRoundTripsVoxelsAndMeta`

---

## 5. Mobile Controls Guide (Bedrock Landscape Ergonomics)

All controls use independent multi-touch `pointerId` tracking so movement, look rotation, jumping, and mining execute simultaneously without sticky pointers. Cutout/notch safe insets are applied via `WindowInsets.displayCutout`.

- **Left Virtual Joystick (`132dp` outer, `54dp` knob, `24dp` margin):** Walk (`12%` deadzone). Push past `90%` forward to **Sprint** (with subtle FOV boost). `35%` idle / `75%` active opacity.
- **Right Screen Half (excluding buttons):** Smooth touch-drag **Camera Look** (`-88°` to `+88°` pitch clamp).
- **Right Action Cluster (`24dp` safe margin):**
  - **JUMP (`64dp`):** Jump / hold to swim up in water.
  - **MINE (`62dp`):** Hold to mine aimed voxel with crack overlay, radial crosshair ring, micro-debris burst, mass-scaled SFX, and `CLOCK_TICK` haptic pulse on break.
  - **PLACE (`56dp`):** Tap to place the selected hotbar block (torches trigger BFS block-light propagation; liquids initialize at source level `8`).
  - **TNT (`48dp`):** Tap to throw a primed physics TNT bomb along the aim vector (ballistic arc, bounce, fuse hiss, flashing pulse, 162-ray shockwave, chain reactions, and secondary structural collapse).
  - **SNEAK (`44dp` toggle):** Toggle edge-safe crouching (prevents walking off ledges).
- **Bottom-Center Hotbar (`7` slots, `46dp×46dp`, `4dp` gap):** Crisp `GL_NEAREST` procedural `Bitmap` icons (`Stone`, `Oak Planks`, `Sand`, `Water`, `TNT`, `Torch`, `Iron`) with fading block-name toast.
- **Top Bar:**
  - **Top-Left:** Pause/Settings (`40dp`) + compact `FPS | BOD` pill (adds `physics ms` and loaded chunks when `PHYS` debug is enabled).
  - **Top-Right:** `PHYS` Debug toggle (`40dp`, renders green/yellow/red structural stress overlay) + Block Inspector (`Name | Mass kg | Support %`).
- **Pause / Settings Drawer:** Look Sensitivity slider, Render Distance (`5×5` to `15×15` chunks), Physics Quality (`Low` / `Medium` / `High`), Smooth 1-Block Auto-Step toggle, Respawn, and Reset World. Modified chunks auto-save to `filesDir/worlds/default/` on pause and exit.

---

## 6. Physics Quality Presets (`EngineConfig.kt`)

| Preset | Max Debris | Max Dynamic Bodies | Frame Budget | CA Cells/Tick |
| :--- | :---: | :---: | :---: | :---: |
| **Low** | `250` | `60` | `2.0 ms` | `96` |
| **Medium** *(Default)* | `500` | `120` | `3.5 ms` | `180` |
| **High** | `800` | `180` | `4.0 ms` | `280` |

## 7. Rebuild Command

```bash
cd /home/antigravity/voxel-physics-android
./gradlew testDebugUnitTest assembleDebug --no-daemon
```
