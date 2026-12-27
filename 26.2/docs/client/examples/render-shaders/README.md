---
description: GLSL and image shader examples for the world renderer
icon: code
---

# World shader examples

- [block_stages.lua](block_stages.lua) demonstrates vertex, fragment, geometry and tessellation stages on an ore mask.
- [screen_compute.lua](screen_compute.lua) applies a two-tone compute effect to the world.

These files work with `ctx.renderShader` inside `registerWorldRenderer`. See [World renderer](../../rendering-objects/world-renderer.md#rendershadertarget-source-option-condition) for targets and arguments.

- [diamond_in_hand.lua](diamond_in_hand.lua) outlines a first-person diamond item in cyan.
- [outline_depth.lua](outline_depth.lua) tests mob, dropped item and ore outlines against opaque terrain.
- [skin_relief.lua](skin_relief.lua) extrudes the outer player skin layer using neighbor alpha and brightness.
- [diamond_3d.lua](diamond_3d.lua) builds a textured 3D diamond in both hands and on the ground, preserving the inventory icon.
- [diamond_ore_3d.lua](diamond_ore_3d.lua) raises turquoise crystals on all six faces of both diamond ore variants. Adjust `heightScale` to change the relief.
- [diamond_outline.lua](diamond_outline.lua) outlines a dropped diamond item.
- [diamond_ore_outline.lua](diamond_ore_outline.lua) outlines both diamond ore variants through walls without internal seams.
- [diamond_ore_separate.lua](diamond_ore_separate.lua) outlines individual ore blocks including shared edges.
- [diamond_ore_aurora.lua](diamond_ore_aurora.lua) fills ore silhouettes with animated aurora ribbons.
- [mob_health_outline.lua](mob_health_outline.lua) colors mob outlines from Lua health checks.
- [conditional_held_outline.lua](conditional_held_outline.lua) filters a held outline using LuaItemStack and hand conditions.
- [hand_items_outline.lua](hand_items_outline.lua) draws a two-pass outline with adjustable width and rarity colors.
- [hand_outline.lua](hand_outline.lua) outlines the visible first-person arm.
- [hand_item_outline.lua](hand_item_outline.lua) outlines the combined arm and item silhouette without an inner seam.
- [fog.lua](fog.lua) computes fog in GLSL from scene depth.
- [third_person_held.lua](third_person_held.lua) assigns a separate image to third-person held models, shields and held heads.
- [held_map.lua](held_map.lua) changes the map paper texture while preserving map contents.
- [world_shaders.lua](world_shaders.lua) assigns local image files to render targets.
- [equipment_shaders.lua](equipment_shaders.lua) assigns independent images to player armor, horse armor and saddles.
- [armor_stars.lua](armor_stars.lua) adds animated procedural stars over diamond player armor with a GLSL fragment shader.
- [sky_stars.lua](sky_stars.lua) draws stars across a 4×3 skybox using a fragment shader.
- [sky_faces.lua](sky_faces.lua) builds a skybox from six individual images.
- [sky_layers.lua](sky_layers.lua) blends an animated GIF and transparent PNG using two named samplers.

## Textured relief models

Call `require("textures").relief(kind, id, callback)` once when a script starts.
Use `"item"` for simple sprite items and `"block"` for cubes with a matching texture on every face.
The callback receives `(x, y, r, g, b, a)` for each nontransparent cell of a 16×16 grid.
Coordinates start at the top left and color channels range from 0 to 255.
Return a height from 0 to 8 in sixteenths of a block. For items this sets half the thickness.
Return zero, false or nil to skip the cell.

The client reloads resources when the model is installed or removed. Block changes apply
to every use of that model, including block items. Collision shapes stay unchanged.
For HD or animated textures, heights use cell centers from the first frame.
Restart the script after changing resource packs to sample the new texture.

