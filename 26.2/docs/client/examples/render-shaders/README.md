---
description: GLSL and image shader examples for the world renderer
icon: code
---

# World shader examples

These files work with `ctx.renderShader` inside `registerWorldRenderer`. See [World renderer](../../rendering-objects/world-renderer.md#rendershadertarget-source-option) for targets and arguments.

- [diamond_in_hand.lua](diamond_in_hand.lua) outlines a first-person diamond item in cyan.
- [diamond_outline.lua](diamond_outline.lua) outlines a dropped diamond item.
- [mob_health_outline.lua](mob_health_outline.lua) colors mob outlines from Lua health checks.
- [hand_outline.lua](hand_outline.lua) outlines the visible first-person arm.
- [hand_item_outline.lua](hand_item_outline.lua) outlines the combined arm and item silhouette without an inner seam.
- [fog.lua](fog.lua) computes fog in GLSL from scene depth.
- [world_shaders.lua](world_shaders.lua) assigns local image files to render targets.

