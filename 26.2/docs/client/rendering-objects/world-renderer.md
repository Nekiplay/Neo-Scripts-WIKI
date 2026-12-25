---
description: 3D render functions
icon: earth-africa
---

# World renderer

## `renderFilled(box, red, green, blue, alpha, throughWalls)`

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

## `renderOutline(box, red, green, blue, alpha, lineWidth, throughWalls)`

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

## `renderItemStack(x, y, z, item, scale, spinDegreesPerSecond, bob, yaw, pitch, roll)`

Draws an item with optional yaw, pitch and roll in degrees. Set spinDegreesPerSecond to 0 for a fixed orientation. Pass an item ID such as `"minecraft:diamond"` or an `ItemStack` / `LuaItemStack`. `scale` defaults to 1. Automatic spin defaults to 45 degrees per second, and `bob` defaults to 0.08 blocks. Set both to 0 to keep the item still.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderItemStack(pos, item, scale, spinDegreesPerSecond, bob, yaw, pitch, roll)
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

## `renderText(x, y, z, text, scale, red, green, blue, throughWalls, yaw, pitch, roll)`

Draws text with optional yaw, pitch and roll in degrees. `scale` defaults to 1. Pass RGB values from 0 to 255 for the text color. The default is white. `throughWalls` follows `blue` directly and defaults to `true`.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderText(pos, text, scale, red, green, blue, throughWalls, yaw, pitch, roll)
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

## `renderLinesFromPoints(points, red, green, blue, alpha, lineWidth, throughWalls)`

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

## `renderLineFromCursor(x, y, z, red, green, blue, alpha, lineWidth)`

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

## `renderImage(path, x, y, z, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ, red, green, blue, alpha, throughWalls, yaw, pitch, roll)`

Draws a local image with optional yaw, pitch and roll in degrees. Pass the file `path` first, then the position and display `width` and `height`. `regionWidth` and `regionHeight` default to 1. All three offsets default to 0. The four RGBA channels each default to 255. `throughWalls` defaults to `true`.

Use a `vector3d` for `pos` in the following overload.

```lua
ctx.renderImage(path, pos, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ, red, green, blue, alpha, throughWalls, yaw, pitch, roll)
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

## `renderBeaconBeam(x, y, z, red, green, blue)`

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

## `renderOutlineCircle(x, y, z, radius, segments, thickness, red, green, blue, alpha, throughWalls)`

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

## `renderFilledCircle(x, y, z, radius, segments, red, green, blue, alpha, throughWalls)`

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

## `renderCylinder(x, y, z, radius, height, segments, red, green, blue, alpha, throughWalls)`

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

## `renderSphere(x, y, z, radius, segments, rings, red, green, blue, alpha, throughWalls)`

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

## `renderHologramBlock(x, y, z, id, alpha)`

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
ctx.renderLine(p1, p2, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderLine(x1, y1, z1, x2, y2, z2, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderPolyline(points, red, green, blue, alpha, lineWidth, throughWalls, closed)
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
ctx.renderTriangle(p1, p2, p3, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderTriangle(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderTriangleFilled(p1, p2, p3, red, green, blue, alpha, throughWalls)
ctx.renderTriangleFilled(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, throughWalls)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderTriangleFilled(a, b, c, 80, 190, 255, 160, false)
```

### `renderQuad`

Fills a quadrilateral. Supply `points` as one array of four `vector3d` values or tables with named `x`, `y`, `z` fields, in perimeter order. Only the first four entries are used. Indexed triples are unsupported here. Pass alpha explicitly to make the face visible.

```lua
ctx.renderQuad(points, red, green, blue, alpha, throughWalls)
```

- `red`, `green`, `blue`, `alpha` each default to 0.
- `throughWalls` defaults to `false`.

```lua
ctx.renderQuad({a, b, c, d}, 80, 190, 255, 160, false)
```

### `renderOutlineQuad`

Draws the four edges in perimeter order, including the edge from `p4` to `p1`.

```lua
ctx.renderOutlineQuad(p1, p2, p3, p4, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderOutlineQuad(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderQuadFilled(p1, p2, p3, p4, red, green, blue, alpha, throughWalls)
ctx.renderQuadFilled(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, throughWalls)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderQuadFilled(a, b, c, d, 80, 190, 255, 160, false)
```

### `renderConvexPolyFilled`

Fills a convex polygon. Pass `points` as an array of 3 to 1024 coplanar vertices in perimeter order. The renderer closes the shape automatically.

```lua
ctx.renderConvexPolyFilled(points, red, green, blue, alpha, throughWalls)
```

- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderConvexPolyFilled({a, b, c, d}, 80, 190, 255, 160, false)
```

### `renderBezierQuadratic`

Draws a quadratic Bézier curve from `p1` to `p3`. The control point `p2` pulls the curve toward it. The curve uses 32 segments.

```lua
ctx.renderBezierQuadratic(p1, p2, p3, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderBezierQuadratic(x1, y1, z1, x2, y2, z2, x3, y3, z3, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderBezierCubic(p1, p2, p3, p4, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderBezierCubic(x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderEllipse(center, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderEllipse(x, y, z, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderEllipseFilled(center, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, throughWalls)
ctx.renderEllipseFilled(x, y, z, radiusX, radiusY, yaw, pitch, roll, red, green, blue, alpha, throughWalls)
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
ctx.renderNgon(center, radius, sides, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls)
ctx.renderNgon(x, y, z, radius, sides, yaw, pitch, roll, red, green, blue, alpha, lineWidth, throughWalls)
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
ctx.renderNgonFilled(center, radius, sides, yaw, pitch, roll, red, green, blue, alpha, throughWalls)
ctx.renderNgonFilled(x, y, z, radius, sides, yaw, pitch, roll, red, green, blue, alpha, throughWalls)
```

- `yaw`, `pitch`, `roll` rotate the shape around Y, X and Z in degrees. Each defaults to 0. The shape starts in the XY plane. Use `0, 90, 0` for a horizontal shape.
- `red`, `green`, `blue`, `alpha` each default to 255.
- `throughWalls` defaults to `true`.

```lua
ctx.renderNgonFilled(1, 65, 1, 1.5, 6, 0, 90, 0, 80, 190, 255, 160, false)
```
