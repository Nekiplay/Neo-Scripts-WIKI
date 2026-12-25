---
icon: browser
---

# 2D renderer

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

## renderText(x, y, text, red, green, blue, alpha, shadow, scale)

Draws text at GUI-scaled screen coordinates. Color channels are 0–255. shadow defaults to true and scale defaults to 1.

## renderImage(path, x, y, width, height, u, v, regionWidth, regionHeight)

Draws an image from a local file path. The source region arguments u, v, regionWidth, and regionHeight are optional. Region dimensions default to the image width and height.

## renderRect(x, y, width, height, red, green, blue, alpha)

Draws a filled rectangle. Color channels are 0–255 and alpha supports transparency.

## renderLine(x1, y1, x2, y2, red, green, blue, alpha, thickness)

Draws a line between two screen points. thickness defaults to 1.

## renderPolygon({points = {{x=..., y=...}, ...}, red=..., green=..., blue=..., alpha=...})

Draws a filled polygon. This method takes one options table. Its points field is an array of point tables with x and y fields. At least three points are required.

## renderItemStack(x, y, itemStack, scale, owner, decorations)

Draws an ItemStack or LuaItemStack at screen coordinates. scale defaults to 1. owner is an optional living entity and decorations defaults to false.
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
ctx.renderCircle(x, y, radius, red, green, blue, alpha)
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
ctx.renderRing(x, y, outerRadius, innerRadius, red, green, blue, alpha)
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
ctx.renderSector(x, y, radius, startAngle, endAngle, red, green, blue, alpha)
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
ctx.renderArc(x, y, outerRadius, innerRadius, startAngle, endAngle, red, green, blue, alpha)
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
ctx.renderArcStroke(x, y, outerRadius, thickness, startAngle, endAngle, red, green, blue, alpha)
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
ctx.renderTriangle(x1, y1, x2, y2, x3, y3, red, green, blue, alpha, width)
ctx.renderTriangle(p1, p2, p3, red, green, blue, alpha, width)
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
ctx.renderTriangleFilled(x1, y1, x2, y2, x3, y3, red, green, blue, alpha)
ctx.renderTriangleFilled(p1, p2, p3, red, green, blue, alpha)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderTriangleFilled({100, 40}, {150, 120}, {50, 120}, 90, 190, 255, 180)
```

### `renderQuad`

Outlines a quadrilateral with vertices `p1` through `p4` in perimeter order.

```lua
ctx.renderQuad(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha, width)
ctx.renderQuad(p1, p2, p3, p4, red, green, blue, alpha, width)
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
ctx.renderQuadFilled(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha)
ctx.renderQuadFilled(p1, p2, p3, p4, red, green, blue, alpha)
```

- Each `pN` replaces the corresponding `xN, yN` coordinate pair.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderQuadFilled({60, 40}, {140, 50}, {160, 120}, {40, 120}, 90, 190, 255, 180)
```

### `renderPolyline`

Connects consecutive points with straight segments.

```lua
ctx.renderPolyline(points, red, green, blue, alpha, width, closed)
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
ctx.renderConvexPolyFilled(points, red, green, blue, alpha)
```

- `points` is an ordered array of 3–1024 vertices in perimeter order.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderConvexPolyFilled({{40, 60}, {100, 25}, {160, 60}, {140, 120}, {60, 120}}, 90, 190, 255, 180)
```

### `renderBezierQuadratic`

Draws a quadratic Bézier curve from `p1` to `p3`. Control point `p2` determines the bend.

```lua
ctx.renderBezierQuadratic(x1, y1, x2, y2, x3, y3, red, green, blue, alpha, width)
ctx.renderBezierQuadratic(p1, p2, p3, red, green, blue, alpha, width)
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
ctx.renderBezierCubic(x1, y1, x2, y2, x3, y3, x4, y4, red, green, blue, alpha, width)
ctx.renderBezierCubic(p1, p2, p3, p4, red, green, blue, alpha, width)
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
ctx.renderEllipse(cx, cy, rx, ry, rotationDegrees, red, green, blue, alpha, width)
ctx.renderEllipse(center, rx, ry, rotationDegrees, red, green, blue, alpha, width)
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
ctx.renderEllipseFilled(cx, cy, rx, ry, rotationDegrees, red, green, blue, alpha)
ctx.renderEllipseFilled(center, rx, ry, rotationDegrees, red, green, blue, alpha)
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
ctx.renderNgon(cx, cy, radius, sides, rotationDegrees, red, green, blue, alpha, width)
ctx.renderNgon(center, radius, sides, rotationDegrees, red, green, blue, alpha, width)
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
ctx.renderNgonFilled(cx, cy, radius, sides, rotationDegrees, red, green, blue, alpha)
ctx.renderNgonFilled(center, radius, sides, rotationDegrees, red, green, blue, alpha)
```

- `cx`, `cy` or `center` specify the center in GUI pixels.
- `radius` is the positive distance to each vertex. `sides` is an integer clamped to 3–512.
- `rotationDegrees` defaults to 0. Positive values rotate clockwise around the center.
- `red`, `green`, `blue`, `alpha` each default to 255. Use 0–255 per channel. Alpha 0 is transparent and 255 is opaque.

```lua
ctx.renderNgonFilled(100, 80, 45, 6, 30, 90, 190, 255, 180)
```

For a complete clickable input box using `register2DRenderer`, see [input-box.lua](../examples/input-box.lua).