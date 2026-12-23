# Game Dev Glossary, 3D Shader Labs & Genre Guides Index

> A curated, link-by-link index of **[GameDevDex](https://gamedevdex.com)**, an interactive visual glossary of game-development terms.
> Every term has a live, tunable demo, so you can *see* what a mechanic or shader technique does before you build it.

**Website:** [https://gamedevdex.com](https://gamedevdex.com) · **3D Labs hub:** [https://gamedevdex.com/en/3d](https://gamedevdex.com/en/3d) · **Genre guides:** [https://gamedevdex.com/en/genres](https://gamedevdex.com/en/genres) · **中文:** [https://gamedevdex.com/zh](https://gamedevdex.com/zh)

---

## What is GameDevDex?

[GameDevDex](https://gamedevdex.com) is a visual, interactive game-dev glossary for indie developers and vibe coders. Instead of a wall of definitions, each entry pairs a plain-language explanation with a live sandbox: you drag the parameters (durations, strengths, thresholds, colors) and watch the effect change in real time. Each entry also ships a copyable, parameter-aware prompt you can paste into an AI coding assistant to implement the technique in your own project.

- **148 interactive terms**: 40 gameplay terms (Game Feel, Movement, Physics, Combat, Architecture) and 108 3D & shader terms.
- **15 progressive 3D shader labs** that start from a plain white mesh and add one rendering layer at a time.
- **28 game genre guides** that walk through the core loop, feel and shader stack, and architecture pitfalls of each genre.
- **8 languages:** English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch.

## Contents

- [Progressive 3D methodology](#progressive-3d-methodology-blender--threejs--godot-4)
- [15 progressive 3D shader labs](#15-progressive-3d-shader-labs)
- [28 game genre guides](#28-game-genre-guides)
- [3D & shader terms](#3d--shader-terms)
- [Gameplay terms](#gameplay-terms)
- [Other languages](#other-languages)
- [How to use this index](#how-to-use-this-index)
- [Suggested learning paths](#suggested-learning-paths)

## Progressive 3D methodology (Blender + Three.js + Godot 4)

Each 3D lab follows the same progressive approach:

1. **Start from a white mesh.** A raw, untextured base model (a tree, a water grid, a character bust, a terrain chunk, a shader orb…) with neutral lighting, so every later change is visible.
2. **Add one layer at a time.** Each step switches on exactly one technique (for example Gerstner waves, inverted-hull outlines, or triplanar projection), and you can toggle layers on and off to see what each one contributes to the final look.
3. **Tune it live.** Per-layer parameters are exposed as sliders, so you can push a technique too far and learn where it breaks.
4. **Implement it in your tool of choice.** Every layer comes with **Blender 4.x** setup steps (modeling, modifiers, baking, Geometry Nodes), a **Three.js (GLSL)** implementation, and a **Godot 4** `.gdshader` implementation, plus a vibe-coding prompt for AI assistants.

## 15 progressive 3D shader labs

| # | Lab | Layers | What you learn | Link |
| --- | --- | --- | --- | --- |
| 1 | Stylized Foliage Stack Lab | 8 | Start from a raw white-mesh tree and stack 8 real-time 3D techniques—alpha cutout, spherical normal transfer, vertex color AO, toon shading, subsurface scattering, GPU wind, and instancing. | [gamedevdex.com/en/foliage](https://gamedevdex.com/en/foliage) |
| 2 | Stylized Water Shader Lab | 8 | Turn a flat white grid into luminous Ghibli/Zelda shoreline water with Gerstner waves, Beer-Lambert depth absorption, Fresnel sky reflections, dual normal ripples, shoreline foam, Voronoi caustics, and refraction distortion. | [gamedevdex.com/en/3d/stylized-water](https://gamedevdex.com/en/3d/stylized-water) |
| 3 | Toon & NPR Character Shader Lab | 8 | Build an anime/Genshin-grade stylized character shader from raw white geometry: inverted-hull outlines, stepped cel ramps, angel-ring hair specular, MatCap armor, Fresnel rim light, halftone shadow hatching, and SDF face lighting. | [gamedevdex.com/en/3d/toon-character](https://gamedevdex.com/en/3d/toon-character) |
| 4 | Stylized Terrain & Triplanar Splatting Lab | 7 | Transform a raw heightmap chunk into an open-world biome diorama with splatmap layers, slope-driven rock cliffs, UV-free triplanar mapping, height-lerp seams, macro anti-tiling, and instanced wind grass. | [gamedevdex.com/en/3d/stylized-terrain](https://gamedevdex.com/en/3d/stylized-terrain) |
| 5 | PBR Material & Microsurface Pipeline Lab | 7 | Demystify Physically Based Rendering step by step on a sculpted shader orb & relic pedestal: Albedo, Tangent Normal Map, Metallic-Roughness Cook-Torrance BRDF, Baked AO, Procedural IBL, and Parallax Clearcoat. | [gamedevdex.com/en/3d/pbr-pipeline](https://gamedevdex.com/en/3d/pbr-pipeline) |
| 6 | Volumetric Sky, Clouds & Atmosphere Lab | 7 | Turn a blank sky dome into a living golden-hour world with Rayleigh/Mie atmospheric scattering, sun corona, billowing stylized clouds, silver-lining lighting, height fog, and god rays. | [gamedevdex.com/en/3d/volumetric-sky](https://gamedevdex.com/en/3d/volumetric-sky) |
| 7 | Stylized Fire, Smoke & VFX Shader Lab | 7 | Turn a plain white cone on a stone brazier into a roaring stylized campfire using UV scrolling, noise alpha erosion, blackbody color ramps, soft particle fades, cel smoke, and rising GPU embers. | [gamedevdex.com/en/3d/stylized-vfx](https://gamedevdex.com/en/3d/stylized-vfx) |
| 8 | Real-Time Lighting, Shadows & SSAO Lab | 7 | See why raw 3D scenes look flat vs cinematic: stack directional + hemisphere light, real-time shadow maps, PCF soft filtering, screen-space ambient occlusion, indirect bounce GI, and volumetric torch light cones. | [gamedevdex.com/en/3d/realtime-lighting](https://gamedevdex.com/en/3d/realtime-lighting) |
| 9 | Dissolve, Hologram & Forcefield Shader Lab | 7 | Master the essential sci-fi & action-RPG VFX shader toolkit on an orbiting relic drone: 3D noise dissolve, emissive burn edges, hologram scanlines, hex forcefield dome, impact ripples, and chromatic glitch. | [gamedevdex.com/en/3d/dissolve-hologram](https://gamedevdex.com/en/3d/dissolve-hologram) |
| 10 | Post-Processing: Outlines, Bloom & Grading Lab | 7 | See how full-screen post-processing unifies a 3D game's art direction: render a stylized mini-diorama to a framebuffer and stack Sobel outlines, selective HDR bloom, ACES tonemapping, color grading, lens vignette, and retro pixel dither. | [gamedevdex.com/en/3d/post-processing](https://gamedevdex.com/en/3d/post-processing) |
| 11 | Stylized Ice, Crystal & Gem Shader Lab | 7 | Turn faceted white prisms into radiant magical crystals with bevel edge highlights, parallax internal fractures, thin-film iridescence, core subsurface glow, top frost coating, and micro-facet sparkles. | [gamedevdex.com/en/3d/stylized-crystal](https://gamedevdex.com/en/3d/stylized-crystal) |
| 12 | Stylized Lava, Magma & Heat Distortion Lab | 7 | Turn a raw volcanic trench mesh into churning glowing magma with dual-phase flowmap advection, cooled basalt crust plates, incandescent cracks, bubbling heave, rising heat haze, and drifting volcanic cinders. | [gamedevdex.com/en/3d/stylized-lava](https://gamedevdex.com/en/3d/stylized-lava) |
| 13 | Stylized Snow, Trails & Sparkle Shader Lab | 7 | Transform a blank white snowfield into tactile winter powder with interactive trail indentation, displaced compression berms, cool-warm snow subsurface scattering, wind-carved sastrugi, micro-glitter, and drifting snowfall. | [gamedevdex.com/en/3d/stylized-snow](https://gamedevdex.com/en/3d/stylized-snow) |
| 14 | Shell-Textured Fur & Plush Shader Lab | 7 | Turn a bald smooth sphere-creature into soft tactile real-time fur using concentric extruded shells, tapered strand alpha masks, root ambient occlusion, combed groom flow, velvet fuzz rims, and silhouette fins. | [gamedevdex.com/en/3d/stylized-fur](https://gamedevdex.com/en/3d/stylized-fur) |
| 15 | Stylized Magic Portal, Vortex & Refraction Lab | 7 | Turn a plain stone archway into a swirling dimensional gateway using polar-coordinate vortex UVs, arcane energy tendrils, deep parallax starfields, edge space-warp refraction, orbiting rune rings, and inflow sparks. | [gamedevdex.com/en/3d/stylized-portal](https://gamedevdex.com/en/3d/stylized-portal) |

All labs are listed on the hub: [https://gamedevdex.com/en/3d](https://gamedevdex.com/en/3d)

## 28 game genre guides

Each guide describes the genre through one small playable moment: its core loop, the game-feel and shader stack that sells it, and common architecture pitfalls with fixes.

| # | Genre guide | Focus | Hook | Link |
| --- | --- | --- | --- | --- |
| 1 | Action RPG & Soulslike | Combat | Read the shoulder before the blade. | [gamedevdex.com/en/genres/action-rpg-soulslike](https://gamedevdex.com/en/genres/action-rpg-soulslike) |
| 2 | Atmospheric Horror | Horror | Was that door always there? | [gamedevdex.com/en/genres/atmospheric-horror](https://gamedevdex.com/en/genres/atmospheric-horror) |
| 3 | Bullet Hell & Shoot ’em Ups | Shooter | Can you see the gap before the ring opens? | [gamedevdex.com/en/genres/bullet-hell-shmup](https://gamedevdex.com/en/genres/bullet-hell-shmup) |
| 4 | City Builders & Tycoon Games | Strategy | Why is the bakery out of bread? | [gamedevdex.com/en/genres/city-builder-tycoon](https://gamedevdex.com/en/genres/city-builder-tycoon) |
| 5 | Cozy Life Sim | Simulation | What changed while you slept? | [gamedevdex.com/en/genres/cozy-life-sim](https://gamedevdex.com/en/genres/cozy-life-sim) |
| 6 | Deckbuilder Tactics | Strategy | Can one shove replace two blocks? | [gamedevdex.com/en/genres/deckbuilder-tactics](https://gamedevdex.com/en/genres/deckbuilder-tactics) |
| 7 | Dungeon Crawler ARPG | Action RPG | Take the stairs or risk the sealed crypt? | [gamedevdex.com/en/genres/dungeon-crawler-arpg](https://gamedevdex.com/en/genres/dungeon-crawler-arpg) |
| 8 | Extraction Looter Shooter | Shooter | One more crate before the ferry leaves? | [gamedevdex.com/en/genres/extraction-looter-shooter](https://gamedevdex.com/en/genres/extraction-looter-shooter) |
| 9 | Farming & Crafting RPG | Role-playing | Sell the best pears or press them? | [gamedevdex.com/en/genres/farming-crafting-rpg](https://gamedevdex.com/en/genres/farming-crafting-rpg) |
| 10 | Fighting & Combat Action | Action | Did the jab land or meet a guard? | [gamedevdex.com/en/genres/fighting-combat-action](https://gamedevdex.com/en/genres/fighting-combat-action) |
| 11 | Flight & Space Sim | Simulation | Can you dock with the engines off? | [gamedevdex.com/en/genres/flight-space-sim](https://gamedevdex.com/en/genres/flight-space-sim) |
| 12 | Tactical FPS | Shooter | Can the muzzle clear the sill? | [gamedevdex.com/en/genres/fps-tactical-shooter](https://gamedevdex.com/en/genres/fps-tactical-shooter) |
| 13 | Idle Incremental Clicker | Simulation | How much did the mine earn overnight? | [gamedevdex.com/en/genres/idle-incremental-clicker](https://gamedevdex.com/en/genres/idle-incremental-clicker) |
| 14 | MOBA & Arena Brawlers | Team action | Who can hold the beacon for three seconds? | [gamedevdex.com/en/genres/moba-arena-brawler](https://gamedevdex.com/en/genres/moba-arena-brawler) |
| 15 | Open-world Survival | Survival | One more log before the tide turns? | [gamedevdex.com/en/genres/open-world-survival](https://gamedevdex.com/en/genres/open-world-survival) |
| 16 | Physics Party Game | Multiplayer | Who tipped the raft? | [gamedevdex.com/en/genres/party-physics-multiplayer](https://gamedevdex.com/en/genres/party-physics-multiplayer) |
| 17 | Platformer & Metroidvania | Exploration | The same ledge, one new move. | [gamedevdex.com/en/genres/platformer-metroidvania](https://gamedevdex.com/en/genres/platformer-metroidvania) |
| 18 | Physics Contraptions | Puzzle | Can one marble ring the bell? | [gamedevdex.com/en/genres/puzzle-physics-contraption](https://gamedevdex.com/en/genres/puzzle-physics-contraption) |
| 19 | Arcade Drift Racing | Racing | Can you link both bends? | [gamedevdex.com/en/genres/racing-arcade-drift](https://gamedevdex.com/en/genres/racing-arcade-drift) |
| 20 | Rhythm Action | Music | Keep the beat through a dropped frame. | [gamedevdex.com/en/genres/rhythm-music-action](https://gamedevdex.com/en/genres/rhythm-music-action) |
| 21 | Roguelike & Roguelite | Run design | Can you replay a lucky run? | [gamedevdex.com/en/genres/roguelike-roguelite](https://gamedevdex.com/en/genres/roguelike-roguelite) |
| 22 | Voxel Sandbox | Building | Dig through the seam between chunks. | [gamedevdex.com/en/genres/sandbox-voxel-builder](https://gamedevdex.com/en/genres/sandbox-voxel-builder) |
| 23 | Arcade Sports Physics | Sports | Can you score off the side wall? | [gamedevdex.com/en/genres/sports-arcade-physics](https://gamedevdex.com/en/genres/sports-arcade-physics) |
| 24 | Stealth & Immersive Sims | Stealth | Who heard the bottle break? | [gamedevdex.com/en/genres/stealth-immersive-sim](https://gamedevdex.com/en/genres/stealth-immersive-sim) |
| 25 | Auto Battler | Strategy | Who reaches the crystal first? | [gamedevdex.com/en/genres/strategy-autobattler](https://gamedevdex.com/en/genres/strategy-autobattler) |
| 26 | Tower Defense and Base Building | Strategy | Leave one road to the core. | [gamedevdex.com/en/genres/tower-defense-base-builder](https://gamedevdex.com/en/genres/tower-defense-base-builder) |
| 27 | Turn-Based JRPG | Role-playing | Can the mage act before the bell tolls? | [gamedevdex.com/en/genres/turn-based-jrpg](https://gamedevdex.com/en/genres/turn-based-jrpg) |
| 28 | Visual Novels & Branching Stories | Narrative | Did you keep the letter sealed? | [gamedevdex.com/en/genres/visual-novel-narrative](https://gamedevdex.com/en/genres/visual-novel-narrative) |

Overview of all genres: [https://gamedevdex.com/en/genres](https://gamedevdex.com/en/genres)

## 3D & shader terms

Grouped by the 3D lab whose layers they belong to.

### Stylized Foliage Stack ([lab](https://gamedevdex.com/en/foliage))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Foliage Cards](https://gamedevdex.com/en/terms/foliage-cards) | Clustered low-poly quad planes that form a stylized canopy volume. | [Open demo](https://gamedevdex.com/en/terms/foliage-cards) |
| [Alpha Cutout](https://gamedevdex.com/en/terms/alpha-cutout) | Discard transparent pixels below a threshold for crisp leaf silhouettes. | [Open demo](https://gamedevdex.com/en/terms/alpha-cutout) |
| [Spherical Normal Transfer](https://gamedevdex.com/en/terms/normal-transfer) | Replace flat card normals with smooth outward spherical normals. | [Open demo](https://gamedevdex.com/en/terms/normal-transfer) |
| [Vertex Color Gradient](https://gamedevdex.com/en/terms/vertex-color-gradient) | Bake radial fake AO and canopy height directly into vertex colors. | [Open demo](https://gamedevdex.com/en/terms/vertex-color-gradient) |
| [Toon / Cel Shading](https://gamedevdex.com/en/terms/toon-shading) | Quantize smooth lighting into crisp painterly color bands. | [Open demo](https://gamedevdex.com/en/terms/toon-shading) |
| [Subsurface Scattering](https://gamedevdex.com/en/terms/subsurface-scattering) | Simulate warm sunlight glowing through backlit leaves. | [Open demo](https://gamedevdex.com/en/terms/subsurface-scattering) |
| [Vertex Wind Shader](https://gamedevdex.com/en/terms/vertex-wind-shader) | Animate canopy sway and leaf flutter directly on the GPU. | [Open demo](https://gamedevdex.com/en/terms/vertex-wind-shader) |
| [GPU Instancing & Dithered LOD](https://gamedevdex.com/en/terms/gpu-instancing) | Draw entire forests in minimal draw calls with smooth dithered fade. | [Open demo](https://gamedevdex.com/en/terms/gpu-instancing) |

### Stylized Water Shader ([lab](https://gamedevdex.com/en/3d/stylized-water))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Water Plane Mesh](https://gamedevdex.com/en/terms/water-plane-mesh) | Subdivide a horizontal water grid dense enough for smooth GPU waves. | [Open demo](https://gamedevdex.com/en/terms/water-plane-mesh) |
| [Gerstner Waves](https://gamedevdex.com/en/terms/gerstner-waves) | Displace water vertices horizontally and vertically for sharp stylized crests. | [Open demo](https://gamedevdex.com/en/terms/gerstner-waves) |
| [Depth Color Absorption](https://gamedevdex.com/en/terms/depth-color-absorption) | Shift shallow turquoise into deep cobalt via Beer-Lambert light absorption. | [Open demo](https://gamedevdex.com/en/terms/depth-color-absorption) |
| [Fresnel Sky Reflection](https://gamedevdex.com/en/terms/fresnel-reflection) | Reflect bright sky gradients at grazing angles while keeping top-down views clear. | [Open demo](https://gamedevdex.com/en/terms/fresnel-reflection) |
| [Dual Normal Ripples](https://gamedevdex.com/en/terms/dual-normal-ripples) | Counter-scroll two ripple normal maps for organic micro-waves and sun glints. | [Open demo](https://gamedevdex.com/en/terms/dual-normal-ripples) |
| [Shoreline Contact Foam](https://gamedevdex.com/en/terms/shoreline-foam) | Draw animated white foam bands wherever water meets coasts, rocks, or piers. | [Open demo](https://gamedevdex.com/en/terms/shoreline-foam) |
| [Voronoi Caustics](https://gamedevdex.com/en/terms/voronoi-caustics) | Project dancing turquoise cellular light webs onto shallow underwater floors. | [Open demo](https://gamedevdex.com/en/terms/voronoi-caustics) |
| [Refraction Distortion](https://gamedevdex.com/en/terms/refraction-distortion) | Bend and shimmer submerged terrain beneath animated surface ripple normals. | [Open demo](https://gamedevdex.com/en/terms/refraction-distortion) |

### Toon & NPR Character Shader ([lab](https://gamedevdex.com/en/3d/toon-character))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Character Base Mesh & Smooth Normals](https://gamedevdex.com/en/terms/character-base-mesh) | Sculpt clean anime bust topology with baked averaged normals for NPR shading. | [Open demo](https://gamedevdex.com/en/terms/character-base-mesh) |
| [Inverted-Hull Backface Outline](https://gamedevdex.com/en/terms/inverted-hull-outline) | Extrude backfaces along smoothed normals for crisp variable-width anime ink contours. | [Open demo](https://gamedevdex.com/en/terms/inverted-hull-outline) |
| [Stepped Cel Ramp](https://gamedevdex.com/en/terms/stepped-cel-ramp) | Quantize diffuse light into crisp anime color blocks with hue-shifted colored shadows. | [Open demo](https://gamedevdex.com/en/terms/stepped-cel-ramp) |
| [Anisotropic Hair Angel-Ring](https://gamedevdex.com/en/terms/specular-hair-band) | Paint a curved Kajiya-Kay specular halo ribbon across stylized anime hair locks. | [Open demo](https://gamedevdex.com/en/terms/specular-hair-band) |
| [MatCap Shading](https://gamedevdex.com/en/terms/matcap-shading) | Map view-space normals to a 2D material sphere for cheap painted-metal reflections. | [Open demo](https://gamedevdex.com/en/terms/matcap-shading) |
| [Directional Fresnel Rim Light](https://gamedevdex.com/en/terms/rim-light-fresnel) | Carve character silhouettes off the background with a crisp light-masked rim edge. | [Open demo](https://gamedevdex.com/en/terms/rim-light-fresnel) |
| [Screen-Space Halftone & Hatching](https://gamedevdex.com/en/terms/halftone-shadow-hatching) | Print Spider-Verse halftone dots and angled ink hatching strictly inside shadows. | [Open demo](https://gamedevdex.com/en/terms/halftone-shadow-hatching) |
| [SDF Face Shadow Map](https://gamedevdex.com/en/terms/sdf-face-shadow) | Replace noisy 3D nose/cheek shadows with a sweeping Genshin-style 2D face SDF. | [Open demo](https://gamedevdex.com/en/terms/sdf-face-shadow) |

### Stylized Terrain & Triplanar Splatting ([lab](https://gamedevdex.com/en/3d/stylized-terrain))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Heightmap Terrain Mesh](https://gamedevdex.com/en/terms/heightmap-terrain-mesh) | Displace a subdivided grid with a 2D elevation field and finite-difference normals. | [Open demo](https://gamedevdex.com/en/terms/heightmap-terrain-mesh) |
| [Multi-Layer Splatmap Blending](https://gamedevdex.com/en/terms/splatmap-blending) | Pack 4 biome weights into RGBA channels to paint grass, dirt trails, and snow. | [Open demo](https://gamedevdex.com/en/terms/splatmap-blending) |
| [World-Normal Slope Cliff Masking](https://gamedevdex.com/en/terms/slope-cliff-masking) | Automatically paint rock onto steep cliffs using dot(worldNormal, up). | [Open demo](https://gamedevdex.com/en/terms/slope-cliff-masking) |
| [Triplanar World-Space Projection](https://gamedevdex.com/en/terms/triplanar-mapping) | Eliminate vertical cliff UV stretching by projecting textures along X, Y, and Z. | [Open demo](https://gamedevdex.com/en/terms/triplanar-mapping) |
| [Height-Lerp Surface Transitions](https://gamedevdex.com/en/terms/height-blend-transition) | Replace muddy linear splat borders with crisp pebble, grass, and crevice seams. | [Open demo](https://gamedevdex.com/en/terms/height-blend-transition) |
| [Macro Anti-Tiling Variation](https://gamedevdex.com/en/terms/macro-color-variation) | Break up repeating ground tiles with low-frequency world-space FBM color sweeps. | [Open demo](https://gamedevdex.com/en/terms/macro-color-variation) |
| [GPU-Instanced Stylized Grass](https://gamedevdex.com/en/terms/procedural-grass-tufts) | Scatter hundreds of wind-swaying grass tufts on flat meadows in one draw call. | [Open demo](https://gamedevdex.com/en/terms/procedural-grass-tufts) |

### PBR Material & Microsurface Pipeline ([lab](https://gamedevdex.com/en/3d/pbr-pipeline))

| Term | What it does | Live demo |
| --- | --- | --- |
| [PBR Shader Orb Base Mesh](https://gamedevdex.com/en/terms/pbr-base-mesh) | Calibrate PBR shaders on a multi-zone hero orb with clean bevels and tangents. | [Open demo](https://gamedevdex.com/en/terms/pbr-base-mesh) |
| [Calibrated Albedo / Base Color](https://gamedevdex.com/en/terms/albedo-base-color) | Author linear surface pigments free of baked shadows inside real reflectance bounds. | [Open demo](https://gamedevdex.com/en/terms/albedo-base-color) |
| [Tangent-Space Normal Mapping](https://gamedevdex.com/en/terms/tangent-normal-map) | Carve fine engravings, hammered dimples, and grain per pixel with zero extra tris. | [Open demo](https://gamedevdex.com/en/terms/tangent-normal-map) |
| [Metallic-Roughness Cook-Torrance BRDF](https://gamedevdex.com/en/terms/roughness-metallic-workflow) | Separate tinted metal reflections from dielectric highlights using GGX microfacets. | [Open demo](https://gamedevdex.com/en/terms/roughness-metallic-workflow) |
| [Baked Ambient Occlusion](https://gamedevdex.com/en/terms/ambient-occlusion-map) | Darken recessed grooves and contact crevices selectively in indirect lighting. | [Open demo](https://gamedevdex.com/en/terms/ambient-occlusion-map) |
| [Image-Based Lighting (IBL)](https://gamedevdex.com/en/terms/environment-ibl) | Reflect a roughness-filtered HDR sky dome so metals come alive even in shadow. | [Open demo](https://gamedevdex.com/en/terms/environment-ibl) |
| [Parallax Occlusion & Clearcoat](https://gamedevdex.com/en/terms/parallax-occlusion-mapping) | Raymarch true 3D carved relief depth and layer a glossy lacquer clearcoat sheen. | [Open demo](https://gamedevdex.com/en/terms/parallax-occlusion-mapping) |

### Volumetric Sky, Clouds & Atmosphere ([lab](https://gamedevdex.com/en/3d/volumetric-sky))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Sky Dome & Floating Archipelago](https://gamedevdex.com/en/terms/sky-dome-mesh) | Wrap a 3D world inside an inverted-normal sky sphere with multi-depth silhouettes. | [Open demo](https://gamedevdex.com/en/terms/sky-dome-mesh) |
| [Rayleigh & Mie Atmospheric Scattering](https://gamedevdex.com/en/terms/rayleigh-mie-scattering) | Shift skies smoothly from midday cobalt to golden-hour amber using airmass scattering. | [Open demo](https://gamedevdex.com/en/terms/rayleigh-mie-scattering) |
| [Sun Disc & Forward-Scatter Corona](https://gamedevdex.com/en/terms/sun-disc-corona) | Anchor directional lighting with an incandescent solar disc and Mie aerosol halo. | [Open demo](https://gamedevdex.com/en/terms/sun-disc-corona) |
| [Layered FBM Stylized Clouds](https://gamedevdex.com/en/terms/stylized-cloud-layer) | Project drifting Ghibli-style cumulus cloud banks with directional top-to-bottom shading. | [Open demo](https://gamedevdex.com/en/terms/stylized-cloud-layer) |
| [Beer-Powder Cloud Silver Lining](https://gamedevdex.com/en/terms/cloud-silver-lining) | Ignite backlit wispy cloud rims with Beer-Lambert transmittance and forward scattering. | [Open demo](https://gamedevdex.com/en/terms/cloud-silver-lining) |
| [Exponential Height & Aerial Fog](https://gamedevdex.com/en/terms/height-distance-fog) | Fade distant islands into sky-tinted aerial perspective and pool glowing mist in valleys. | [Open demo](https://gamedevdex.com/en/terms/height-distance-fog) |
| [Volumetric Crepuscular God Rays](https://gamedevdex.com/en/terms/crepuscular-god-rays) | Stream additive golden light shafts through arches and cloud breaks aligned to the sun. | [Open demo](https://gamedevdex.com/en/terms/crepuscular-god-rays) |

### Stylized Fire, Smoke & VFX Shader ([lab](https://gamedevdex.com/en/3d/stylized-vfx))

| Term | What it does | Live demo |
| --- | --- | --- |
| [VFX Flame Cone Mesh](https://gamedevdex.com/en/terms/vfx-flame-mesh) | Nested open-ended teardrop shells with seamless cylindrical UVs forming the base of stylized 3D fire. | [Open demo](https://gamedevdex.com/en/terms/vfx-flame-mesh) |
| [Scrolling UV Flow & Flame Sway](https://gamedevdex.com/en/terms/uv-scroll-distortion) | Scroll domain-warped UVs vertically while swaying upper vertices with traveling sine waves. | [Open demo](https://gamedevdex.com/en/terms/uv-scroll-distortion) |
| [Procedural Noise Alpha Erosion](https://gamedevdex.com/en/terms/gradient-noise-erosion) | Subtract a vertical height gradient from scrolling FBM/Worley noise to carve flickering fire tongues. | [Open demo](https://gamedevdex.com/en/terms/gradient-noise-erosion) |
| [Stylized Thermal Color Ramp](https://gamedevdex.com/en/terms/blackbody-color-ramp) | Map scalar fire heat through stepped blackbody bands from white-yellow core to crimson rim. | [Open demo](https://gamedevdex.com/en/terms/blackbody-color-ramp) |
| [Depth-Aware Soft Intersection Fade](https://gamedevdex.com/en/terms/soft-particle-fade) | Feather alpha where flame geometry intersects logs and stone to eliminate harsh clipping seams. | [Open demo](https://gamedevdex.com/en/terms/soft-particle-fade) |
| [Billowing Cel-Shaded Smoke Puffs](https://gamedevdex.com/en/terms/stylized-smoke-plume) | Instance wobbling stylized smoke spheres that rise, expand, catch warm under-light, and shrink away. | [Open demo](https://gamedevdex.com/en/terms/stylized-smoke-plume) |
| [GPU-Instanced Embers & Flicker Light](https://gamedevdex.com/en/terms/rising-ember-sparks) | Launch spiraling GPU ember sparks while warm flickering firelight dances across surrounding stones. | [Open demo](https://gamedevdex.com/en/terms/rising-ember-sparks) |

### Real-Time Lighting, Shadows & SSAO ([lab](https://gamedevdex.com/en/3d/realtime-lighting))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Unlit Courtyard Clay Baseline](https://gamedevdex.com/en/terms/lighting-diorama-mesh) | Flat ambient-only 3D geometry showing why meshes look weightless without light and shadows. | [Open demo](https://gamedevdex.com/en/terms/lighting-diorama-mesh) |
| [Directional Key & Hemisphere Fill](https://gamedevdex.com/en/terms/lambert-hemisphere-fill) | Pair warm Lambert directional sunlight with a cool-sky/warm-ground hemisphere fill. | [Open demo](https://gamedevdex.com/en/terms/lambert-hemisphere-fill) |
| [Real-Time Shadow Map Projection](https://gamedevdex.com/en/terms/shadow-mapping) | Render light-space depth into an offscreen buffer and depth-test fragments for live shadows. | [Open demo](https://gamedevdex.com/en/terms/shadow-mapping) |
| [PCF Soft Shadow Filtering](https://gamedevdex.com/en/terms/pcf-soft-shadows) | Average multi-tap depth comparisons across a rotated Poisson disk for smooth penumbras. | [Open demo](https://gamedevdex.com/en/terms/pcf-soft-shadows) |
| [Screen-Space Ambient Occlusion (SSAO)](https://gamedevdex.com/en/terms/screen-space-ao) | Darken tight corners and contact crevices where nearby geometry blocks ambient sky light. | [Open demo](https://gamedevdex.com/en/terms/screen-space-ao) |
| [Stylized Indirect Bounce GI](https://gamedevdex.com/en/terms/fake-bounce-gi) | Reflect sunlit floor color upward into overhangs and shadow faces for rich cinematic GI. | [Open demo](https://gamedevdex.com/en/terms/fake-bounce-gi) |
| [Point Lights & Volumetric Light Cones](https://gamedevdex.com/en/terms/volumetric-fog-cones) | Combine local flickering point lights with Fresnel-faded additive dust light cones. | [Open demo](https://gamedevdex.com/en/terms/volumetric-fog-cones) |

### Dissolve, Hologram & Forcefield Shader ([lab](https://gamedevdex.com/en/3d/dissolve-hologram))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Sci-Fi Relic & Shield Dome Mesh](https://gamedevdex.com/en/terms/relic-shield-mesh) | Rig a hovering faceted core, counter-rotating gyro rings, and enclosing shield dome. | [Open demo](https://gamedevdex.com/en/terms/relic-shield-mesh) |
| [3D Procedural Noise Dissolve](https://gamedevdex.com/en/terms/noise-dissolve-clip) | Erode and materialize 3D meshes seamlessly using object-space noise alpha clipping. | [Open demo](https://gamedevdex.com/en/terms/noise-dissolve-clip) |
| [Emissive Burn-Edge Dissolve Front](https://gamedevdex.com/en/terms/emissive-burn-edge) | Ignite a blazing HDR plasma contour right along the moving dissolve threshold. | [Open demo](https://gamedevdex.com/en/terms/emissive-burn-edge) |
| [Hologram Scanlines & Fresnel](https://gamedevdex.com/en/terms/hologram-scanlines) | Project translucent sci-fi holograms with world-Y scanlines and glowing Fresnel rims. | [Open demo](https://gamedevdex.com/en/terms/hologram-scanlines) |
| [Procedural Hexagonal Forcefield](https://gamedevdex.com/en/terms/hex-grid-forcefield) | Wrap spheres in an analytic honeycomb hex-grid energy shield driven by Fresnel. | [Open demo](https://gamedevdex.com/en/terms/hex-grid-forcefield) |
| [Shield Intersection & Impact Ripples](https://gamedevdex.com/en/terms/shield-intersection-glow) | Highlight ground-contact seams and blast expanding shockwave ripples on shield hits. | [Open demo](https://gamedevdex.com/en/terms/shield-intersection-glow) |
| [Chromatic RGB Split & Vertex Glitch](https://gamedevdex.com/en/terms/chromatic-glitch-pulse) | Inject intermittent horizontal vertex slices and RGB channel offsets for unstable VFX. | [Open demo](https://gamedevdex.com/en/terms/chromatic-glitch-pulse) |

### Post-Processing: Outlines, Bloom & Grading ([lab](https://gamedevdex.com/en/3d/post-processing))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Raw Linear Offscreen Render Pass](https://gamedevdex.com/en/terms/raw-linear-render) | Render 3D geometry into a floating-point framebuffer before full-screen post-processing. | [Open demo](https://gamedevdex.com/en/terms/raw-linear-render) |
| [Depth & Normal Sobel Edge Outlines](https://gamedevdex.com/en/terms/sobel-edge-outline) | Convolve screen-space depth and normal buffers to ink silhouettes and interior creases. | [Open demo](https://gamedevdex.com/en/terms/sobel-edge-outline) |
| [HDR Threshold & Selective Bloom](https://gamedevdex.com/en/terms/selective-bloom) | Extract bright HDR emissive pixels above threshold and blur them into soft glowing halos. | [Open demo](https://gamedevdex.com/en/terms/selective-bloom) |
| [ACES Filmic Tone Mapping](https://gamedevdex.com/en/terms/aces-tonemapping) | Compress linear HDR radiance smoothly into sRGB display range with filmic highlight rolloff. | [Open demo](https://gamedevdex.com/en/terms/aces-tonemapping) |
| [Stylized 3-Way Color Grading & LUT](https://gamedevdex.com/en/terms/color-grading-lut) | Split-tone shadows, midtones, and highlights with lift/gamma/gain curves or 3D LUTs. | [Open demo](https://gamedevdex.com/en/terms/color-grading-lut) |
| [Lens Vignette & Edge Chromatic Aberration](https://gamedevdex.com/en/terms/vignette-chromatic-aberration) | Frame focal subjects with soft peripheral darkening and radial RGB edge dispersion. | [Open demo](https://gamedevdex.com/en/terms/vignette-chromatic-aberration) |
| [Retro Pixelation & Ordered Bayer Dither](https://gamedevdex.com/en/terms/pixelation-dither-pass) | Quantize full-screen UVs and color bands with a 4×4 Bayer matrix for retro indie style. | [Open demo](https://gamedevdex.com/en/terms/pixelation-dither-pass) |

### Stylized Ice, Crystal & Gem Shader ([lab](https://gamedevdex.com/en/3d/stylized-crystal))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Faceted Crystal Cluster Base Mesh](https://gamedevdex.com/en/terms/crystal-cluster-mesh) | Build crisp flat-shaded hexagonal quartz spires sprouting from a low-poly stone base. | [Open demo](https://gamedevdex.com/en/terms/crystal-cluster-mesh) |
| [Facet Normals & Ridge Edge Highlight](https://gamedevdex.com/en/terms/facet-edge-bevel) | Trace every sharp crystal ridge with anti-aliased bevel highlights and glassy specular. | [Open demo](https://gamedevdex.com/en/terms/facet-edge-bevel) |
| [Parallax Internal Crystal Fractures](https://gamedevdex.com/en/terms/parallax-internal-depth) | Fake deep volumetric ice cracks inside solid crystals by marching a refracted view ray. | [Open demo](https://gamedevdex.com/en/terms/parallax-internal-depth) |
| [Thin-Film Interference Iridescence](https://gamedevdex.com/en/terms/iridescent-thin-film) | Shimmer grazing crystal facets across cyan, violet, and rose-gold via wave interference. | [Open demo](https://gamedevdex.com/en/terms/iridescent-thin-film) |
| [Core Absorption & Backlit Crystal Glow](https://gamedevdex.com/en/terms/internal-subsurface-glow) | Darken thick crystal roots to royal sapphire while thin tips blaze with backlit glow. | [Open demo](https://gamedevdex.com/en/terms/internal-subsurface-glow) |
| [Top-Facing Procedural Frost Coating](https://gamedevdex.com/en/terms/frost-triplanar-coating) | Dust upward crystal shoulders and rock ledges with powdery matte white frost. | [Open demo](https://gamedevdex.com/en/terms/frost-triplanar-coating) |
| [Micro-Facet Sparkle Glints](https://gamedevdex.com/en/terms/sparkle-glint-microflakes) | Twinkle thousands of view-dependent snow and gemstone micro-facets as the camera orbits. | [Open demo](https://gamedevdex.com/en/terms/sparkle-glint-microflakes) |

### Stylized Lava, Magma & Heat Distortion ([lab](https://gamedevdex.com/en/3d/stylized-lava))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Volcanic Caldera & Magma Bed Mesh](https://gamedevdex.com/en/terms/lava-caldera-mesh) | Frame a lava shader with terraced basalt cliffs, rock outcrops, and a subdivided magma river mesh. | [Open demo](https://gamedevdex.com/en/terms/lava-caldera-mesh) |
| [Flowmap UV Advection](https://gamedevdex.com/en/terms/magma-flowmap-uv) | Drive seamless directional lava or water currents around bends and boulders using dual-phase flowmaps. | [Open demo](https://gamedevdex.com/en/terms/magma-flowmap-uv) |
| [Cooled Basalt Crust Plates](https://gamedevdex.com/en/terms/cooled-basalt-crust) | Break glowing magma into dark drifting tectonic basalt rafts along cellular Voronoi fractures. | [Open demo](https://gamedevdex.com/en/terms/cooled-basalt-crust) |
| [Incandescent Magma Fissure Glow](https://gamedevdex.com/en/terms/incandescent-fissure-glow) | Ignite cracks between cooled crust plates with a pulsing blackbody thermal emission ramp. | [Open demo](https://gamedevdex.com/en/terms/incandescent-fissure-glow) |
| [Bubbling Magma Vertex Heave](https://gamedevdex.com/en/terms/magma-crust-displacement) | Deform the magma surface with slow viscous swells, inflating lava blisters, and recomputed normals. | [Open demo](https://gamedevdex.com/en/terms/magma-crust-displacement) |
| [Rising Heat-Haze Distortion](https://gamedevdex.com/en/terms/heat-haze-refraction) | Simulate shimmering thermal convection air rising off molten lava or hot engines. | [Open demo](https://gamedevdex.com/en/terms/heat-haze-refraction) |
| [Volcanic Cinders & Cliff Bounce](https://gamedevdex.com/en/terms/volcanic-ash-embers) | Spiral glowing embers and ash aloft while flickering magma uplight illuminates surrounding cliffs. | [Open demo](https://gamedevdex.com/en/terms/volcanic-ash-embers) |

### Stylized Snow, Trails & Sparkle Shader ([lab](https://gamedevdex.com/en/3d/stylized-snow))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Snowdrift Basin & Alpine Whitebox Mesh](https://gamedevdex.com/en/terms/snow-drift-mesh) | Sculpt a densely subdivided rolling snowfield anchored by alpine landmarks for real-time trail deformation. | [Open demo](https://gamedevdex.com/en/terms/snow-drift-mesh) |
| [Interactive Snow Trail Indentation](https://gamedevdex.com/en/terms/snow-trail-indentation) | Carve persistent recessed footprints and sled tracks into deep snow via height-mask vertex displacement. | [Open demo](https://gamedevdex.com/en/terms/snow-trail-indentation) |
| [Displaced Snow Berm & Compression Normals](https://gamedevdex.com/en/terms/snow-rim-berm) | Pile pushed-aside powder into raised ridges flanking snow tracks and recompute crisp normals. | [Open demo](https://gamedevdex.com/en/terms/snow-rim-berm) |
| [Cool Shadow Shift & Snow Subsurface Wrap](https://gamedevdex.com/en/terms/snow-subsurface-tint) | Replace muddy grey snow shadows with luminous cobalt-blue hollows and warm backlit subsurface scatter. | [Open demo](https://gamedevdex.com/en/terms/snow-subsurface-tint) |
| [Wind-Sculpted Snow Ripples (Sastrugi)](https://gamedevdex.com/en/terms/wind-sculpted-sastrugi) | Carve directional wind-blown snow waves across exposed drift crests while leaving packed trails smooth. | [Open demo](https://gamedevdex.com/en/terms/wind-sculpted-sastrugi) |
| [Specular Snow Glitter & Grazing Ice Sheen](https://gamedevdex.com/en/terms/glittering-snow-flakes) | Make thousands of sunlit snow micro-crystals twinkle dynamically as you orbit the camera. | [Open demo](https://gamedevdex.com/en/terms/glittering-snow-flakes) |
| [Drifting Snowflakes & Wind-Blown Spindrift](https://gamedevdex.com/en/terms/falling-snow-particles) | Animate GPU-driven fluttering snowfall and low-altitude wind-blown snow mist across drift crests. | [Open demo](https://gamedevdex.com/en/terms/falling-snow-particles) |

### Shell-Textured Fur & Plush Shader ([lab](https://gamedevdex.com/en/3d/stylized-fur))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Base White Plush Hull & Groom Surface](https://gamedevdex.com/en/terms/fur-base-hull) | Sculpt a smooth, seam-free inner mesh with regional fur-length vertex masks for shell-textured fur. | [Open demo](https://gamedevdex.com/en/terms/fur-base-hull) |
| [Concentric Shell-Texturing Layer Stack](https://gamedevdex.com/en/terms/shell-extrusion-stack) | Extrude dozens of concentric mesh layers along smooth normals in one draw call to build volumetric fur. | [Open demo](https://gamedevdex.com/en/terms/shell-extrusion-stack) |
| [Procedural Strand Density & Tip Alpha Taper](https://gamedevdex.com/en/terms/strand-alpha-taper) | Carve thousands of pointed 3D fur tufts by shrinking cellular circular alpha cutouts as shell height rises. | [Open demo](https://gamedevdex.com/en/terms/strand-alpha-taper) |
| [Shell-Depth Root Ambient Occlusion](https://gamedevdex.com/en/terms/fur-root-occlusion) | Darken deep inner fur shells into warm undercoat shadows so plush volume pops immediately. | [Open demo](https://gamedevdex.com/en/terms/fur-root-occlusion) |
| [Tangent Groom Flow & Gravity Droop](https://gamedevdex.com/en/terms/combed-fur-flow) | Bend outer fur tips smoothly along combed groom directions and natural gravity using quadratic shell curves. | [Open demo](https://gamedevdex.com/en/terms/combed-fur-flow) |
| [Velvet Sheen & Backlit Fuzz Rim](https://gamedevdex.com/en/terms/velvet-fuzz-rim) | Wrap grazing plush contours in a powdery microfiber Charlie sheen and warm backlit fur halo. | [Open demo](https://gamedevdex.com/en/terms/velvet-fuzz-rim) |
| [Grazing Silhouette Fins & Wind Ripple](https://gamedevdex.com/en/terms/silhouette-fur-fins) | Seal shell edge gaps with grazing-angle silhouette fur fin cards and synchronized traveling wind waves. | [Open demo](https://gamedevdex.com/en/terms/silhouette-fur-fins) |

### Stylized Magic Portal, Vortex & Refraction ([lab](https://gamedevdex.com/en/3d/stylized-portal))

| Term | What it does | Live demo |
| --- | --- | --- |
| [Base White Rune Archway & Portal Disc](https://gamedevdex.com/en/terms/portal-arch-mesh) | Fit a circular portal surface inside a stone arch on a stepped base. | [Open demo](https://gamedevdex.com/en/terms/portal-arch-mesh) |
| [Polar-Coordinate Swirl & Spiral UV Twist](https://gamedevdex.com/en/terms/polar-vortex-swirl) | Twist a texture into a spiral that draws the eye inward. | [Open demo](https://gamedevdex.com/en/terms/polar-vortex-swirl) |
| [Multi-Octave Arcane Energy Tendrils](https://gamedevdex.com/en/terms/arcane-noise-tendrils) | Weave luminous filaments through the spiral. | [Open demo](https://gamedevdex.com/en/terms/arcane-noise-tendrils) |
| [Deep Starfield Parallax & Event Horizon](https://gamedevdex.com/en/terms/dimensional-parallax-void) | Give the opening depth with stars that shift as the camera moves. | [Open demo](https://gamedevdex.com/en/terms/dimensional-parallax-void) |
| [Rim Space-Warp & Edge Chromatic Lens](https://gamedevdex.com/en/terms/portal-edge-refraction) | Bend the image and split colors along the portal rim. | [Open demo](https://gamedevdex.com/en/terms/portal-edge-refraction) |
| [Rotating Glowing Rune Rings & Arch Glyphs](https://gamedevdex.com/en/terms/runic-ring-orbit) | Spin two rings of runes around the opening and light the carvings. | [Open demo](https://gamedevdex.com/en/terms/runic-ring-orbit) |
| [Spiraling Inflow Motes & Portal Pulse](https://gamedevdex.com/en/terms/vortex-spark-inflow) | Pull sparks off the steps into a pulsing vortex. | [Open demo](https://gamedevdex.com/en/terms/vortex-spark-inflow) |

## Gameplay terms

### Game Feel

| Term | What it does | Live demo |
| --- | --- | --- |
| [Screen Shake](https://gamedevdex.com/en/terms/screen-shake) | Offset camera position briefly to sell force. | [Open demo](https://gamedevdex.com/en/terms/screen-shake) |
| [Lerp / Damping](https://gamedevdex.com/en/terms/lerp-damping) | Blend smoothly toward a target value over time. | [Open demo](https://gamedevdex.com/en/terms/lerp-damping) |
| [Squash & Stretch](https://gamedevdex.com/en/terms/squash-stretch) | Deform scale on takeoff and landing while keeping area. | [Open demo](https://gamedevdex.com/en/terms/squash-stretch) |
| [Camera Lookahead](https://gamedevdex.com/en/terms/camera-lookahead) | Shift camera focus ahead of the player facing direction. | [Open demo](https://gamedevdex.com/en/terms/camera-lookahead) |
| [Hit Reaction](https://gamedevdex.com/en/terms/hit-reaction) | Play a directional flinch pose when damaged. | [Open demo](https://gamedevdex.com/en/terms/hit-reaction) |
| [Motion Blur](https://gamedevdex.com/en/terms/motion-blur) | Ghost trailing sprites during fast movement. | [Open demo](https://gamedevdex.com/en/terms/motion-blur) |
| [Particle Burst](https://gamedevdex.com/en/terms/particle-burst) | Emit a short radial particle pop on events. | [Open demo](https://gamedevdex.com/en/terms/particle-burst) |
| [Parallax](https://gamedevdex.com/en/terms/parallax) | Scroll background layers at different speeds. | [Open demo](https://gamedevdex.com/en/terms/parallax) |

### Movement

| Term | What it does | Live demo |
| --- | --- | --- |
| [Coyote Time](https://gamedevdex.com/en/terms/coyote-time) | Allow jumping briefly after leaving a ledge. | [Open demo](https://gamedevdex.com/en/terms/coyote-time) |
| [Input Buffering](https://gamedevdex.com/en/terms/input-buffering) | Queue an early jump press until the character lands. | [Open demo](https://gamedevdex.com/en/terms/input-buffering) |
| [Variable Jump Height](https://gamedevdex.com/en/terms/variable-jump-height) | Cut upward velocity on early release for short hops. | [Open demo](https://gamedevdex.com/en/terms/variable-jump-height) |
| [Wall Slide & Jump](https://gamedevdex.com/en/terms/wall-slide-jump) | Cap wall descent speed and kick off in a diagonal arc. | [Open demo](https://gamedevdex.com/en/terms/wall-slide-jump) |
| [Double Jump](https://gamedevdex.com/en/terms/double-jump) | Grant a second mid-air jump after leaving the ground. | [Open demo](https://gamedevdex.com/en/terms/double-jump) |
| [Dash](https://gamedevdex.com/en/terms/dash) | Burst move horizontally with a short cooldown. | [Open demo](https://gamedevdex.com/en/terms/dash) |
| [Ledge Grab](https://gamedevdex.com/en/terms/ledge-grab) | Catch and hang on ledge lips when rising or falling past them. | [Open demo](https://gamedevdex.com/en/terms/ledge-grab) |
| [Screen Wrap](https://gamedevdex.com/en/terms/screen-wrap) | Teleport entities from one screen edge to the opposite edge. | [Open demo](https://gamedevdex.com/en/terms/screen-wrap) |

### Physics

| Term | What it does | Live demo |
| --- | --- | --- |
| [AABB Collision](https://gamedevdex.com/en/terms/aabb-collision) | Fast overlap check using unrotated bounding boxes. | [Open demo](https://gamedevdex.com/en/terms/aabb-collision) |
| [Delta Time](https://gamedevdex.com/en/terms/delta-time) | Scale movement by elapsed frame time for consistent speed. | [Open demo](https://gamedevdex.com/en/terms/delta-time) |
| [Raycasting](https://gamedevdex.com/en/terms/raycasting) | Project a ray to detect first obstacle hit and normal. | [Open demo](https://gamedevdex.com/en/terms/raycasting) |
| [Fixed Timestep](https://gamedevdex.com/en/terms/fixed-timestep) | Step physics at a constant 60Hz rate with an accumulator. | [Open demo](https://gamedevdex.com/en/terms/fixed-timestep) |
| [Gravity Scale](https://gamedevdex.com/en/terms/gravity-scale) | Multiply gravity per actor for floaty or heavy feels. | [Open demo](https://gamedevdex.com/en/terms/gravity-scale) |
| [One-Way Platform](https://gamedevdex.com/en/terms/one-way-platform) | Collide from above only so players can jump through from below. | [Open demo](https://gamedevdex.com/en/terms/one-way-platform) |
| [Tilemap Collision](https://gamedevdex.com/en/terms/tilemap-collision) | Resolve movement against a grid of solid tiles. | [Open demo](https://gamedevdex.com/en/terms/tilemap-collision) |
| [Projectile](https://gamedevdex.com/en/terms/projectile) | Spawn a moving hitbox with lifetime and collision rules. | [Open demo](https://gamedevdex.com/en/terms/projectile) |

### Combat

| Term | What it does | Live demo |
| --- | --- | --- |
| [Hitstop](https://gamedevdex.com/en/terms/hitstop) | Pause frames on impact to add strike weight. | [Open demo](https://gamedevdex.com/en/terms/hitstop) |
| [Anticipation](https://gamedevdex.com/en/terms/anticipation) | Pull back briefly before a strike or dash to telegraph force. | [Open demo](https://gamedevdex.com/en/terms/anticipation) |
| [Invincibility Frames](https://gamedevdex.com/en/terms/i-frames) | Grant brief post-hit immunity so hazards cannot chain-kill. | [Open demo](https://gamedevdex.com/en/terms/i-frames) |
| [Knockback & Impulse](https://gamedevdex.com/en/terms/knockback) | Launch hit targets with velocity impulse and friction decay. | [Open demo](https://gamedevdex.com/en/terms/knockback) |
| [Parry](https://gamedevdex.com/en/terms/parry) | Deflect attacks with a precise timing window. | [Open demo](https://gamedevdex.com/en/terms/parry) |
| [Combo System](https://gamedevdex.com/en/terms/combo-system) | Chain attacks into a sequenced string with cancel windows. | [Open demo](https://gamedevdex.com/en/terms/combo-system) |
| [Stun](https://gamedevdex.com/en/terms/stun) | Temporarily lock a target out of actions. | [Open demo](https://gamedevdex.com/en/terms/stun) |
| [Armor / Hyper Armor](https://gamedevdex.com/en/terms/armor) | Ignore hitstun so committed attacks cannot be interrupted. | [Open demo](https://gamedevdex.com/en/terms/armor) |

### Architecture

| Term | What it does | Live demo |
| --- | --- | --- |
| [Object Pooling](https://gamedevdex.com/en/terms/object-pooling) | Reuse pre-allocated objects instead of spawning new ones. | [Open demo](https://gamedevdex.com/en/terms/object-pooling) |
| [State Machine](https://gamedevdex.com/en/terms/state-machine) | Model entity behavior as discrete states and guarded transitions. | [Open demo](https://gamedevdex.com/en/terms/state-machine) |
| [Spatial Hash Grid](https://gamedevdex.com/en/terms/spatial-hash-grid) | Partition 2D space into cells to skip distant checks. | [Open demo](https://gamedevdex.com/en/terms/spatial-hash-grid) |
| [Event Bus / Pub-Sub](https://gamedevdex.com/en/terms/event-bus) | Broadcast typed gameplay events to decoupled listeners. | [Open demo](https://gamedevdex.com/en/terms/event-bus) |
| [Behavior Tree](https://gamedevdex.com/en/terms/behavior-tree) | Compose AI from composable selector and sequence nodes. | [Open demo](https://gamedevdex.com/en/terms/behavior-tree) |
| [Entity Component System](https://gamedevdex.com/en/terms/entity-component-system) | Store gameplay data as composable components on entities. | [Open demo](https://gamedevdex.com/en/terms/entity-component-system) |
| [Pathfinding](https://gamedevdex.com/en/terms/pathfinding) | Compute a grid or navmesh path around obstacles. | [Open demo](https://gamedevdex.com/en/terms/pathfinding) |
| [Steering Behaviors](https://gamedevdex.com/en/terms/steering-behaviors) | Blend seek, flee, and avoid forces for natural motion. | [Open demo](https://gamedevdex.com/en/terms/steering-behaviors) |

## Other languages

| Language | Home | 3D labs | Genre guides |
| --- | --- | --- | --- |
| English | [/en](https://gamedevdex.com/en) | [/en/3d](https://gamedevdex.com/en/3d) | [/en/genres](https://gamedevdex.com/en/genres) |
| 简体中文 | [/zh](https://gamedevdex.com/zh) | [/zh/3d](https://gamedevdex.com/zh/3d) | [/zh/genres](https://gamedevdex.com/zh/genres) |
| 繁體中文 | [/zh-TW](https://gamedevdex.com/zh-TW) | [/zh-TW/3d](https://gamedevdex.com/zh-TW/3d) | [/zh-TW/genres](https://gamedevdex.com/zh-TW/genres) |
| 日本語 | [/ja](https://gamedevdex.com/ja) | [/ja/3d](https://gamedevdex.com/ja/3d) | [/ja/genres](https://gamedevdex.com/ja/genres) |
| 한국어 | [/ko](https://gamedevdex.com/ko) | [/ko/3d](https://gamedevdex.com/ko/3d) | [/ko/genres](https://gamedevdex.com/ko/genres) |
| Español | [/es](https://gamedevdex.com/es) | [/es/3d](https://gamedevdex.com/es/3d) | [/es/genres](https://gamedevdex.com/es/genres) |
| Français | [/fr](https://gamedevdex.com/fr) | [/fr/3d](https://gamedevdex.com/fr/3d) | [/fr/genres](https://gamedevdex.com/fr/genres) |
| Deutsch | [/de](https://gamedevdex.com/de) | [/de/3d](https://gamedevdex.com/de/3d) | [/de/genres](https://gamedevdex.com/de/genres) |

## How to use this index

1. Pick a term you keep seeing in tutorials or AI-generated code (for example *coyote time* or *triplanar mapping*).
2. Open its live demo and change the parameters until the behavior matches what you want.
3. Copy the generated prompt into your AI coding assistant, or follow the Blender / Three.js / Godot notes in the 3D labs.
4. Building a specific kind of game? Start from its [genre guide](https://gamedevdex.com/en/genres) to see which terms and labs matter most.

## Suggested learning paths

- **Platformer feel:** [Coyote Time](https://gamedevdex.com/en/terms/coyote-time) → [Input Buffering](https://gamedevdex.com/en/terms/input-buffering) → [Variable Jump Height](https://gamedevdex.com/en/terms/variable-jump-height) → [Squash & Stretch](https://gamedevdex.com/en/terms/squash-stretch) → [Screen Shake](https://gamedevdex.com/en/terms/screen-shake)
- **Melee combat feel:** [Anticipation](https://gamedevdex.com/en/terms/anticipation) → [Hitstop](https://gamedevdex.com/en/terms/hitstop) → [Knockback & Impulse](https://gamedevdex.com/en/terms/knockback) → [Hit Reaction](https://gamedevdex.com/en/terms/hit-reaction) → [Invincibility Frames](https://gamedevdex.com/en/terms/i-frames)
- **Stylized 3D look:** [Stylized Foliage Stack](https://gamedevdex.com/en/foliage) → [Stylized Terrain & Triplanar Splatting](https://gamedevdex.com/en/3d/stylized-terrain) → [Stylized Water Shader](https://gamedevdex.com/en/3d/stylized-water) → [Toon & NPR Character Shader](https://gamedevdex.com/en/3d/toon-character) → [Post-Processing: Outlines, Bloom & Grading](https://gamedevdex.com/en/3d/post-processing)
- **Atmosphere & effects:** [Volumetric Sky, Clouds & Atmosphere](https://gamedevdex.com/en/3d/volumetric-sky) → [Real-Time Lighting, Shadows & SSAO](https://gamedevdex.com/en/3d/realtime-lighting) → [Stylized Fire, Smoke & VFX Shader](https://gamedevdex.com/en/3d/stylized-vfx) → [Dissolve, Hologram & Forcefield Shader](https://gamedevdex.com/en/3d/dissolve-hologram)

## Contributing

Found a broken link, or a term you think deserves an interactive demo? Open an issue with the term name and a short description of how it should be visualized.

## License

The contents of this index (README and structure) are released under the [MIT License](LICENSE). GameDevDex itself and its demos are hosted at [https://gamedevdex.com](https://gamedevdex.com).
