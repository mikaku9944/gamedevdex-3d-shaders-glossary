# Game Dev Glossary & 3D Shader Labs Index

> A curated, link-by-link index of **[GameDevDex](https://gamedevdex.com)**, an interactive visual glossary of game-development terms.
> Every term has a live, tunable demo, so you can *see* what a mechanic or shader technique does before you build it.

**Website:** [https://gamedevdex.com](https://gamedevdex.com) · **3D Labs hub:** [https://gamedevdex.com/en/3d](https://gamedevdex.com/en/3d) · **中文:** [https://gamedevdex.com/zh](https://gamedevdex.com/zh)

---

## What is GameDevDex?

[GameDevDex](https://gamedevdex.com) is a visual, interactive game-dev glossary for indie developers and vibe coders. Instead of a wall of definitions, each entry pairs a plain-language explanation with a live sandbox: you drag the parameters (durations, strengths, thresholds, colors) and watch the effect change in real time. Each entry also ships a copyable, parameter-aware prompt you can paste into an AI coding assistant to implement the technique in your own project.

- **78 interactive terms** across Game Feel, Movement, Physics, Combat, Architecture, and 3D & Shaders.
- **8 languages:** English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch.
- **Progressive 3D shader labs** that start from a plain white mesh and add one rendering layer at a time, with notes for **Blender 4.x**, **Three.js (GLSL)** and **Godot 4 (`.gdshader`)**.

## Progressive 3D Labs (white mesh → finished shader)

Each lab is a layered walkthrough: toggle layers on and off to see exactly what each technique contributes to the final look.

| Lab | Layers | What you learn | Link |
| --- | --- | --- | --- |
| 3D Labs Hub | All labs | Overview of every progressive 3D lab | [https://gamedevdex.com/en/3d](https://gamedevdex.com/en/3d) |
| Stylized Foliage | 8 | Canopy cards, alpha cutout, spherical normals, SSS, wind | [https://gamedevdex.com/en/foliage](https://gamedevdex.com/en/foliage) |
| Stylized Water | 8 | Gerstner waves, depth absorption, Fresnel, foam, caustics, refraction | [https://gamedevdex.com/en/3d/stylized-water](https://gamedevdex.com/en/3d/stylized-water) |
| Toon & NPR Character | 8 | Inverted-hull outlines, cel ramps, hair angel-ring, rim light, SDF face shadows | [https://gamedevdex.com/en/3d/toon-character](https://gamedevdex.com/en/3d/toon-character) |
| Stylized Terrain & Triplanar | 7 | Heightmaps, splatmaps, slope masks, triplanar projection, height blending | [https://gamedevdex.com/en/3d/stylized-terrain](https://gamedevdex.com/en/3d/stylized-terrain) |
| PBR Material & Microsurface | 7 | Albedo, normal maps, metallic-roughness BRDF, AO, IBL, parallax occlusion | [https://gamedevdex.com/en/3d/pbr-pipeline](https://gamedevdex.com/en/3d/pbr-pipeline) |

## 3D & Shader terms

### Stylized Foliage

| Term | What it does | Live demo |
| --- | --- | --- |
| [Foliage Cards](https://gamedevdex.com/en/terms/foliage-cards) | Clustered low-poly quad planes that form a stylized canopy volume. | [Open lab](https://gamedevdex.com/en/terms/foliage-cards) |
| [Alpha Cutout](https://gamedevdex.com/en/terms/alpha-cutout) | Discard transparent pixels below a threshold for crisp leaf silhouettes. | [Open lab](https://gamedevdex.com/en/terms/alpha-cutout) |
| [Spherical Normal Transfer](https://gamedevdex.com/en/terms/normal-transfer) | Replace flat card normals with smooth outward spherical normals. | [Open lab](https://gamedevdex.com/en/terms/normal-transfer) |
| [Vertex Color Gradient](https://gamedevdex.com/en/terms/vertex-color-gradient) | Bake radial fake AO and canopy height directly into vertex colors. | [Open lab](https://gamedevdex.com/en/terms/vertex-color-gradient) |
| [Toon / Cel Shading](https://gamedevdex.com/en/terms/toon-shading) | Quantize smooth lighting into crisp painterly color bands. | [Open lab](https://gamedevdex.com/en/terms/toon-shading) |
| [Subsurface Scattering](https://gamedevdex.com/en/terms/subsurface-scattering) | Simulate warm sunlight glowing through backlit leaves. | [Open lab](https://gamedevdex.com/en/terms/subsurface-scattering) |
| [Vertex Wind Shader](https://gamedevdex.com/en/terms/vertex-wind-shader) | Animate canopy sway and leaf flutter directly on the GPU. | [Open lab](https://gamedevdex.com/en/terms/vertex-wind-shader) |
| [GPU Instancing & Dithered LOD](https://gamedevdex.com/en/terms/gpu-instancing) | Draw entire forests in minimal draw calls with smooth dithered fade. | [Open lab](https://gamedevdex.com/en/terms/gpu-instancing) |

### Stylized Water

| Term | What it does | Live demo |
| --- | --- | --- |
| [Water Plane Mesh](https://gamedevdex.com/en/terms/water-plane-mesh) | Subdivide a horizontal water grid dense enough for smooth GPU waves. | [Open lab](https://gamedevdex.com/en/terms/water-plane-mesh) |
| [Gerstner Waves](https://gamedevdex.com/en/terms/gerstner-waves) | Displace water vertices horizontally and vertically for sharp stylized crests. | [Open lab](https://gamedevdex.com/en/terms/gerstner-waves) |
| [Depth Color Absorption](https://gamedevdex.com/en/terms/depth-color-absorption) | Shift shallow turquoise into deep cobalt via Beer-Lambert light absorption. | [Open lab](https://gamedevdex.com/en/terms/depth-color-absorption) |
| [Fresnel Sky Reflection](https://gamedevdex.com/en/terms/fresnel-reflection) | Reflect bright sky gradients at grazing angles while keeping top-down views clear. | [Open lab](https://gamedevdex.com/en/terms/fresnel-reflection) |
| [Dual Normal Ripples](https://gamedevdex.com/en/terms/dual-normal-ripples) | Counter-scroll two ripple normal maps for organic micro-waves and sun glints. | [Open lab](https://gamedevdex.com/en/terms/dual-normal-ripples) |
| [Shoreline Contact Foam](https://gamedevdex.com/en/terms/shoreline-foam) | Draw animated white foam bands wherever water meets coasts, rocks, or piers. | [Open lab](https://gamedevdex.com/en/terms/shoreline-foam) |
| [Voronoi Caustics](https://gamedevdex.com/en/terms/voronoi-caustics) | Project dancing turquoise cellular light webs onto shallow underwater floors. | [Open lab](https://gamedevdex.com/en/terms/voronoi-caustics) |
| [Refraction Distortion](https://gamedevdex.com/en/terms/refraction-distortion) | Bend and shimmer submerged terrain beneath animated surface ripple normals. | [Open lab](https://gamedevdex.com/en/terms/refraction-distortion) |

### Toon & NPR Character

| Term | What it does | Live demo |
| --- | --- | --- |
| [Character Base Mesh & Smooth Normals](https://gamedevdex.com/en/terms/character-base-mesh) | Sculpt clean anime bust topology with baked averaged normals for NPR shading. | [Open lab](https://gamedevdex.com/en/terms/character-base-mesh) |
| [Inverted-Hull Backface Outline](https://gamedevdex.com/en/terms/inverted-hull-outline) | Extrude backfaces along smoothed normals for crisp variable-width anime ink contours. | [Open lab](https://gamedevdex.com/en/terms/inverted-hull-outline) |
| [Stepped Cel Ramp](https://gamedevdex.com/en/terms/stepped-cel-ramp) | Quantize diffuse light into crisp anime color blocks with hue-shifted colored shadows. | [Open lab](https://gamedevdex.com/en/terms/stepped-cel-ramp) |
| [Anisotropic Hair Angel-Ring](https://gamedevdex.com/en/terms/specular-hair-band) | Paint a curved Kajiya-Kay specular halo ribbon across stylized anime hair locks. | [Open lab](https://gamedevdex.com/en/terms/specular-hair-band) |
| [MatCap Shading](https://gamedevdex.com/en/terms/matcap-shading) | Map view-space normals to a 2D material sphere for cheap painted-metal reflections. | [Open lab](https://gamedevdex.com/en/terms/matcap-shading) |
| [Directional Fresnel Rim Light](https://gamedevdex.com/en/terms/rim-light-fresnel) | Carve character silhouettes off the background with a crisp light-masked rim edge. | [Open lab](https://gamedevdex.com/en/terms/rim-light-fresnel) |
| [Screen-Space Halftone & Hatching](https://gamedevdex.com/en/terms/halftone-shadow-hatching) | Print Spider-Verse halftone dots and angled ink hatching strictly inside shadows. | [Open lab](https://gamedevdex.com/en/terms/halftone-shadow-hatching) |
| [SDF Face Shadow Map](https://gamedevdex.com/en/terms/sdf-face-shadow) | Replace noisy 3D nose/cheek shadows with a sweeping Genshin-style 2D face SDF. | [Open lab](https://gamedevdex.com/en/terms/sdf-face-shadow) |

### Stylized Terrain & Triplanar

| Term | What it does | Live demo |
| --- | --- | --- |
| [Heightmap Terrain Mesh](https://gamedevdex.com/en/terms/heightmap-terrain-mesh) | Displace a subdivided grid with a 2D elevation field and finite-difference normals. | [Open lab](https://gamedevdex.com/en/terms/heightmap-terrain-mesh) |
| [Multi-Layer Splatmap Blending](https://gamedevdex.com/en/terms/splatmap-blending) | Pack 4 biome weights into RGBA channels to paint grass, dirt trails, and snow. | [Open lab](https://gamedevdex.com/en/terms/splatmap-blending) |
| [World-Normal Slope Cliff Masking](https://gamedevdex.com/en/terms/slope-cliff-masking) | Automatically paint rock onto steep cliffs using dot(worldNormal, up). | [Open lab](https://gamedevdex.com/en/terms/slope-cliff-masking) |
| [Triplanar World-Space Projection](https://gamedevdex.com/en/terms/triplanar-mapping) | Eliminate vertical cliff UV stretching by projecting textures along X, Y, and Z. | [Open lab](https://gamedevdex.com/en/terms/triplanar-mapping) |
| [Height-Lerp Surface Transitions](https://gamedevdex.com/en/terms/height-blend-transition) | Replace muddy linear splat borders with crisp pebble, grass, and crevice seams. | [Open lab](https://gamedevdex.com/en/terms/height-blend-transition) |
| [Macro Anti-Tiling Variation](https://gamedevdex.com/en/terms/macro-color-variation) | Break up repeating ground tiles with low-frequency world-space FBM color sweeps. | [Open lab](https://gamedevdex.com/en/terms/macro-color-variation) |
| [GPU-Instanced Stylized Grass](https://gamedevdex.com/en/terms/procedural-grass-tufts) | Scatter hundreds of wind-swaying grass tufts on flat meadows in one draw call. | [Open lab](https://gamedevdex.com/en/terms/procedural-grass-tufts) |

### PBR Material & Microsurface

| Term | What it does | Live demo |
| --- | --- | --- |
| [PBR Shader Orb Base Mesh](https://gamedevdex.com/en/terms/pbr-base-mesh) | Calibrate PBR shaders on a multi-zone hero orb with clean bevels and tangents. | [Open lab](https://gamedevdex.com/en/terms/pbr-base-mesh) |
| [Calibrated Albedo / Base Color](https://gamedevdex.com/en/terms/albedo-base-color) | Author linear surface pigments free of baked shadows inside real reflectance bounds. | [Open lab](https://gamedevdex.com/en/terms/albedo-base-color) |
| [Tangent-Space Normal Mapping](https://gamedevdex.com/en/terms/tangent-normal-map) | Carve fine engravings, hammered dimples, and grain per pixel with zero extra tris. | [Open lab](https://gamedevdex.com/en/terms/tangent-normal-map) |
| [Metallic-Roughness Cook-Torrance BRDF](https://gamedevdex.com/en/terms/roughness-metallic-workflow) | Separate tinted metal reflections from dielectric highlights using GGX microfacets. | [Open lab](https://gamedevdex.com/en/terms/roughness-metallic-workflow) |
| [Baked Ambient Occlusion](https://gamedevdex.com/en/terms/ambient-occlusion-map) | Darken recessed grooves and contact crevices selectively in indirect lighting. | [Open lab](https://gamedevdex.com/en/terms/ambient-occlusion-map) |
| [Image-Based Lighting (IBL)](https://gamedevdex.com/en/terms/environment-ibl) | Reflect a roughness-filtered HDR sky dome so metals come alive even in shadow. | [Open lab](https://gamedevdex.com/en/terms/environment-ibl) |
| [Parallax Occlusion & Clearcoat](https://gamedevdex.com/en/terms/parallax-occlusion-mapping) | Raymarch true 3D carved relief depth and layer a glossy lacquer clearcoat sheen. | [Open lab](https://gamedevdex.com/en/terms/parallax-occlusion-mapping) |

## Gameplay terms

### Game Feel

| Term | What it does | Live demo |
| --- | --- | --- |
| [Screen Shake](https://gamedevdex.com/en/terms/screen-shake) | Offset camera position briefly to sell force. | [Open lab](https://gamedevdex.com/en/terms/screen-shake) |
| [Lerp / Damping](https://gamedevdex.com/en/terms/lerp-damping) | Blend smoothly toward a target value over time. | [Open lab](https://gamedevdex.com/en/terms/lerp-damping) |
| [Squash & Stretch](https://gamedevdex.com/en/terms/squash-stretch) | Deform scale on takeoff and landing while keeping area. | [Open lab](https://gamedevdex.com/en/terms/squash-stretch) |
| [Camera Lookahead](https://gamedevdex.com/en/terms/camera-lookahead) | Shift camera focus ahead of the player facing direction. | [Open lab](https://gamedevdex.com/en/terms/camera-lookahead) |
| [Hit Reaction](https://gamedevdex.com/en/terms/hit-reaction) | Play a directional flinch pose when damaged. | [Open lab](https://gamedevdex.com/en/terms/hit-reaction) |
| [Motion Blur](https://gamedevdex.com/en/terms/motion-blur) | Ghost trailing sprites during fast movement. | [Open lab](https://gamedevdex.com/en/terms/motion-blur) |
| [Particle Burst](https://gamedevdex.com/en/terms/particle-burst) | Emit a short radial particle pop on events. | [Open lab](https://gamedevdex.com/en/terms/particle-burst) |
| [Parallax](https://gamedevdex.com/en/terms/parallax) | Scroll background layers at different speeds. | [Open lab](https://gamedevdex.com/en/terms/parallax) |

### Movement

| Term | What it does | Live demo |
| --- | --- | --- |
| [Coyote Time](https://gamedevdex.com/en/terms/coyote-time) | Allow jumping briefly after leaving a ledge. | [Open lab](https://gamedevdex.com/en/terms/coyote-time) |
| [Input Buffering](https://gamedevdex.com/en/terms/input-buffering) | Queue an early jump press until the character lands. | [Open lab](https://gamedevdex.com/en/terms/input-buffering) |
| [Variable Jump Height](https://gamedevdex.com/en/terms/variable-jump-height) | Cut upward velocity on early release for short hops. | [Open lab](https://gamedevdex.com/en/terms/variable-jump-height) |
| [Wall Slide & Jump](https://gamedevdex.com/en/terms/wall-slide-jump) | Cap wall descent speed and kick off in a diagonal arc. | [Open lab](https://gamedevdex.com/en/terms/wall-slide-jump) |
| [Double Jump](https://gamedevdex.com/en/terms/double-jump) | Grant a second mid-air jump after leaving the ground. | [Open lab](https://gamedevdex.com/en/terms/double-jump) |
| [Dash](https://gamedevdex.com/en/terms/dash) | Burst move horizontally with a short cooldown. | [Open lab](https://gamedevdex.com/en/terms/dash) |
| [Ledge Grab](https://gamedevdex.com/en/terms/ledge-grab) | Catch and hang on ledge lips when rising or falling past them. | [Open lab](https://gamedevdex.com/en/terms/ledge-grab) |
| [Screen Wrap](https://gamedevdex.com/en/terms/screen-wrap) | Teleport entities from one screen edge to the opposite edge. | [Open lab](https://gamedevdex.com/en/terms/screen-wrap) |

### Physics

| Term | What it does | Live demo |
| --- | --- | --- |
| [AABB Collision](https://gamedevdex.com/en/terms/aabb-collision) | Fast overlap check using unrotated bounding boxes. | [Open lab](https://gamedevdex.com/en/terms/aabb-collision) |
| [Delta Time](https://gamedevdex.com/en/terms/delta-time) | Scale movement by elapsed frame time for consistent speed. | [Open lab](https://gamedevdex.com/en/terms/delta-time) |
| [Raycasting](https://gamedevdex.com/en/terms/raycasting) | Project a ray to detect first obstacle hit and normal. | [Open lab](https://gamedevdex.com/en/terms/raycasting) |
| [Fixed Timestep](https://gamedevdex.com/en/terms/fixed-timestep) | Step physics at a constant 60Hz rate with an accumulator. | [Open lab](https://gamedevdex.com/en/terms/fixed-timestep) |
| [Gravity Scale](https://gamedevdex.com/en/terms/gravity-scale) | Multiply gravity per actor for floaty or heavy feels. | [Open lab](https://gamedevdex.com/en/terms/gravity-scale) |
| [One-Way Platform](https://gamedevdex.com/en/terms/one-way-platform) | Collide from above only so players can jump through from below. | [Open lab](https://gamedevdex.com/en/terms/one-way-platform) |
| [Tilemap Collision](https://gamedevdex.com/en/terms/tilemap-collision) | Resolve movement against a grid of solid tiles. | [Open lab](https://gamedevdex.com/en/terms/tilemap-collision) |
| [Projectile](https://gamedevdex.com/en/terms/projectile) | Spawn a moving hitbox with lifetime and collision rules. | [Open lab](https://gamedevdex.com/en/terms/projectile) |

### Combat

| Term | What it does | Live demo |
| --- | --- | --- |
| [Hitstop](https://gamedevdex.com/en/terms/hitstop) | Pause frames on impact to add strike weight. | [Open lab](https://gamedevdex.com/en/terms/hitstop) |
| [Anticipation](https://gamedevdex.com/en/terms/anticipation) | Pull back briefly before a strike or dash to telegraph force. | [Open lab](https://gamedevdex.com/en/terms/anticipation) |
| [Invincibility Frames](https://gamedevdex.com/en/terms/i-frames) | Grant brief post-hit immunity so hazards cannot chain-kill. | [Open lab](https://gamedevdex.com/en/terms/i-frames) |
| [Knockback & Impulse](https://gamedevdex.com/en/terms/knockback) | Launch hit targets with velocity impulse and friction decay. | [Open lab](https://gamedevdex.com/en/terms/knockback) |
| [Parry](https://gamedevdex.com/en/terms/parry) | Deflect attacks with a precise timing window. | [Open lab](https://gamedevdex.com/en/terms/parry) |
| [Combo System](https://gamedevdex.com/en/terms/combo-system) | Chain attacks into a sequenced string with cancel windows. | [Open lab](https://gamedevdex.com/en/terms/combo-system) |
| [Stun](https://gamedevdex.com/en/terms/stun) | Temporarily lock a target out of actions. | [Open lab](https://gamedevdex.com/en/terms/stun) |
| [Armor / Hyper Armor](https://gamedevdex.com/en/terms/armor) | Ignore hitstun so committed attacks cannot be interrupted. | [Open lab](https://gamedevdex.com/en/terms/armor) |

### Architecture

| Term | What it does | Live demo |
| --- | --- | --- |
| [Object Pooling](https://gamedevdex.com/en/terms/object-pooling) | Reuse pre-allocated objects instead of spawning new ones. | [Open lab](https://gamedevdex.com/en/terms/object-pooling) |
| [State Machine](https://gamedevdex.com/en/terms/state-machine) | Model entity behavior as discrete states and guarded transitions. | [Open lab](https://gamedevdex.com/en/terms/state-machine) |
| [Spatial Hash Grid](https://gamedevdex.com/en/terms/spatial-hash-grid) | Partition 2D space into cells to skip distant checks. | [Open lab](https://gamedevdex.com/en/terms/spatial-hash-grid) |
| [Event Bus / Pub-Sub](https://gamedevdex.com/en/terms/event-bus) | Broadcast typed gameplay events to decoupled listeners. | [Open lab](https://gamedevdex.com/en/terms/event-bus) |
| [Behavior Tree](https://gamedevdex.com/en/terms/behavior-tree) | Compose AI from composable selector and sequence nodes. | [Open lab](https://gamedevdex.com/en/terms/behavior-tree) |
| [Entity Component System](https://gamedevdex.com/en/terms/entity-component-system) | Store gameplay data as composable components on entities. | [Open lab](https://gamedevdex.com/en/terms/entity-component-system) |
| [Pathfinding](https://gamedevdex.com/en/terms/pathfinding) | Compute a grid or navmesh path around obstacles. | [Open lab](https://gamedevdex.com/en/terms/pathfinding) |
| [Steering Behaviors](https://gamedevdex.com/en/terms/steering-behaviors) | Blend seek, flee, and avoid forces for natural motion. | [Open lab](https://gamedevdex.com/en/terms/steering-behaviors) |

## How to use this index

1. Pick a term you keep seeing in tutorials or AI-generated code (for example *coyote time* or *triplanar mapping*).
2. Open its live demo and change the parameters until the behavior matches what you want.
3. Copy the generated prompt into your AI coding assistant, or follow the Blender / Three.js / Godot notes in the 3D labs.

## Suggested learning paths

- **Platformer feel:** [Coyote Time](https://gamedevdex.com/en/terms/coyote-time) → [Input Buffering](https://gamedevdex.com/en/terms/input-buffering) → [Variable Jump Height](https://gamedevdex.com/en/terms/variable-jump-height) → [Squash & Stretch](https://gamedevdex.com/en/terms/squash-stretch) → [Screen Shake](https://gamedevdex.com/en/terms/screen-shake)
- **Melee combat feel:** [Anticipation](https://gamedevdex.com/en/terms/anticipation) → [Hitstop](https://gamedevdex.com/en/terms/hitstop) → [Knockback & Impulse](https://gamedevdex.com/en/terms/knockback) → [Hit Reaction](https://gamedevdex.com/en/terms/hit-reaction) → [Invincibility Frames](https://gamedevdex.com/en/terms/i-frames)
- **Stylized 3D look:** [Stylized Foliage](https://gamedevdex.com/en/foliage) → [Stylized Terrain](https://gamedevdex.com/en/3d/stylized-terrain) → [Stylized Water](https://gamedevdex.com/en/3d/stylized-water) → [Toon & NPR Character](https://gamedevdex.com/en/3d/toon-character)

## Contributing

Found a broken link, or a term you think deserves an interactive demo? Open an issue with the term name and a short description of how it should be visualized.

## License

The contents of this index (README and structure) are released under the [MIT License](LICENSE). GameDevDex itself and its demos are hosted at [https://gamedevdex.com](https://gamedevdex.com).
