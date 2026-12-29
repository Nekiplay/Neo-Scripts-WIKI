---
description: 3D render functions
icon: earth-africa
---

# World renderer

## `renderModel(x, y, z, model, textures, scale, yaw, pitch, roll, throughWalls, shader)`

Use world coordinates or replace `x, y, z` with a single `vector3d`. A full cube spans `scale` blocks (default 1). Set `throughWalls` to true to ignore terrain depth (default false).

Pass a model ID such as `minecraft:block/oak_stairs`, a result of `block.getModel()` (uses its ID and blockstate rotations), a model from `stack.getModel()`, or a local JSON path. JSON models can use cuboid `elements` or generated item textures. With no elements, `layer0` and subsequent layers are extruded along their alpha contours. Animated strips use the first frame. Parent IDs resolve through active resource packs. Special item renderers, arbitrary entity models, item and block tint, UV lock and display transforms are unsupported.

All arguments after `model` are optional. Override texture slots by name with resource IDs or PNG paths. For `assets/mypack/textures/block/marble.png` in an active resource pack, set `side = "mypack:block/marble"` or `side = "mypack:textures/block/marble.png"`. Minecraft uses the highest priority pack for each ID. Pass `nil` to keep the model textures. Local paths are relative to the game directory and available to local client scripts only. Yaw, pitch and roll rotate around Y, X and Z in degrees about model point (8, 8, 8), defaulting to zero. A trailing shader string or request table applies to the combined mask. Shader sampler names in `shader.textures` are independent of model slots.

### Built-in armor with a shader

[render_player_armor.lua](https://github.com/Nekiplay/Neo-Scripts/blob/work/examples/client/render_player_armor.lua) uses Minecraft's player armor layers without a JSON file. Use `minecraft:player_armor` or `minecraft:player_slim_armor`. Both default to diamond. Override `armor` and `leggings` to change the two textures. The suit is about two blocks tall at scale 1, or twice the specified size in GUI pixels.

The last argument applies one shader to the combined silhouette. This example adds a cyan tint.

```lua
local tint = {source = [[
#version 330
uniform sampler2D InSampler;
in vec2 texCoord;
out vec4 fragColor;
void main() {
    fragColor = vec4(0.1, 0.9, 1.0, 0.3 * texture(InSampler, texCoord).a);
}
]]}
registerWorldRenderer(function(ctx)
    ctx.renderModel(0.5, 65, 0.5, "minecraft:player_armor", nil, 1, 35, 0, 0, false, tint)
end)
```

### Local JSON file

Save [diamond_armor.json](https://github.com/Nekiplay/Neo-Scripts/blob/work/examples/client/diamond_armor.json) in `config/neoscripts/scripts/`. The [complete example](https://github.com/Nekiplay/Neo-Scripts/blob/work/examples/client/render_model.lua) adds an outline shader to both views.

```lua
local armor = "config/neoscripts/scripts/diamond_armor.json"
local textures = {
    armor = "minecraft:entity/equipment/humanoid/diamond",
    leggings = "minecraft:entity/equipment/humanoid_leggings/diamond"
}
registerWorldRenderer(function(ctx)
    ctx.renderModel(0.5, 65, 0.5, armor, textures, 2.2, 35, 0, 0)
end)
```

Returns `true` on submission, `false, message` on a model or shader error, or `nil` without a drawing context or valid world position.

## Optional drawing shaders

All shape methods, including lines, paths, boxes, circles, spheres, cylinders, quads, hologram blocks and images, accept a final optional shader. For example, call `ctx.renderPolyline(points, 255, 255, 255, 255, 4, false, false, glow)`.

Pass GLSL, a shader path, a graphics stage table or a request with `source`. A request can include `condition(method)`, `prepass`, `textures` (up to eight named samplers), `params`, `color` and `radius`. The method name includes the `render` prefix. A false condition keeps the ordinary drawing. Setup failures return `false, message`. Text and item conditions still receive the text or stack.

Both passes use the `Shader2D` block with four vec4 fields (`rect`, `params`, `color`, `shape`). The first pass reads the drawing in `InSampler` and the frame before the effects in `SceneSampler`. With an optional `prepass`, the final shader reads its result in `InSampler` and the original drawing in `SceneSampler`. Both passes keep the original `DepthSampler`. Check the original alpha before interpreting depth.

The mask uses reverse-Z depth. Higher values are closer. With `throughWalls = true` the object still writes its own depth into a cleared mask. Otherwise terrain can occlude the drawing. The rectangle covers the framebuffer.

See `examples/client/movement_shader.lua` for a two-pass HUD line and a local movement trail.

## `renderFilled(box, red, green, blue, alpha, throughWalls, [shader])`

Draws a 3D filled block.

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
local creator = require("creator")
local box = creator.createBox(0, 0, 0, 1, 1, 1)
registerWorldRenderer(function(context)
	context.renderFilled(box, 255, 0, 0, 0, 170, true)
end)
```
<figure><img src="../../.gitbook/assets/изображение (3).png" alt=""><figcaption></figcaption></figure>

## `renderOutline(box, red, green, blue, alpha, lineWidth, throughWalls, [shader])`

Draws a 3D outlined block.

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
local creator = require("creator")
local box = creator.createBox(0, 0, 0, 1, 1, 1)
registerWorldRenderer(function(context)
    context.renderOutline(box, 255, 0, 0, 0, 170, true)
end)
```

<figure><img src="../../.gitbook/assets/изображение (4).png" alt=""><figcaption></figcaption></figure>

## `renderItemStack(x, y, z, item, scale, spinDegreesPerSecond, bob, yaw, pitch, roll, shader)`

The optional last argument accepts the [item shader request](2d-renderer.md#renderinventoryshadershader), GLSL, a file path or a stage table. The condition receives a stack copy. Returning false keeps the ordinary model. Shader setup errors return `false, message`.

`InSampler` is a full-screen silhouette of the submitted model, including its rotation and bob. Sample its alpha to limit the effect to the item. The mask ignores world occlusion. `SceneSampler` reads the scene before the item effects. The rectangle covers the framebuffer, radius is in pixels, and GUI options `under` and `margin` do not apply.

Using the `highlight` request from the 2D example in the same script:

```lua
registerWorldRenderer(function(ctx)
    ctx.renderItemStack(0.5, 65, 0.5, "minecraft:diamond", 1, 45, 0.08, nil, nil, nil, highlight)
end)
```


Draws an item with optional yaw, pitch and roll in degrees. Set spinDegreesPerSecond to 0 for a fixed orientation. Pass an item ID such as `"minecraft:diamond"` or an `ItemStack` / `LuaItemStack`. `scale` defaults to 1. Automatic spin defaults to 45 degrees per second, and `bob` defaults to 0.08 blocks. Set both to 0 to keep the item still.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderItemStack(pos, item, scale, spinDegreesPerSecond, bob, yaw, pitch, roll, shader)
```

- `yaw` rotates around the Y axis.
- `pitch` rotates around the X axis.
- `roll` rotates around the Z axis.

Omitted angles default to 0. Automatic spin is added to the chosen orientation. If you supply only some angles, the others default to zero.

```lua
registerWorldRenderer(function(ctx)
    ctx.renderItemStack(0.5, 65, 0.5, "minecraft:diamond", 1, 0, 0, 45, 20, 10)
end)
```

## `renderText(x, y, z, text, scale, red, green, blue, throughWalls, yaw, pitch, roll, shader)`

The optional `shader` accepts GLSL, a file path, a graphics stage table or a request with `source`, `condition(text)`, `textures`, `params`, `color` and `radius`. The condition receives the string. Returning false keeps the ordinary label. Setup errors return `false, message`.

`InSampler` contains the label on a transparent full-screen background. The mask follows the label's rotation and `throughWalls` setting. `SceneSampler` reads the scene before the batch of effects. The rectangle covers the framebuffer and radius is in pixels. To keep the billboard orientation, pass `nil` for all three angles.

Both passes expose `uniform sampler2D DepthSampler`. Read `.r` at a glyph pixel for its reverse-Z depth. Larger values are closer to the camera. Outside the glyphs the depth is zero with `throughWalls = true` and comes from the scene with `throughWalls = false`. Use the original mask alpha to identify glyph pixels.

The optional `prepass` field accepts a fragment shader, path or graphics stage table. It follows the same two-pass convention as `held_outline`.

| Pass | InSampler | SceneSampler |
| --- | --- | --- |
| Single pass or `prepass` | Original glyph mask | Scene before the effects |
| `source` after `prepass` | Prepass result | Original glyph mask |


```lua
registerWorldRenderer(function(ctx)
    ctx.renderText(0.5, 66, 0.5, "Neo World", 2, 255, 255, 255, false,
        nil, nil, nil, { source = "outline.glsl", color = {0, 1, 1, 1} })
end)
```

See `examples/client/text_shaders.lua` in Neo-Scripts for a self-contained shader.


Draws text with optional yaw, pitch and roll in degrees. `scale` defaults to 1. Pass RGB values from 0 to 255 for the text color. The default is white. `throughWalls` follows `blue` directly and defaults to `true`.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderText(pos, text, scale, red, green, blue, throughWalls, yaw, pitch, roll, shader)
```

- `yaw` rotates around the Y axis.
- `pitch` rotates around the X axis.
- `roll` rotates around the Z axis.

Omit all three angles to face the camera. Pass 0, 0, 0 to lock the orientation to the world. If you supply only some angles, the others default to zero.

```lua
registerWorldRenderer(function(ctx)
    ctx.renderText(0.5, 66, 0.5, "Diamond", 1, 90, 230, 255, false, 45, 0, 10)
end)
```

<figure><img src="../../.gitbook/assets/изображение (8).png" alt=""><figcaption></figcaption></figure>

## `renderLinesFromPoints(points, red, green, blue, alpha, lineWidth, throughWalls, [shader])`

Draws a 3D line.

**Parameters:**

* `object` (table (red, green, blue, points))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderLinesFromPoints(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (6).png" alt=""><figcaption></figcaption></figure>

## `renderLineFromCursor(x, y, z, red, green, blue, alpha, lineWidth, [shader])`

Draws a 3D line from cursor.

**Parameters:**

* `object` (table (x, y, z, line\_width, red, green, blue))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderLineFromCursor(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (7).png" alt=""><figcaption></figcaption></figure>

## `renderImage(path, x, y, z, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ, red, green, blue, alpha, throughWalls, yaw, pitch, roll, [shader])`

Draws a local image with optional yaw, pitch and roll in degrees. Pass the file `path` first, then the position and display `width` and `height`. `regionWidth` and `regionHeight` default to 1. All three offsets default to 0. The four RGBA channels each default to 255. `throughWalls` defaults to `true`.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderImage(path, pos, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ, red, green, blue, alpha, throughWalls, yaw, pitch, roll, shader)
```

- `yaw` rotates around the Y axis.
- `pitch` rotates around the X axis.
- `roll` rotates around the Z axis.

Omit all three angles to face the camera. Pass 0, 0, 0 to lock the orientation to the world. If you supply only some angles, the others default to zero.

```lua
registerWorldRenderer(function(ctx)
    ctx.renderImage("config/neoscripts/scripts/images/logo.png", 0.5, 67, 0.5, 1, 1,
        1, 1, 0, 0, 0, 255, 255, 255, 255, false, 45, 0, 10)
end)
```

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

## `renderBeaconBeam(x, y, z, red, green, blue, [shader])`

Draws a 3D beacon beam.

**Parameters:**

* `object` (table (x, y, z, red, green, blue))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
	context.renderBeaconBeam(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (10).png" alt=""><figcaption></figcaption></figure>

## `renderOutlineCircle(x, y, z, radius, segments, thickness, red, green, blue, alpha, throughWalls, [shader])`

Draws a 3D outlined circle.

**Parameters:**

* `object` (table (x, y, z, red, green, blue, alpha, radius, segments, through\_walls, line\_width))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderOutlineCircle(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (1) (1).png" alt=""><figcaption></figcaption></figure>

## `renderFilledCircle(x, y, z, radius, segments, red, green, blue, alpha, throughWalls, [shader])`

Draws a 3D outlined circle.

**Parameters:**

* `object` (table (x, y, z, red, green, blue, alpha, radius, segments, through\_walls))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderFilledCircle(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (2) (1).png" alt=""><figcaption></figcaption></figure>

## `renderCylinder(x, y, z, radius, height, segments, red, green, blue, alpha, throughWalls, [shader])`

Draws a 3D cylinder.

**Parameters:**

* `object` (table (x, y, z, red, green, blue, alpha, radius, height, segments, through\_walls))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderCylinder(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение (1).png" alt=""><figcaption></figcaption></figure>

## `renderSphere(x, y, z, radius, segments, rings, red, green, blue, alpha, throughWalls, [shader])`

Draws a 3D sphere.

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderSphere(args)
end)
```

<figure><img src="../../.gitbook/assets/изображение.png" alt=""><figcaption></figcaption></figure>

## `renderHologramBlock(x, y, z, id, alpha, [shader])`

Draws a 3D block.

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderHologramBlock(0, 160, 0, 1, 50)
end)
```

<figure><img src="../../.gitbook/assets/изображение (11).png" alt=""><figcaption></figcaption></figure>
## `renderShader(target, source, option, condition)`

Use `ctx.renderShader(target, {source = ...})` for every target. Sky and equipment
accept an image, GIF, GLSL text, shader file or stage table in the same field.
For example, swap `"shaders/sky.gif"` for `"shaders/sky.fsh"` or `{frag = fragment}`.

~~~lua
local player = require("player")
local sky = {source = "shaders/sky.gif", layout = "repeat", condition = player.isSneaking}
registerWorldRenderer(function(ctx)
    assert(ctx.renderShader("sky", sky))
end)
~~~

The optional `condition` receives no arguments for sky and world. Use `select` for
outline color callbacks. Put `blocks`, `radius`, `model` and `separate` next to `source` for
block masks. The positional syntax below remains available for existing scripts.

Applies a fragment shader or image texture from `registerWorldRenderer`. Each call requests an effect for the current rendered frame, so call it from the registered callback every frame. For each target, the last call in the frame wins. The method returns `true` when accepted, or `false, message` when loading fails.

The second argument is either GLSL source beginning with `#version 330`, or a path to a shader or image file. File paths are resolved relative to the game directory. Shader source is cached. When a file changes, its modification time triggers a reload. A screen shader uses `InSampler`. The `world` target also provides `DepthSampler` with Minecraft's reverse depth. GLSL compilation errors, the failing target, shader source and exception are written to the game console and `latest.log`; an unchanged broken shader is logged once.

### Multiple images

For six sky faces, pass all six paths in `source`. The client builds the cross
automatically at 256×256 per face. See [sky faces](../examples/render-shaders/sky_faces.lua).

~~~lua
local sky = {source = {
    left = "left.png", front = "front.png", right = "right.png",
    back = "back.png", up = "up.png", down = "down.png"
}}
registerWorldRenderer(function(ctx)
    assert(ctx.renderShader("sky", sky))
end)
~~~

For a custom graphics shader on sky, equipment, world or masks, use
`textures = {Aurora = "aurora.gif", Stars = "stars.png"}` alongside `source`.
Declare each name as a case-sensitive `uniform sampler2D` in GLSL. Up to eight
additional textures are supported. `InSampler` and `DepthSampler` are reserved.
Server scripts must include each file in the request and use bare filenames.
See [sky layers](../examples/render-shaders/sky_layers.lua).

### Short names and GLSL stages

For `world`, `screen` and `post`, use a zero-argument condition. It runs once per
call each frame. Returning false or nil skips this request before loading the shader
and still returns success. The condition can occupy the third or fourth argument.

~~~lua
local player = require("player")
registerWorldRenderer(function(ctx)
    assert(ctx.renderShader("world", "twilight.fsh", nil, player.isSneaking))
end)
~~~

See [server shader delivery](../../server/server.md#sending-shaders-and-gifs) for remote assets.

| Target | Aliases |
|---|---|
| `block_outline` | `block`, `blocks`, `bo` |
| `mob_outline` | `mob`, `mo` |
| `outline` | `item`, `item_outline`, `drop`, `io` |
| `hand_outline` | `hand`, `arm`, `ho` |
| `held_outline` | `held_item`, `held_o` |
| `hand_item_outline` | `hand_item`, `combined` |
| `world` | `screen`, `post` |
| `players`, `player_armor`, `horse_armor`, `third_person_held` | `player`, `armor`, `horse`, `third_held`, respectively |

For screen, mask, equipment and sky targets, pass a table of GLSL strings or file paths as the second argument.
Image targets accept image paths. The graphics pass uses a screen triangle with three vertices
identified by `gl_VertexID`. The original model geometry is unavailable in this pass.

```lua
ctx.renderShader("block", {vert = "shaders/ore.vsh", frag = "shaders/ore.fsh"},
    {blocks = {"minecraft:diamond_ore"}, radius = 64})
```

Graphics requires `fragment` (`frag`, `fs`, `fsh`, `pixel`). Optional stages include
`vertex` (`vert`, `vs`, `vsh`), `geometry` (`geom`, `gs`, `gsh`) and the pair
`tess_control` (`tesc`, `tcs`) and `tess_evaluation` (`tese`, `tes`).
Use matching vertex output and fragment input names and explicit varying locations.
Intermediate stages use only varyings and built-ins. Patches contain three vertices.
Tessellation requires OpenGL 4.0 or a Vulkan device supporting tessellation.
Vulkan geometry requires the geometry shader feature.

Use `compute` (`comp`, `cs`, `csh`) alone for a compute pass on OpenGL 4.3 or Vulkan.
Use 8×8×1 workgroups, a color sampler at binding 0 and a write-only rgba8 image at binding 1.
Guard against out-of-range invocations and write every output pixel.

### Screen shader targets

| Target | What the selection callback receives |
| --- | --- |
| `world` | Full world color and depth. Runs before first-person hands and the HUD. |
| `outline` | A `LuaItemStack` for each dropped item render state in the frame. |
| `block_outline` | One mask for placed blocks, visible through walls by default. The optional condition receives `LuaBlockState, LuaBlockPos`. |
| `mob_outline` | A `LuaEntity` for each visible mob in the frame. Players and armor stands are skipped. |
| `held_outline` | First-person hand slots. The callback receives `LuaItemStack, "main"|"off"`. |
| `hand_outline` | Redraws the visible first-person arm and sleeve into an alpha mask. |
| `hand_item_outline` | Combines captured arms and standard first-person item models into one alpha mask. |

For `outline`, `mob_outline` and `held_outline`, the third argument is a Lua selection function. Return `nil` or `false` to skip, `true` for white, or an integer `0xRRGGBB` to put a marker color into the silhouette. The selection function can return a second value, a thickness from `0.0` to `1.0`. It is stored in the mask alpha channel so GLSL can vary the outline width for each object. With one return value, alpha remains fully enabled as before.

On 26.2 and 26.3, `held_outline` accepts an optional `prepass` in the request table. Both `prepass` and `source` must then be fragment shader strings or file paths.

```lua
ctx.renderShader("held_outline", {
    prepass = horizontal,
    source = vertical,
    select = selectAnyItem,
})
```

The first pass reads the selected item mask from `InSampler`. The second reads the first pass's full-resolution RGBA8 output from `InSampler` and the original mask from `SceneSampler`. Named textures apply to the second pass only. The name `SceneSampler` is reserved when using a prepass. Without a prepass, `InSampler` still holds the original mask.

See [hand_items_outline.lua](../examples/render-shaders/hand_items_outline.lua) for a circular outline with a width set in Lua. Its signed horizontal offset fits in one byte, so this example supports widths above zero through 127 pixels.

The optional fourth argument is an additional condition. It returns `true` to apply the shader. For an entity target, it receives the `LuaEntity`. For `players` and `mobs`, it is evaluated separately for each visible entity. For outline targets, it receives the same `LuaItemStack` or `LuaEntity` as the selection function; `held_outline` also passes the hand name (`"main"` or `"off"`).

The selection function for `mob_outline` can read `mob.health` and `mob.max_health`. If multiple scripts request the same outline target during a frame, the last submitted mask color for an entity and the last submitted GLSL program are used. Outline targets currently include dropped item entities and living mobs.

### Outline depth

Set `depth = "visible"` to hide the parts of a mask behind opaque terrain while
keeping them visible through translucent glass. The test runs before GLSL
samples the mask, so existing outline shaders work unchanged. The depth buffer
includes opaque and cutout terrain. Transparent holes in cutout textures pass
the test, but opaque glass borders can still hide pixels. Other translucent
terrain also lets the outline through.

~~~lua
local mode = "visible"
local function depth() return mode end
registerWorldRenderer(function(ctx)
    assert(ctx.renderShader("mob_outline", {
        source = fragment, depth = depth, select = function(mob) return 0xFF9955 end
    }))
    assert(ctx.renderShader("outline", {
        source = fragment, depth = depth, select = function(stack) return 0x55DDFF end
    }))
end)
~~~

Use a constant or a no-argument Lua function evaluated once per request.
The function returns the mode for the current frame. The mask for mobs and
dropped items uses the last request that selected at least one entity.
Blocks have their own mode, also accepted in the positional block selection table.
Other shader targets reject this option.

| Lua value | Mask fragment passes when |
|---|---|
| omitted, `false`, `"always"` | Always, including behind walls |
| `true`, `"visible"`, `"gequal"` | At or in front of opaque terrain |
| `"greater"` | In front of terrain |
| `"equal"`, `"notequal"` | Depth matches or differs, respectively |
| `"less"`, `"lequal"` | Behind terrain, or behind and including equal depth, respectively |
| `"never"` | Never |

Minecraft uses reverse Z, so closer fragments have larger depth values.
[Complete example with GLSL, mobs, drops and blocks](../examples/render-shaders/outline_depth.lua)

### Placed blocks

Use `ctx.renderShader("block_outline", fragment, {blocks = {"minecraft:diamond_ore", "minecraft:deepslate_diamond_ore"}, radius = 24})`.
The radius is a positive integer measured from the camera block and defaults to 16. The search
uses loaded chunks within the effective render distance plus three chunks and skips sections outside the view.
The optional fourth argument `condition(state, pos)` receives a LuaBlockState and LuaBlockPos
for every listed block within the radius. Return `true` to include it or `false` / `nil` to skip it.
Set `filterByHeight = true` in the ore example to filter by `state.identifier` and `pos.y`.
Both call styles accept `model` to choose the outline geometry.

- `"resource"` (default, also `true`) uses the active model and texture cutouts. On Fabric this includes position-dependent replacements such as Catharsis. If no replacement applies, the baked block model is used.
- `"vanilla"` draws the original dragon egg even with a replacement pack. Other blocks use base baked parts, which may still include ordinary resource pack changes.
- `"cube"` (also `false`) always draws a 1×1×1 cube.

Blocks without model quads fall back to a cube. Separate block entity renderers are excluded.

```lua
ctx.renderShader("block_outline", {
    source = fragment,
    blocks = { "minecraft:dragon_egg" },
    model = "resource"
})
```

InSampler alpha is 1 inside the union
and 0 outside. Shapes that overlap on screen merge even at different depths.
See [diamond_ore_outline.lua](../examples/render-shaders/diamond_ore_outline.lua) for the full shader.

Set `separate = true` to assign a distinct RGB label to each block for the current frame.
Compare adjacent RGB values in GLSL to detect shared edges. A fully occluded block behind
another selected block has no pixels in the mask. Run one block shader at a time.

### Image targets

For image targets, the second argument is an image file path. PNG, JPEG, GIF and other formats supported by Java ImageIO are accepted. Animated GIFs are played in a loop. The per-file decoded frame budget is capped at 67,108,864 total pixels.

- `hands` replaces first-person arm and sleeve skin textures.
- `players` and `mobs` replace the base skin texture for living models.
- `player_armor` replaces equipped player armor, including leggings.
- `horse_armor` replaces horse body armor independently of the saddle.
- `saddle` replaces saddles on horses and other mounts.
- Passing a living entity applies its individual model texture and takes priority over a group target.
- `items` replaces ordinary item model textures outside the GUI. `held` applies to first-person held models, including shields and special head models. `third_person_held` applies to those models in third-person contexts and is an independent target. `ground` applies to dropped models.
- `map` replaces the paper plane of a held map. Map pixels and decorations remain visible above the replacement image.
- `sky` draws a skybox. Its optional third argument accepts `"auto"`, `"repeat"` or `"cross"`. A cross image uses a 4 by 3 horizontal cube net.

### Examples

These examples are also available as Lua files in [render-shaders](../examples/render-shaders/README.md).

A cyan diamond outline reads each dropped stack in Lua and places a marker color into the silhouette:

```lua
local fragment = [[#version 330
uniform sampler2D InSampler;
in vec2 texCoord;
out vec4 fragColor;
void main() {
    vec2 px = 1.0 / vec2(textureSize(InSampler, 0));
    vec4 center = texture(InSampler, texCoord);
    vec4 nearest = vec4(0.0);
    for (int y = -2; y <= 2; ++y) {
        for (int x = -2; x <= 2; ++x) {
            if (x*x + y*y > 4) continue;
            vec4 s = texture(InSampler, texCoord + vec2(x,y) * px);
            if (s.a > 0.0) nearest = distance(s.rgb, vec3(1,0,1)) < .01
                ? vec4(.26,.85,1,1) : nearest;
        }
    }
    fragColor = nearest * (1.0 - center.a);
}
]]
registerWorldRenderer(function(ctx)
    local ok, err = ctx.renderShader("outline", fragment, function(stack)
        if stack.identifier == "minecraft:diamond" then return 0xFF00FF end
    end)
    if not ok then error(err) end
end)
```

The [mob_health_outline.lua](../examples/render-shaders/mob_health_outline.lua) example uses red below 5 HP, yellow at or below half health, and green above half. Its selector returns color and thickness; the GLSL reads thickness from the mask alpha channel:

```lua
local function healthColor(mob)
    if mob.health < 5 then return 0xFF3030, 1.0 end
    if mob.health <= mob.max_health * 0.5 then return 0xFFD52A, 0.75 end
    return 0x38EB65, 0.45
end
```

The targets `player_armor`, `horse_armor`, `saddle` and `sky` accept an image path,
inline GLSL starting with `#version`, a .frag, .fsh or .glsl file, or a graphics
stage table such as `{frag = fragment}`. The fragment shader reads the original
equipment layer or End sky texture through `InSampler`. Preserve the sampled alpha
for cutouts. Equipment output is 512×256. Sky shaders use 512×512 per repeated
face by default or a 1024×768 cube net with `"cross"`.
See [armor stars](../examples/render-shaders/armor_stars.lua) and
[sky stars](../examples/render-shaders/sky_stars.lua).

Use `ctx.renderShader("player_armor", path, "auto", condition)` to filter equipment.
The optional fourth argument receives a copied `LuaItemStack` and its wearer as a `LuaEntity`.
Return true to replace the base texture for that piece. Trims and enchantment glint keep their own passes.
See [equipment_shaders.lua](../examples/render-shaders/equipment_shaders.lua) for all three targets.

The [third_person_held.lua](../examples/render-shaders/third_person_held.lua) and [held_map.lua](../examples/render-shaders/held_map.lua) examples show the separate third-person texture and held-map texture.

The example files include the fragment shader source for the mob outline, a fog effect that reads depth, a red hand outline, a cyan diamond outline and a combined hand/item outline without an interior seam.

## Draw-list geometry

Call these methods with a dot inside `registerWorldRenderer`. Positions and radii use world coordinates in blocks. Line width uses screen pixels. Each call draws for the current frame and returns `true` on submission or `nil` for rejected geometry or a missing renderer.

The examples below use the following points. Move them to a visible location and insert the example calls inside the callback.

```lua
registerWorldRenderer(function(ctx)
    local a = {x = 0, y = 65, z = 0}
    local b = {x = 0, y = 67, z = 0}
    local c = {x = 2, y = 67, z = 0}
    local d = {x = 2, y = 65, z = 0}
    ctx.renderLine(a, c, 80, 190, 255, 255, 4, false)
end)
```

### WorldDrawPoint

`WorldDrawPoint` is the name the Lua editor uses for a position in the world, measured in blocks. You can pass any of these values directly as `p1`, `p2`, another vertex, or `center`.

| Form | Example |
| --- | --- |
| A `vector3d` | `creator.createVector3d(10, 65, 20)` |
| A table with named coordinates | `{x = 10, y = 65, z = 20}` |
| An array in X, Y, Z order | `{10, 65, 20}` |

Each point needs all three coordinates. `ScreenDrawPoint` belongs to the 2D renderer and uses GUI pixels. For individual world points, you can also pass three consecutive numbers. For `renderPolyline` and `renderConvexPolyFilled`, pass one array of points.

```lua
local creator = require("creator")
local a = creator.createVector3d(10, 65, 20)
local b = {x = 12, y = 65, z = 20}
local c = {12, 67, 20}

registerWorldRenderer(function(ctx)
    ctx.renderLine(a, b, 90, 190, 255, 255, 3, false)
    ctx.renderPolyline({a, c, b}, 255, 180, 90, 255, 2, false, false)
end)
```

The original `renderQuad` and `renderLinesFromPoints` read vectors or tables with named fields. Use `{x = 10, y = 65, z = 20}` for those methods.

Arguments after the geometry are optional. To keep a default in the middle of a call, pass `nil` in that position. Color channels are integers from 0 to 255. Alpha 0 is transparent and 255 is opaque. Set `throughWalls` to `false` to let solid blocks hide the shape.

### `renderLine`

Draws one straight segment from `p1` to `p2`.

```lua
ctx.renderLine(p1, p2, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderLine(x1, y1, z1, x2, y2, z2, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderLine(0, 65, 0, 2, 67, 0, 80, 190, 255, 255, 4, false)
```

### `renderPolyline`

Connects consecutive entries in `points`, an ordered array of 2 to 1024 points.

```lua
ctx.renderPolyline(points, red, green, blue, alpha, lineWidth, throughWalls, closed, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.
- `closed` defaults to `false`. Set it to `true` to connect the last point to the first.

```lua
ctx.renderPolyline({a, b, c, d}, 80, 190, 255, 255, 4, false, true)
```

### `renderTriangle`

Connects the three vertices and closes the last edge back to `p1`.

```lua
ctx.renderTriangle(p1, p2, p3, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderTriangle(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderTriangle(a, b, c, 80, 190, 255, 255, 4, false)
```

### `renderTriangleFilled`

Fills the face defined by the three vertices. Use three distinct points that do not lie on one line.

```lua
ctx.renderTriangleFilled(p1, p2, p3, red, green, blue, alpha, throughWalls, shader)
ctx.renderTriangleFilled(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderTriangleFilled(a, b, c, 80, 190, 255, 160, false)
```

### `renderQuad`

Fills a quadrilateral. Supply `points` as one array of four `vector3d` values or tables with named `x`, `y`, `z` fields, in perimeter order. Only the first four entries are used. Indexed triples are unsupported here. Pass alpha explicitly to make the face visible.

```lua
ctx.renderQuad(points, red, green, blue, alpha, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 0.
- `throughWalls` defaults to `false`.

```lua
ctx.renderQuad({a, b, c, d}, 80, 190, 255, 160, false)
```

### `renderOutlineQuad`

Draws the four edges in perimeter order, including the edge from `p4` to `p1`.

```lua
ctx.renderOutlineQuad(p1, p2, p3, p4, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderOutlineQuad(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderOutlineQuad(a, b, c, d, 80, 190, 255, 255, 4, false)
```

### `renderQuadFilled`

Fills a quadrilateral using four separate vertices. Provide coplanar points in perimeter order to avoid crossing edges.

```lua
ctx.renderQuadFilled(p1, p2, p3, p4, red, green, blue, alpha, throughWalls, shader)
ctx.renderQuadFilled(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderQuadFilled(a, b, c, d, 80, 190, 255, 160, false)
```

### `renderConvexPolyFilled`

Fills a convex polygon. Pass `points` as an array of 3 to 1024 coplanar vertices in perimeter order. The renderer closes the shape automatically.

```lua
ctx.renderConvexPolyFilled(points, red, green, blue, alpha, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderConvexPolyFilled({a, b, c, d}, 80, 190, 255, 160, false)
```

### `renderBezierQuadratic`

Draws a quadratic Bézier curve from `p1` to `p3`. The control point `p2` pulls the curve toward it. The curve uses 32 segments.

```lua
ctx.renderBezierQuadratic(p1, p2, p3, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderBezierQuadratic(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderBezierQuadratic(a, b, d, 80, 190, 255, 255, 4, false)
```

### `renderBezierCubic`

Draws a cubic Bézier curve from `p1` to `p4` in 32 segments. `p2` controls the starting direction and `p3` controls the approach to the endpoint.

```lua
ctx.renderBezierCubic(p1, p2, p3, p4, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderBezierCubic(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderBezierCubic(a, b, c, d, 80, 190, 255, 255, 4, false)
```

### `renderEllipse`

Outlines an ellipse around `center` using 64 segments. `radiusX` and `radiusY` are positive radii along its local axes.

```lua
ctx.renderEllipse(center, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderEllipse(x, y, z, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `yaw`, `pitch`, `roll` rotate the shape around Y, X and Z in degrees. Each defaults to 0. The shape starts in the XY plane. Use `0, 90, 0` for a horizontal shape.
- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderEllipse(1, 65, 1, 1.5, 0.75, 0, 90, 0, 80, 190, 255, 255, 4, false)
```

### `renderEllipseFilled`

Fills an ellipse around `center` using 64 segments. `radiusX` and `radiusY` are positive radii along its local axes.

```lua
ctx.renderEllipseFilled(center, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, throughWalls, shader)
ctx.renderEllipseFilled(x, y, z, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, throughWalls, shader)
```

- `yaw`, `pitch`, `roll` rotate the shape around Y, X and Z in degrees. Each defaults to 0. The shape starts in the XY plane. Use `0, 90, 0` for a horizontal shape.
- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderEllipseFilled(1, 65, 1, 1.5, 0.75, 0, 90, 0, 80, 190, 255, 160, false)
```

### `renderNgon`

Outlines a regular polygon around `center`. `radius` is the positive distance to each vertex. `sides` is an integer clamped to 3–512.

```lua
ctx.renderNgon(center, radius, sides, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls, shader)
ctx.renderNgon(x, y, z, radius, sides, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls, shader)
```

- `yaw`, `pitch`, `roll` rotate the shape around Y, X and Z in degrees. Each defaults to 0. The shape starts in the XY plane. Use `0, 90, 0` for a horizontal shape.
- `red`, `green`, `blue`, `alpha` each default to 255.
- `lineWidth` defaults to 1 pixel and is clamped to 1–256 pixels.
- `throughWalls` defaults to `true`.

```lua
ctx.renderNgon(1, 65, 1, 1.5, 6, 0, 90, 0, 80, 190, 255, 255, 4, false)
```

### `renderNgonFilled`

Fills a regular polygon around `center`. `radius` is the positive distance to each vertex. `sides` is an integer clamped to 3–512.

```lua
ctx.renderNgonFilled(center, radius, sides, yaw, pitch, roll, red, green, blue, alpha, throughWalls, shader)
ctx.renderNgonFilled(x, y, z, radius, sides, yaw, pitch, roll, red, green, blue, alpha, throughWalls, shader)
```

- `yaw`, `pitch`, `roll` rotate the shape around Y, X and Z in degrees. Each defaults to 0. The shape starts in the XY plane. Use `0, 90, 0` for a horizontal shape.
- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderNgonFilled(1, 65, 1, 1.5, 6, 0, 90, 0, 80, 190, 255, 160, false)
```
