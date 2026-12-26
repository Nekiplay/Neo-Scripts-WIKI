---
description: GLSL and image shader examples for the world renderer
icon: code
---

# World shader examples

These files work with `ctx.renderShader` inside `registerWorldRenderer`. See [World renderer](../../rendering-objects/world-renderer.md#rendershadertarget-source-option-condition) for targets and arguments.

- [diamond_in_hand.lua](diamond_in_hand.lua) outlines a first-person diamond item in cyan.
- [diamond_outline.lua](diamond_outline.lua) outlines a dropped diamond item.
- [diamond_ore_outline.lua](diamond_ore_outline.lua) outlines both diamond ore variants through walls without internal seams.
- [diamond_ore_separate.lua](diamond_ore_separate.lua) outlines individual ore blocks including shared edges.
- [diamond_ore_aurora.lua](diamond_ore_aurora.lua) fills ore silhouettes with animated aurora ribbons.
- [mob_health_outline.lua](mob_health_outline.lua) colors mob outlines from Lua health checks.
- [conditional_held_outline.lua](conditional_held_outline.lua) filters a held outline using LuaItemStack and hand conditions.
- [hand_outline.lua](hand_outline.lua) outlines the visible first-person arm.
- [hand_item_outline.lua](hand_item_outline.lua) outlines the combined arm and item silhouette without an inner seam.
- [fog.lua](fog.lua) computes fog in GLSL from scene depth.
- [third_person_held.lua](third_person_held.lua) assigns a separate image to third-person held models, shields and held heads.
- [held_map.lua](held_map.lua) changes the map paper texture while preserving map contents.
- [world_shaders.lua](world_shaders.lua) assigns local image files to render targets.

