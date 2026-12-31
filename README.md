# Voxel Physics Sandbox v3.0.0 — "Living World" Edition (Native Android APK)

100% Native Android 3D Voxel Sandbox built with **Kotlin + OpenGL ES 3.0 (`GLSurfaceView`)** and a deterministic **4-layer real-time voxel physics engine** (`4 ms/frame` mobile budget). Zero web/WebView dependencies.

## Direct APK Download (v3.0.0 — 25.29 MB)
- **Direct Download (v3.0.0 — Latest):** https://raw.githubusercontent.com/ishanxczsx2023/voxel-physics-sandbox/main/releases/VoxelPhysics-v3.0.0.apk
- **Package:** `com.voxelphysics.sandbox` (`v3.0.0`, `versionCode 4`)
- **Size:** `25,290,410 bytes` (`24.12 MiB` / `25.29 MB`)
- **Codebase:** **55 Kotlin files · 12,440 lines · 45/45 JVM unit tests passing · 0 TODO/FIXME**
- **Compatibility:** Android 8.0 (`minSdk 26`) – Android 14+ (`targetSdk 34`), OpenGL ES 3.0, Landscape

## What's New in v3.0.0 ("Living World")
- **Atmospheric Graphics Upgrade:**
  - Full-sphere gradient **Sky Dome** (zenith → horizon → sunset scattering → nadir fog)
  - Camera-billboarded **Sun + corona halo**, **Moon + craters/crescent**, **twinkling multicolored stars**, and **extruded 3D volumetric voxel cloud slabs**
  - Real-time animated **Water wave vertex ripples + sun specular shimmer** and **Ice Fresnel sheen**
  - **Textured falling blocks & pulsing primed TNT** using the bundled `512×512` `atlas_hd.png`
  - Ambient glowing **night fireflies**
- **True 3D Held-Item View-Model (`HeldItemRenderer`):** Multi-face textured blocks, stepped 3D tools (`Pickaxe`/`Axe`/`Shovel`/`Sword` across `Wood`/`Stone`/`Iron`/`Diamond`), flickering **Torch**, 3D **Food**, and glowing **Physics Gadgets** with walk bob & swing arc.
- **6 Articulated AI Voxel Mobs & Loot (`EntitySystem` + `EntityRenderer`):**
  - `Sheep`, `Pig`, `Bird` (flapping flight), `Slime` (translucent gel shell + splits on death), `Zombie` (daylight burn), and `Fusebot` (swells & detonates into terrain!)
  - Raycast melee combat, floating world-space HP bars, hit flash, and spinning **magnetic loot drop orbs**
- **67 Items, 29 Recipes & 3-Tab Crafting Drawer (`ItemSystem`, `CraftingSystem`, `CraftingDialogView`, `ItemIconFactory`):**
  - 39 blocks + tools, ores/ingots/gems, foods, and special physics gadgets
  - `BACKPACK` (8-slot hotbar + 28-slot bag with swap), `CRAFT` (category-filtered live ingredient counts), and `BLOCKS` (Creative gear & block catalog)
- **Survival Mode, Vitals & Achievements (`SurvivalState`, `AchievementSystem`):**
  - Hearts, Hunger drumsticks, Underwater Oxygen bubbles, XP level bar, eating food, natural regen, and **13 unlockable milestones**
- **Advanced Physics Gadgets (`PhysicsToys`):**
  - **Cluster Bomb** (splits mid-air into 4 radial mini-charges)
  - **Vortex Orb** (gravity well pulling dynamic blocks & mobs inward before blasting them skyward)
  - **Mega TNT** (power `7.2f` crater)
- **Multi-Biome Landmarks (`StructureGenerator`):**
  - Watchtower, Medieval Cottage, Desert Pyramid (treasure + TNT trap), Ice Citadel, and Collapse Bridge (showcase arch bridge with center TNT!)
- **Pro Mobile HUD & Minimap:**
  - Live rounded **48×48 Minimap Radar** with mob dots & heading arrow, **N/E/S/W Compass**, **XYZ coords + 24h clock**, **Biome Discovery Banner**, **Loot Feed**, smart `MINE/HIT`, `PLACE/EAT`, `TNT/CLST/VRTX/MEGA` buttons, and Title Screen **Survival/Creative mode + Seed picker**.
- **ARM Mali Shader Safety:** All 18 GLSL ES 3.00 shaders declare explicit `precision highp float; precision highp int;`.
