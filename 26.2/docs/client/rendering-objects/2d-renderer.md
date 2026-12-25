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

## `renderCircle(x, y, radius, red, green, blue, alpha)`

Draws a filled circle. Coordinates and radius use GUI-scaled pixels. Color channels range from 0 to 255. The alpha channel supports transparency without polygon fan seams.

## `renderArc(x, y, outerRadius, innerRadius, startAngle, endAngle, red, green, blue, alpha)`

Draws a filled ring sector. Angles are in radians, with zero pointing right and positive angles moving clockwise on screen. Set `innerRadius` to zero for a pie sector. Scanline filling avoids overlap seams between adjacent transparent sectors.

```lua
register2DRenderer(function(ctx)
    local cx, cy = ctx.screenWidth / 2, ctx.screenHeight / 2
    ctx.renderArc(cx, cy, 90, 28, -math.pi / 2, 0, 40, 130, 220, 180)
    ctx.renderCircle(cx, cy, 24, 15, 20, 30, 230)
end)
```

## Shapes, rings, and arcs

`renderRing(x, y, outerRadius, innerRadius, red, green, blue, alpha)` draws a complete ring.

`renderSector(x, y, radius, startAngle, endAngle, red, green, blue, alpha)` draws a filled sector from the center. `renderArc(x, y, outerRadius, innerRadius, startAngle, endAngle, red, green, blue, alpha)` draws a ring sector. `renderArcStroke(x, y, outerRadius, thickness, startAngle, endAngle, red, green, blue, alpha)` draws its outline. Angles are radians, zero points right, and positive angles go clockwise on screen.

```lua
ctx.renderRing(100, 100, 48, 42, 90, 190, 255, 220)
ctx.renderSector(100, 100, 38, 0, math.pi / 3, 90, 190, 255, 180)
ctx.renderArcStroke(100, 100, 56, 3, math.pi, math.pi * 1.7, 150, 230, 255, 255)
```

## Draw-list shapes

Available methods include `renderTriangle`, `renderTriangleFilled`, `renderQuad`, `renderQuadFilled`, `renderPolyline`, `renderConvexPolyFilled`, `renderBezierQuadratic`, `renderBezierCubic`, `renderEllipse`, `renderEllipseFilled`, `renderNgon`, and `renderNgonFilled`.

`renderPolyline(points, red, green, blue, alpha, width, closed)` takes an array of points. Bezier methods take three or four x/y point pairs followed by RGBA and optional outline width. Ellipse takes center, x and y radii, rotation in degrees, RGBA, and optional width. Ngon takes center, radius, side count, rotation in degrees, RGBA, and optional width. Filled forms omit width. Color channels range from 0 to 255.

For a complete clickable input box using `register2DRenderer`, see [input-box.lua](../examples/input-box.lua).