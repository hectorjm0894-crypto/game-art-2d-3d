# 2D and 3D Asset Specs and GitHub References

## GitHub Reference Index

- `gamedev-skills/awesome-gamedev-agent-skills` (`skills/disciplines/create-game-assets/SKILL.md`): Emphasizes locking technical parameters, approving a hero asset before batching, maintaining asset manifests, and tracking provenance/licenses.
- `krishnakanthb13/antigravity-awesome-skills` (`skills/game-development/game-art/SKILL.md`): Summarizes art style trade-offs, 2D vs. 3D production stages, color/value hierarchy, animation frame-count ranges, scale rules, and naming conventions.
- `MingfengHong/pixel-art-studio`: Demonstrates structured pixel art workflows for characters, tilesets, UI panels, contact sheets, and sprite atlases.
- `lambdaclass/curse_of_mirra_assets` and `csevier/awesome-open-assets`: Illustrate open-source 3D character/animation asset organization and open licensing references.

## Quick Technical Checklist

### 2D Assets

- Confirm native resolution or pixels-per-unit before drawing.
- Keep alpha edges clean (no unwanted semi-transparent halos on pixel art).
- Verify pivot/anchor placement across all frames in an animation set.
- Pack sprites into atlases/sheets within texture size limits for the target platform.

### 3D Assets

- Freeze/apply scale and rotation and place origins cleanly before export.
- Check UV layout, seam placement, and texel density consistency across shared materials.
- Confirm PBR map channels and color spaces (sRGB for color maps; linear for data maps like roughness/normal/AO).
- Validate polygon counts, LODs, skeletal deformation, and `glTF`/`glb` or `FBX` import behavior in the target engine.
