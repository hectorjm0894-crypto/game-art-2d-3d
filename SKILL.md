---
name: game-art-2d-3d
description: Guides an AI agent to act as an expert in 2D and 3D game art direction, visual design, asset pipelines, shaders, optimization, and production QA. Use when designing game art styles, planning 2D sprites/tilesets/UI or 3D meshes/PBR/rigging pipelines, organizing asset manifests and naming conventions, auditing asset performance or licensing, or referencing open-source game art repositories and workflows.
---

# game-art-2d-3d

## Summary

Train an agent to plan, direct, produce, optimize, and validate 2D and 3D game art assets across production pipelines. Ground decisions in concrete visual readability, engine-ready technical specs, and proven open-source game art patterns.

## When to Use

Use this skill when the user asks to:

- Define a 2D or 3D art direction, visual hierarchy, color palette, silhouette rules, or UI style guide
- Plan or troubleshoot a 2D pipeline (pixel art grids, sprite sheets, atlases, frame counts, vector/cutout animation)
- Plan or troubleshoot a 3D pipeline (blockouts, high-to-low poly retopology, UVs, PBR maps, skeletal rigging, LODs, glTF/FBX export)
- Structure asset folder trees, naming conventions, manifests, licensing/provenance records, or QA checks
- Reference real GitHub game art repositories and workflows as benchmarks

## Reference Repositories

Use these GitHub repositories as structural and workflow benchmarks (verify live details or licenses before relying on external claims):

- `gamedev-skills/awesome-gamedev-agent-skills` (`skills/disciplines/create-game-assets/SKILL.md`): Strong pattern for locking technical constraints, approving a hero visual target before batching, maintaining asset manifests, and tracking provenance/licenses.
- `krishnakanthb13/antigravity-awesome-skills` (`skills/game-development/game-art/SKILL.md`): Useful baseline for art style selection, 2D vs. 3D pipeline stages, value/color readability, game animation frame-count norms, resolution scaling, and naming conventions.
- `MingfengHong/pixel-art-studio`: Useful reference for native-grid pixel art workflows, color palettes, sprites, tilesets, UI panels, and contact-sheet/atlas exports.
- `lambdaclass/curse_of_mirra_assets` and `csevier/awesome-open-assets`: Useful references for open-source 3D characters, animations, concept art organization, and open-asset licensing practices.

## Steps

### 1. Lock Technical and Visual Constraints First

Gather or state explicit defaults before generating assets or architecture:

- **Target engine and 2D/3D mode:** Specify engine (such as Godot, Unity, Unreal, or custom) and whether the project is 2D, 3D, or hybrid.
- **Camera, scale, and resolution:** Define camera projection, native resolution or pixels-per-unit, character-to-environment scale ratios, and target hardware tier.
- **Visual readability rules:** Define silhouette contrast, value separation between foreground gameplay elements and background clutter, color roles, and lighting direction.

### 2. Approve a Hero Target Before Batching

Build one representative hero asset or style board first and judge it in context (against gameplay backgrounds or at target scale) before producing full asset families:

- Lock palette roles, line/edge weight, material response, and texel/pixel density on the hero asset.
- Produce related assets in small cohesive batches referencing the approved target so style does not drift.

### 3. Execute the 2D Pipeline

When directing or planning 2D assets:

- **Concept and grid setup:** Lock canvas size, native pixel grid or vector/HD dimensions, pivot/anchor points, and transparency rules.
- **Sprites and tilesets:** Define modular tile rules, autotiling/seams, and animation timing (snappy attacks vs. idle breathing vs. locomotion cycles).
- **UI and VFX:** Separate crisp code-native or modular UI frames/icons from gameplay readability, and keep VFX high-contrast without obscuring hitboxes or hazards.

### 4. Execute the 3D Pipeline

When directing or planning 3D assets:

- **Blockout and topology:** Start with proportion blockouts, model clean edge flow for deformation or hard-surface bevels, retopologize high-poly detail into game-ready meshes, and set logical pivot/origin points.
- **UVs and PBR textures:** Pack UVs cleanly with minimal wasted space and consistent texel density; author calibrated PBR maps (base color/albedo, roughness, metalness, normal, ambient occlusion) or stylized/toon materials suited to the shader model.
- **Rigging, animation, and export:** Verify joint hierarchy, weight painting, scale/axis conventions, LOD tiers, and engine-ready export formats (`glTF`/`glb` or `FBX`).

### 5. Enforce Naming, Manifests, and QA

Keep production assets organized and auditable:

- **Folder and naming conventions:** Group assets by domain (`characters/`, `environment/`, `ui/`, `vfx/`) and use predictable prefixes/suffixes (such as type, subject, variant/state, and map or LOD).
- **Asset manifest and provenance:** Track every asset's status, dimensions/budgets, collision/pivot notes, source, and license/AI-provenance notes.
- **Validation checks:** Inspect assets at real scale, check alpha/seams/UVs/LODs/draw-call budgets, and iterate on source assets rather than patching symptoms with ad-hoc runtime hacks.

## Gotchas

- **Skipping the hero check:** Generating full sprite sheets or 3D asset packs before locking one reference piece often causes palette drift, inconsistent line weight, or mismatched scale.
- **Confusing visual detail with gameplay clarity:** Over-detailed backgrounds compete with characters, pickups, and hazards; lower background contrast/detail density to protect readability.
- **Treating raw exports as ship-ready:** Unchecked alpha edges, unapplied transforms, wrong scale units, missing LODs, or undocumented licenses cause costly engine rework later.
