---
icon: browser
---

# 2D renderer

## `renderModel(x, y, model, textures, size, yaw, pitch, roll, shader)`

Use GUI coordinates for the center of the orthographic projection. A full cube spans `size` GUI pixels before rotation (default 32). Faces are sorted by center depth, so intersecting elements can overlap incorrectly.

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
register2DRenderer(function(ctx)
    ctx.renderModel(44, 62, "minecraft:player_armor", nil, 52, -30, 12, 0, tint)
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
register2DRenderer(function(ctx)
    ctx.renderModel(44, 62, armor, textures, 104, -30, 12, 0)
end)
```

Returns `true` on submission, `false, message` on a model or shader error, or `nil` without a drawing context.

## Optional drawing shaders

All shape methods, including lines, paths, rectangles, polygons, arcs, circles and images, accept a final optional shader. For example, call `ctx.renderLine(12, 14, 64, 14, 255, 255, 255, 255, 2, glow)`.

Pass GLSL, a shader path, a graphics stage table or a request with `source`. A request can include `condition(method)`, `prepass`, `textures` (up to eight named samplers), `params`, `color` and `radius`. The method name includes the `render` prefix. A false condition keeps the ordinary drawing. Setup failures return `false, message`. Text and item conditions still receive the text or stack.

Both passes use the `Shader2D` block with four vec4 fields (`rect`, `params`, `color`, `shape`). The first pass reads the drawing in `InSampler` and the frame before the effects in `SceneSampler`. With an optional `prepass`, the final shader reads its result in `InSampler` and the original drawing in `SceneSampler`. Both passes keep the original `DepthSampler`. Check the original alpha before interpreting depth.

The GUI mask has flat depth at the GUI layer, including atlas icons. It cannot provide the underlying 3D model depth. The rectangle follows the transformed drawing in framebuffer pixels. Use `margin` for space around the drawing (default 32 GUI units) and `under = true` for the pass before the GUI.

See `examples/client/movement_shader.lua` for a two-pass HUD line and a local movement trail.

## `renderShader(source, [options])`

Use `context.renderShader(source, x, y, width, height, [options])` for a rectangle.
Call it each frame in `register2DRenderer`. Both forms return `true` when queued or skipped by a condition, or `false, message` on a request or shader loading error.

The full-screen form processes the whole frame. The rectangle form uses the same top-left GUI coordinates as `renderRect` and requires positive dimensions. By default shaders run after the Minecraft GUI and before ImGui. Set `under = true` to draw before the Minecraft GUI. Calls within each phase run in order. Both `InSampler` and `SceneSampler` read the frame immediately before that pass, including earlier effects. The output blends over that frame using its alpha.

Pass GLSL, a file path, or a shader stage table such as `{ fragment = glsl }`. Compute passes are full-screen only. You can also put the source and options in one table, for example `context.renderShader({ source = glsl, under = true })`.

* `condition` is a function returning a boolean. It can also replace the options table.
* `textures` maps up to eight custom sampler names to image paths.
* `params` and `color` take four numbers as arrays or named fields (`x,y,z,w` and `r,g,b,a`). Defaults are all zeros and all ones respectively.
* For rectangles, `margin` expands the scissor area by 32 GUI units by default. Set it to zero for a tight clip. `radius` defaults to zero. The fragment shader implements rounding using the supplied radius.

The `Shader2D` block contains four vec4 values in order. The first holds the bottom-left position and size in framebuffer pixels. The last holds the radius in pixels in its first component.

```lua
local panel = [[
#version 330
layout(std140) uniform Shader2D {
    vec4 rect;
    vec4 params;
    vec4 color;
    vec4 shape;
};
out vec4 fragColor;
void main() {
    vec2 halfSize = rect.zw * 0.5;
    float r = min(shape.x, min(halfSize.x, halfSize.y));
    vec2 q = abs(gl_FragCoord.xy - rect.xy - halfSize) - halfSize + r;
    float d = length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    fragColor = vec4(color.rgb, color.a * (1.0 - smoothstep(-1.0, 0.0, d)));
}
]]

register2DRenderer(function(context)
    context.renderShader(panel, 12, 12, 120, 32, {
        radius = 8, margin = 0, color = {0.15, 0.4, 0.9, 0.8}
    })
end)
```

## `getWindowScale()`

Return minecraft window scale.

**Returns:**

* (table) (width,  height)

**Example Usage:**

```lua
-- Example code showing how to use the function
register2DRenderer(function(context)
   local size = context.getWindowScale()
    local width = size.width
    local height = size.height
end)
```

## getTextWidth(text)

Returns the rendered width of a string in GUI-scaled pixels.

## renderText(x, y, text, red, green, blue, alpha, shadow, scale, shader)

Draws text at GUI-scaled screen coordinates. Color channels are 0–255. shadow defaults to true and scale defaults to 1.

The optional last argument accepts GLSL, a path, a graphics stage table, or a request with `source`, `condition(text)`, `textures`, `params`, `color`, `radius`, `margin` and `under`. Returning false from the condition skips the shader and keeps the text. Setup errors return `false, message`.

`InSampler` contains the glyphs and optional shadow on transparent pixels. Use its alpha to outline the letters. `SceneSampler` reads the frame before the batch of effects. The first vector in `Shader2D` holds the text rectangle in framebuffer pixels. The effect runs after the GUI by default. Set `under = true` to draw it before the GUI.

```lua
register2DRenderer(function(ctx)
    ctx.renderText(12, 12, "Neo HUD", 255, 255, 255, 255, false, 2, {
        source = "outline.glsl",
        condition = function(text) return text:sub(1, 3) == "Neo" end
    })
end)
```

See `examples/client/text_shaders.lua` in Neo-Scripts for a self-contained shader.

## renderImage(path, x, y, width, height, u, v, regionWidth, regionHeight, [shader])

Draws an image from a local file path. The source region arguments u, v, regionWidth, and regionHeight are optional. Region dimensions default to the image width and height.

## renderRect(x, y, width, height, red, green, blue, alpha, [shader])

Draws a filled rectangle. Color channels are 0–255 and alpha supports transparency.

## renderLine(x1, y1, x2, y2, red, green, blue, alpha, thickness, [shader])

Draws a line between two screen points. thickness defaults to 1.

## `renderPolygon({points = {{x=..., y=...}, ...}, red=..., green=..., blue=..., alpha=...}, [shader])`

Draws a filled polygon. This method takes one options table. Its points field is an array of point tables with x and y fields. At least three points are required.

## renderTooltip(x, y, content, style)

Pass an item stack to preserve Minecraft tooltip colors, enchantments and lore, or a list of strings to draw your own lines. The optional style accepts ARGB colors and a maximum text width in GUI pixels. The tooltip wraps and stays within the screen. Excess rows end in an ellipsis. Returns true if drawn.

```lua
register2DRenderer(function(r)
    r.renderTooltip(40, 60, {"Backpack", "27 slots"}, {
        accent = 0xFF60EBD0, background = 0xFF101929, border = 0xFF486582, maxWidth = 220
    })
end)
```

### Drawing your own tooltip

The default tooltip shows an item preview when passed a stack. Set `showItem = false` to omit it. Set `style.draw` to replace the entire layout. The callback draws on a new GUI layer. It controls positioning, background, preview, text and clipping.

The callback receives the original anchor `x` and `y`, recommended `lineHeight` and wrapped `lines`. Each row has plain `text`, pixel `width` and a 1-based `sourceIndex` for the original line. Call `row.draw(x, y, shadow)` inside the callback to preserve formatting. You may instead draw your own text or skip any row.

```lua
-- Load this client script and put an item in hotbar slot 1.
-- The card in the upper left is drawn entirely by the callback.
local inventory = require("player").inventory
register2DRenderer(function(r)
    local stack = inventory.getStack(0)
    if not stack then return end
    r.renderTooltip(10, 10, stack, {
        maxWidth = 144,
        draw = function(t)
            local x, y = t.x, t.y
            local n = math.min(#t.lines, 5)
            local h = math.max(44, 14 + n*t.lineHeight)
            r.renderRect(x, y, 196, h, 12, 21, 37, 245)
            r.renderRect(x, y, 2, h, 90, 237, 199, 255)
            r.renderItemStack(x+7, y+6, stack, 2, nil, false)
            for i=1,n do
                t.lines[i].draw(x+44, y+7+(i-1)*t.lineHeight, i == 1)
            end
        end
    })
end)
```

See [Aurora](../examples/aurora_inventory.lua) for a rotating preview using `stack.models` and `renderModel`, with `renderItemStack` as a fallback.

## renderItemStack(x, y, itemStack, scale, owner, decorations, shader)

Draws an ItemStack or LuaItemStack at screen coordinates. scale defaults to 1. owner is an optional living entity and decorations defaults to false.

## renderInventoryShader(shader)

Call this each frame to target active, nonempty slots in the open inventory or container. The condition receives a stack copy and the zero-based menu slot index. The carried stack uses index `-1`. The HUD hotbar (indices 0–8) and offhand (40) also receive the shader while a container is open. The condition runs separately for each displayed copy. The effect follows the pickup animation. Stack count labels, their shadows and standard Minecraft tooltip rectangles hide the item effect, including its margin. For a manually drawn icon, pass the same shader as the last argument to `renderItemStack`. Its condition receives only the stack. A false result skips the effect and keeps the normal item.

Pass GLSL, a path, a stage table, or a request with `source` and the same options as a rectangle shader. Both calls return `false, message` on shader setup errors. `InSampler` contains the icon from the GUI atlas on a transparent background, excluding counts and durability bars. Oversized icons rendered outside that atlas are skipped. `SceneSampler` contains the frame before the batch of item effects. `under = true` runs before the GUI, so opaque panels can cover the effect.

```lua
local highlight = {
    source = [[
        #version 330
        uniform sampler2D InSampler;
        layout(std140) uniform Shader2D { vec4 rect; vec4 params; vec4 color; vec4 shape; };
        in vec2 texCoord;
        out vec4 fragColor;
        void main() {
            float a = texture(InSampler, texCoord).a;
            fragColor = vec4(color.rgb, color.a * a);
        }
    ]],
    color = {0.1, 0.9, 1, 0.45},
    condition = function(stack, slot)
        return stack.identifier == "minecraft:diamond"
    end
}

register2DRenderer(function(ctx)
    ctx.renderInventoryShader(highlight)
    -- For an existing stack, draw a separate icon at twice the normal size.
    -- ctx.renderItemStack(12, 12, stack, 2, nil, false, highlight)
end)
```

## Mouse and screen properties

The 2D renderer context exposes live properties in GUI-scaled coordinates.

| Property | Type | Description |
| --- | --- | --- |
| `mouseX`, `mouseY` | number | Mouse position |
| `leftMouseDown`, `rightMouseDown` | boolean | Current mouse-button state |
| `screenWidth`, `screenHeight` | number | Scaled screen size |

## Shapes, rings, and arcs

Use these calls inside `register2DRenderer`. Coordinates and radii use GUI-scaled pixels. The origin is at the top left. X increases to the right and Y increases downward.

Arc angles use **radians**. Zero points right, and positive angles run clockwise. Use `math.rad(degrees)` to convert degrees. The renderer draws nothing when the end angle is less than or equal to the start angle. For an arc crossing zero, use increasing angles such as 315° to 405°.

```lua
register2DRenderer(function(ctx)
    local x, y = math.floor(ctx.screenWidth / 2), math.floor(ctx.screenHeight / 2)
    for i = 0, 7 do
        local start = i * math.pi / 4 - math.pi / 2
        local finish = start + math.pi / 4
        ctx.renderArc(x, y, 80, 36, start + 0.02, finish - 0.02, 30, 65, 110, 210)
    end
    ctx.renderArcStroke(x, y, 85, 3, -math.pi / 2, -math.pi / 4, 100, 220, 255, 255)
end)
```

The remaining examples use the same callback parameter, `ctx`. All arguments are positional. Pass `nil` to keep a default before a later argument.

### `renderCircle`

Fills a disk.

```lua
ctx.renderCircle(x, y, radius, red, green, blue, alpha, shader)
```

- `x`, `y` specify the center. Both default to 0.
- `radius` is the outer radius in pixels, clamped to 0–2048. The default is 0.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderCircle(100, 100, 48, 90, 190, 255, 220)
```

### `renderRing`

Fills the space between two circles. The center stays transparent.

```lua
ctx.renderRing(x, y, outerRadius, innerRadius, red, green, blue, alpha, shader)
```

- `x`, `y` specify the center. Both default to 0.
- `outerRadius` is the outer radius in pixels, clamped to 0–2048. The default is 0.
- `innerRadius` is the cutout radius. It defaults to 0 and cannot exceed `outerRadius`.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderRing(100, 100, 48, 38, 90, 190, 255, 220)
```

### `renderSector`

Fills a slice from the center to the outer edge.

```lua
ctx.renderSector(x, y, radius, startAngle, endAngle, red, green, blue, alpha, shader)
```

- `x`, `y` specify the center. Both default to 0.
- `radius` is the outer radius in pixels, clamped to 0–2048. The default is 0.
- `startAngle` and `endAngle` are absolute angles in radians. They default to 0 and `2 * math.pi`.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderSector(100, 100, 48, -math.pi / 2, 0, 90, 190, 255, 220)
```

### `renderArc`

Fills a slice of a ring. Use this for a radial menu with an open center.

```lua
ctx.renderArc(x, y, outerRadius, innerRadius, startAngle, endAngle, red, green, blue, alpha, shader)
```

- `x`, `y` specify the center. Both default to 0.
- `outerRadius` is the outer radius in pixels, clamped to 0–2048. The default is 0.
- `innerRadius` is the cutout radius. It defaults to 0 and cannot exceed `outerRadius`.
- `startAngle` and `endAngle` are absolute angles in radians. They default to 0 and `2 * math.pi`.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderArc(100, 100, 48, 22, math.rad(315), math.rad(405), 90, 190, 255, 220)
```

### `renderArcStroke`

Draws a curved band of constant thickness measured inward from the outer edge.

```lua
ctx.renderArcStroke(x, y, outerRadius, thickness, startAngle, endAngle, red, green, blue, alpha, shader)
```

- `x`, `y` specify the center. Both default to 0.
- `outerRadius` is the outer radius in pixels, clamped to 0–2048. The default is 0.
- `thickness` defaults to 1 pixel. It ranges from 0 to `outerRadius`.
- `startAngle` and `endAngle` are absolute angles in radians. They default to 0 and `2 * math.pi`.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderArcStroke(100, 100, 48, 4, 0, math.pi, 90, 190, 255, 220)
```

## Draw-list shapes

Each point can be a pair of numbers, a `vector3d` (X and Y only), a table like `{40, 80}`, or a table like `{x = 40, y = 80}`. For methods taking a `points` array, put each point in its own table or vector.

The methods below return `true` when submitted and `nil` if the renderer is unavailable or rejects the geometry. Ellipses and regular polygons use **degrees**. Pass 0 for an unrotated shape when specifying colors.

### `renderTriangle`

Outlines a triangle with vertices `p1`, `p2`, `p3`.

```lua
ctx.renderTriangle(x1, y1, x2, y2, x3, y3, red, green, blue, alpha, width, shader)
ctx.renderTriangle(p1, p2, p3, red, green, blue, alpha, width, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderTriangle({100, 40}, {150, 120}, {50, 120}, 90, 190, 255, 255, 3)
```

### `renderTriangleFilled`

Fills a triangle with vertices `p1`, `p2`, `p3`.

```lua
ctx.renderTriangleFilled(x1, y1, x2, y2, x3, y3, red, green, blue, alpha, shader)
ctx.renderTriangleFilled(p1, p2, p3, red, green, blue, alpha, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderTriangleFilled({100, 40}, {150, 120}, {50, 120}, 90, 190, 255, 180)
```

### `renderQuad`

Outlines a quadrilateral with vertices `p1` through `p4` in perimeter order.

```lua
ctx.renderQuad(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha, width, shader)
ctx.renderQuad(p1, p2, p3, p4, red, green, blue, alpha, width, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderQuad({60, 40}, {140, 50}, {160, 120}, {40, 120}, 90, 190, 255, 255, 3)
```

### `renderQuadFilled`

Fills a quadrilateral with vertices `p1` through `p4` in perimeter order.

```lua
ctx.renderQuadFilled(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha, shader)
ctx.renderQuadFilled(p1, p2, p3, p4, red, green, blue, alpha, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderQuadFilled({60, 40}, {140, 50}, {160, 120}, {40, 120}, 90, 190, 255, 180)
```

### `renderPolyline`

Connects consecutive points with straight segments.

```lua
ctx.renderPolyline(points, red, green, blue, alpha, width, closed, shader)
```

- `points` is an ordered array of 2–1024 points.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.
- `closed` defaults to `false`. Use `true` to connect the last point to the first.

```lua
ctx.renderPolyline({{20, 90}, {65, 35}, {110, 70}, {160, 25}}, 90, 190, 255, 255, 3, true)
```

### `renderConvexPolyFilled`

Fills a convex polygon and closes the final edge automatically.

```lua
ctx.renderConvexPolyFilled(points, red, green, blue, alpha, shader)
```

- `points` is an ordered array of 3–1024 vertices in perimeter order.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderConvexPolyFilled({{40, 60}, {100, 25}, {160, 60}, {140, 120}, {60, 120}}, 90, 190, 255, 180)
```

### `renderBezierQuadratic`

Draws a quadratic Bézier curve from `p1` to `p3`. Control point `p2` determines the bend.

```lua
ctx.renderBezierQuadratic(x1, y1, x2, y2, x3, y3, red, green, blue, alpha, width, shader)
ctx.renderBezierQuadratic(p1, p2, p3, red, green, blue, alpha, width, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderBezierQuadratic({20, 100}, {100, 10}, {180, 100}, 90, 190, 255, 255, 3)
```

### `renderBezierCubic`

Draws a cubic Bézier curve from `p1` to `p4`. Control points `p2` and `p3` set the departure and approach directions.

```lua
ctx.renderBezierCubic(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha, width, shader)
ctx.renderBezierCubic(p1, p2, p3, p4, red, green, blue, alpha, width, shader)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderBezierCubic({20, 100}, {60, 10}, {140, 160}, {180, 70}, 90, 190, 255, 255, 3)
```

### `renderEllipse`

Outlines an ellipse around `center`.

```lua
ctx.renderEllipse(cx, cy, rx, ry, rotationDegrees, red, green, blue, alpha, width, shader)
ctx.renderEllipse(center, rx, ry, rotationDegrees, red, green, blue, alpha, width, shader)
```

- `cx`, `cy` or `center` specify the center in GUI pixels.
- `rx`, `ry` are positive radii along the local X and Y axes.
- `rotationDegrees` defaults to 0. Positive values rotate clockwise around the center.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderEllipse(100, 80, 65, 30, -20, 90, 190, 255, 255, 3)
```

### `renderEllipseFilled`

Fills an ellipse around `center`.

```lua
ctx.renderEllipseFilled(cx, cy, rx, ry, rotationDegrees, red, green, blue, alpha, shader)
ctx.renderEllipseFilled(center, rx, ry, rotationDegrees, red, green, blue, alpha, shader)
```

- `cx`, `cy` or `center` specify the center in GUI pixels.
- `rx`, `ry` are positive radii along the local X and Y axes.
- `rotationDegrees` defaults to 0. Positive values rotate clockwise around the center.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderEllipseFilled(100, 80, 65, 30, -20, 90, 190, 255, 180)
```

### `renderNgon`

Outlines a regular polygon around `center`.

```lua
ctx.renderNgon(cx, cy, radius, sides, rotationDegrees, red, green, blue, alpha, width, shader)
ctx.renderNgon(center, radius, sides, rotationDegrees, red, green, blue, alpha, width, shader)
```

- `cx`, `cy` or `center` specify the center in GUI pixels.
- `radius` is the positive distance to each vertex. `sides` is an integer clamped to 3–512.
- `rotationDegrees` defaults to 0. Positive values rotate clockwise around the center.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.
- `width` defaults to 1 pixel and is clamped to 1–256 pixels.

```lua
ctx.renderNgon(100, 80, 45, 6, 30, 90, 190, 255, 255, 3)
```

### `renderNgonFilled`

Fills a regular polygon around `center`.

```lua
ctx.renderNgonFilled(cx, cy, radius, sides, rotationDegrees, red, green, blue, alpha, shader)
ctx.renderNgonFilled(center, radius, sides, rotationDegrees, red, green, blue, alpha, shader)
```

- `cx`, `cy` or `center` specify the center in GUI pixels.
- `radius` is the positive distance to each vertex. `sides` is an integer clamped to 3–512.
- `rotationDegrees` defaults to 0. Positive values rotate clockwise around the center.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderNgonFilled(100, 80, 45, 6, 30, 90, 190, 255, 180)
```

For a complete clickable input box using `register2DRenderer`, see [input-box.lua](../examples/input-box.lua).

## renderTexture(texture, x, y, width, height, u0, v0, u1, v1)

Draw a handle from `require("textures")` during a GUI callback. Destination dimensions use GUI pixels. The two UV corners are normalized from 0 to 1 and default to the full image. Returns false if the handle cannot resolve, has been released, or the destination size is invalid.

For a player face, pass `textures.skin(profileName)` and the UVs `8/64, 8/64, 16/64, 16/64`. Draw the transparent hat separately with `40/64, 8/64, 48/64, 16/64`. See `examples/client/aurora_hud.lua`.

## renderSprite(id, x, y, width, height)

Draw a GUI atlas sprite from the active resource pack, for example `r.renderSprite("minecraft:mob_effect/speed", 8, 8, 16, 16)`. Use a sprite ID without a file extension. Returns false outside a drawing callback, for an invalid identifier or for nonpositive dimensions. An unknown sprite can show Minecraft's missing texture.
