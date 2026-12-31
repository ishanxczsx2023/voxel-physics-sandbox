# Voxel Physics Sandbox (Native Android) — Architecture Specification

> 100% Native Android 3D Voxel Sandbox built with **Kotlin (JVM 17)**, **OpenGL ES 3.0 (`GLSurfaceView`)**, procedural offline `Bitmap` textures, procedural PCM audio, multi-touch Bedrock-style landscape controls, and a deterministic **4-Layer Real-Time Voxel Physics Engine** capped at `4 ms/frame`.

---

## 1. Module & Package Structure (`com.voxelphysics.sandbox`)

```text
voxel-physics-android/
├── ARCHITECTURE.md                       # Single source of truth (this document)
├── build.gradle.kts                      # Root Gradle build (AGP 8.5.2, Kotlin 1.9.24)
├── settings.gradle.kts
├── gradle.properties
├── app/
│   ├── build.gradle.kts                  # minSdk 26, targetSdk 34, compileSdk 34, JVM 17
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml       # sensorLandscape lock, GLES 3.0 feature, cutout support
│       │   ├── res/
│       │   │   ├── values/styles.xml     # Immersive fullscreen no-action-bar theme
│       │   │   ├── values/strings.xml
│       │   │   └── mipmap-anydpi-v26/... # Vector adaptive launcher icon
│       │   └── java/com/voxelphysics/sandbox/
│       │       ├── MainActivity.kt       # Edge-to-edge immersive sticky lifecycle & cutout insets
│       │       ├── config/
│       │       │   └── EngineConfig.kt   # Chunk size, budgets, quality presets, tuning constants
│       │       ├── voxel/
│       │       │   ├── BlockRegistry.kt  # 18 blocks (Air..Torch+Fire) + flat primitive lookup arrays
│       │       │   ├── ChunkData.kt      # Flat ByteArray(16*96*16) + meta ByteArray(liquid/light)
│       │       │   ├── SimplexNoise.kt   # Deterministic seeded 2D/3D Simplex noise + fBM
│       │       │   └── TerrainGenerator.kt # Hills, beaches, water basins, 3D caves, lava, trees
│       │       ├── mesh/
│       │       │   ├── MeshData.kt       # Compact interleaved FloatArray + IntArray chunk geometry
│       │       │   └── GreedyMesher.kt   # Pure Kotlin face-culling, 4-level AO, diagonal flip, lighting
│       │       ├── physics/
│       │       │   ├── RaycastDDA.kt     # Amanatides & Woo 3D DDA raycast
│       │       │   ├── SweptAABB.kt      # Exact swept-AABB voxel sweep + fluid overlap queries
│       │       │   ├── PlayerController.kt # 60 Hz accumulator, interpolation, crouch/sprint/swim/step
│       │       │   ├── CellularPhysicsEngine.kt # Sand/Gravel slide, Water/Lava 1..8, reactions, Fire
│       │       │   ├── StructuralSolver.kt # Bounded BFS support solver (radius 10, time-sliced)
│       │       │   ├── DynamicBlockSystem.kt # Tumbling detached blocks (gravity, torque, settle/shatter)
│       │       │   └── ExplosionSystem.kt # 3D raycast TNT blast, chain reactions, knockback, collapse trigger
│       │       ├── world/
│       │       │   ├── WorldAccess.kt    # Pure JVM voxel/meta interface shared by physics & tests
│       │       │   ├── ChunkManager.kt   # Streaming pool (3..7 radius), priority remesh, dirty queues
│       │       │   └── WorldStorage.kt   # Binary chunk persistence in filesDir/worlds/
│       │       ├── audio/
│       │       │   └── SoundEngine.kt    # Procedural PCM SoundPool synthesizer (footstep/break/splash/boom)
│       │       ├── render/
│       │       │   ├── Math3D.kt         # Zero-GC Matrix4f helpers (perspective, lookAt, multiply)
│       │       │   ├── TextureAtlas.kt   # Offline 16x16 per-tile Bitmap atlas (8x8 = 128x128, GL_NEAREST)
│       │       │   ├── ShaderProgram.kt  # GLSL ES 3.00 compiler, linker & uniform cache
│       │       │   ├── ChunkGpuMesh.kt   # VBO/IBO upload & disposal for opaque/cutout/translucent layers
│       │       │   ├── DebrisPool.kt     # Instanced GLES30 glDrawElementsInstanced micro-voxel pool
│       │       │   └── VoxelRenderer.kt  # GLSurfaceView.Renderer orchestrating passes, sky, fog, debug
│       │       └── ui/
│       │           ├── ControlState.kt   # Lock-free multi-touch snapshot read by GL thread
│       │           ├── GameControlsOverlayView.kt # Bedrock ergonomics multi-touch Canvas overlay
│       │           └── SettingsDialogView.kt # Pause/settings drawer (sensitivity, range, quality, reset)
│       └── test/
│           └── java/com/voxelphysics/sandbox/
│               ├── ChunkMathTest.kt
│               ├── GreedyMesherTest.kt
│               ├── SweptAABBTest.kt
│               ├── CellularPhysicsTest.kt
│               ├── StructuralSolverTest.kt
│               └── ExplosionStressTest.kt
```

---

## 2. Chunk Memory Layout & Coordinate Math

- **Dimensions:** `CHUNK_X = 16`, `CHUNK_Y = 96`, `CHUNK_Z = 16` (`VOLUME = 24,576` voxels).
- **Voxel storage:** `voxels = ByteArray(24_576)` (unsigned block ID `0..255`).
- **Packed metadata:** `meta = ByteArray(24_576)`:
  - Low nibble (`meta & 0x0F`): liquid level `0..8` (`8` = source block, `1..7` = flowing decay), or fire age.
  - High nibble (`(meta ushr 4) & 0x0F`): block light `0..15` (torches = `14`, lava = `12`).
- **Indexing:** Horizontal XZ slices contiguous:
  ```kotlin
  localIndex(x, y, z) = x + (z shl 4) + (y shl 8)   // x,z in 0..15, y in 0..95
  paddedIndex(px, py, pz) = px + pz * 18 + py * 324 // px,pz in 0..17, py in 0..95
  ```
- **Negative-safe conversions:**
  ```kotlin
  chunkCoord(w) = Math.floorDiv(w, 16)
  localCoord(w) = Math.floorMod(w, 16)
  chunkKey(cx, cz) = (cx.toLong() shl 32) or (cz.toLong() and 0xFFFFFFFFL)
  ```
- **Zero-seam guarantee:** Initial generation produces a padded `18 × 96 × 18` buffer deterministically inside background workers; edits affecting `lx ∈ {0, 15}` or `lz ∈ {0, 15}` automatically dirty cardinal & diagonal neighbor chunks and rebuild exact `18 × 96 × 18` snapshots.

---

## 3. Block Registry (18 Registered Blocks)

| ID | Name | Solid | Transp | Liquid | Flamm | Hard(s) | Mass(kg) | Str | Frict | Rest | Emissive |
| -- | ---- | :---: | :----: | :----: | :---: | :-----: | :------: | :-: | :---: | :--: | :------: |
| 0 | Air | N | Y | N | N | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | Bedrock | Y | N | N | N | ∞ | 99999 | 255 | 0.90 | 0.05 | 0 |
| 2 | Stone | Y | N | N | N | 0.90 | 2600 | 8 | 0.85 | 0.10 | 0 |
| 3 | Cobblestone | Y | N | N | N | 0.75 | 2400 | 6 | 0.88 | 0.08 | 0 |
| 4 | Dirt | Y | N | N | N | 0.35 | 1400 | 3 | 0.92 | 0.05 | 0 |
| 5 | Grass | Y | N | N | N | 0.38 | 1420 | 3 | 0.88 | 0.05 | 0 |
| 6 | Sand | Y | N | N | N | 0.28 | 1600 | 1 | 0.95 | 0.02 | 0 |
| 7 | Gravel | Y | N | N | N | 0.34 | 1750 | 1 | 0.93 | 0.04 | 0 |
| 8 | Oak Log | Y | N | N | Y | 0.65 | 780 | 9 | 0.80 | 0.12 | 0 |
| 9 | Oak Planks | Y | N | N | Y | 0.50 | 620 | 10 | 0.78 | 0.14 | 0 |
| 10 | Leaves | Y | Y | N | Y | 0.15 | 120 | 4 | 0.70 | 0.10 | 0 |
| 11 | Glass | Y | Y | N | N | 0.22 | 2500 | 4 | 0.40 | 0.15 | 0 |
| 12 | Water | N | Y | Y | N | ∞ | 1000 | 0 | 0.15 | 0.00 | 0 |
| 13 | Lava | N | Y | Y | N | ∞ | 3100 | 0 | 0.25 | 0.00 | 12 |
| 14 | TNT | Y | N | N | Y | 0.25 | 1100 | 5 | 0.75 | 0.18 | 0 |
| 15 | Iron Block | Y | N | N | N | 1.50 | 7870 | 14 | 0.55 | 0.22 | 0 |
| 16 | Torch | N | Y | N | N | 0.08 | 12 | 0 | 0.50 | 0.05 | 14 |
| 17 | Fire | N | Y | N | N | 0.05 | 1 | 0 | 0.00 | 0.00 | 13 |

---

## 4. OpenGL ES 3.0 Vertex Layouts & Shaders

### 4.1 Static Chunk Mesh (Interleaved VBO + `GL_UNSIGNED_INT` / `GL_UNSIGNED_SHORT` IBO)
`STRIDE = 10 * 4 = 40 bytes` per vertex:
- `loc 0` `aPos` (`vec3`, offset `0`): chunk-local `(x, y, z)`
- `loc 1` `aNormal` (`vec3`, offset `12`): unit axis-aligned normal
- `loc 2` `aUv` (`vec2`, offset `24`): greedy-quad tiling UV `[0..w, 0..h]`
- `loc 3` `aTile` (`vec2`, offset `32`? Wait: packed `(tileCol, tileRow)` + `(ao, light)` → use `12` floats = `48` bytes for crystal-clear precision):
  - `loc 0` `aPos` (`vec3`, offset `0`)
  - `loc 1` `aNormal` (`vec3`, offset `12`)
  - `loc 2` `aUv` (`vec2`, offset `24`)
  - `loc 3` `aTile` (`vec2`, offset `32`): `(col, row)` in `8 × 8` atlas
  - `loc 4` `aAoLight` (`vec2`, offset `40`): `x = vertex AO * faceShade [0.26..1.0]`, `y = normalized blockLight [0..1]`

Fragment shader uses `fract(vUv)` clamped inside `[0.003, 0.997]` mapped into `(vTile + localUv) / 8.0` sampled with `GL_NEAREST` and zero mipmaps.

### 4.2 Instanced Debris Pool (`glDrawElementsInstanced`)
- Shared unit cube: `24` vertices, `36` indices (`GL_UNSIGNED_SHORT`).
- Pre-allocated `FloatBuffer` for `MAX_DEBRIS = 800` shards (`12` floats/instance = `48` bytes):
  - `loc 3` `iPosScale` (`vec4`): world `xyz`, uniform cube `scale`
  - `loc 4` `iRotQuat` (`vec4`): unit quaternion or axis-angle (`xyz` axis, `w` angle)
  - `loc 5` `iColorAlpha` (`vec4`): RGB swatch tint, alpha fade

---

## 5. Multi-Touch Pointer State Machine (`GameControlsOverlayView`)

Every touch action tracks its own `pointerId` (`-1` when released):
- `ACTION_DOWN` / `ACTION_POINTER_DOWN`: hit-tests buttons first (`Jump`, `Break`, `Place`, `TNT`, `Sneak`, `Hotbar`, `Pause`, `PHYS`), then left thumb zone (`x < 0.44 * w`), then right camera look zone (`x >= 0.44 * w`).
- `ACTION_MOVE`: iterates **all** active pointers in `event.pointerCount` so simultaneous stick + look drag updates smoothly at full display refresh rate.
- `ACTION_UP` / `ACTION_POINTER_UP` / `ACTION_CANCEL`: releases **only** the lifted `pointerId`; `ACTION_CANCEL` resets all pointers cleanly so sticky touches never occur.

Exact `dp` ergonomics (edge-to-edge landscape with cutout safe insets):
- Left Joystick: `132dp` outer ring, `54dp` knob, `24dp` margin, `12%` deadzone, `>90%` forward sprint, `35%` idle / `75%` active opacity.
- Right Cluster (`24dp` safe margin): Jump `64dp`, Break `62dp`, Place `56dp`, TNT `48dp`, Sneak `44dp` toggle.
- Bottom-Center Hotbar: `7` slots (`46dp × 46dp`, `4dp` gap).
- Top Bar: FPS/Bodies + Pause (`40dp`) left; `PHYS` (`40dp`) + Inspector label right.
- Center: `14dp` white inverted crosshair (`+`) with radial mining-progress arc.

---

## 6. Physics Budget & Binary Storage

- **Frame Budget:** `PHYSICS_BUDGET_NANOS = 4_000_000L` (`4.0 ms/frame`) enforced across Cellular Automata, Structural BFS, Dynamic Blocks, and Explosions.
- **Quality Presets:**
  - `LOW`: radius `3`, max debris `250`, max dynamic blocks `60`, budget `2.0 ms`
  - `MEDIUM` (default): radius `4` (or `5` on ≥6GB RAM), max debris `500`, max dynamic blocks `120`, budget `3.5 ms`
  - `HIGH`: radius `5`–`7`, max debris `800`, max dynamic blocks `180`, budget `4.0 ms`
- **Binary Chunk Save Format (`filesDir/worlds/default/c_<cx>_<cz>.vxc`):**
  - Header: `4-byte magic 'VXPC'`, `int32 version = 1`, `int32 cx`, `int32 cz`, `int32 seed`
  - Body: `24_576 bytes voxels` + `24_576 bytes meta` (49,172 bytes/chunk, only modified chunks saved for instant I/O and tiny footprint).
