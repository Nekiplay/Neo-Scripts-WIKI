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

## `renderText(x, y, z, text, scale, throughWalls, red, green, blue, qx, qy, qz, qw)`

Draws a 3D text.

**Parameters:**

* `object` (table (x, y, z, red, green, blue, text, scale, through\_walls))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
    context.renderText(args)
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

`renderImage(path, x, y, z, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ,`\
`red, green, blue, alpha, throughWalls)`
----------------------------------------

Draws a 3D line from cursor.

**Parameters:**

* `object` (table (x, y, z, red, green, blue))

**Returns:**

* (boolean) Return true if successfully

**Example Usage:**

```lua
-- Example code showing how to use the function
registerWorldRenderer(function(context)
	context.renderImage(args)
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

Added geometry methods include `renderLine`, `renderTriangle`, `renderTriangleFilled`, `renderQuad`, `renderOutlineQuad`, `renderQuadFilled`, `renderPolyline`, `renderBezierQuadratic`, `renderBezierCubic`, `renderEllipse`, `renderEllipseFilled`, `renderNgon`, and `renderNgonFilled`. Polyline takes a point array. Point values can be vectors or coordinate tables where supported. Outlines take RGBA, line width, and `throughWalls`. Filled shapes take RGBA and `throughWalls`.

Ellipse arguments are center, x and y radii, yaw, pitch, roll, RGBA, optional line width, and `throughWalls`. Ngon arguments are center, radius, side count, yaw, pitch, roll, RGBA, optional line width, and `throughWalls`. Angles are in degrees.

## Floating item

`renderItemStack(x, y, z, item, scale, spinDegreesPerSecond, bob, yaw, pitch, roll)` accepts an item ID string, `ItemStack`, or `LuaItemStack`. Coordinates also accept a vector value. Scale defaults to 1, spin speed to 45 degrees per second, and bob amplitude to 0.08 blocks. The last three rotation values use degrees.

```lua
ctx.renderItemStack(0.5, 65, 0.5, 'minecraft:diamond', 1, 0, 0, 45, 20, 0)
```

## Text and image rotation

`renderText(x, y, z, text, scale, red, green, blue, throughWalls, yaw, pitch, roll)` accepts numeric coordinates or a vector value. Omit all three optional Euler angles to keep text facing the camera.

`renderImage(path, x, y, z, width, height, regionWidth, regionHeight, offsetX, offsetY, offsetZ, red, green, blue, alpha, throughWalls, yaw, pitch, roll)` accepts numeric coordinates or a vector value in place of x/y/z. Region dimensions default to 1, offsets to 0, and omitted rotation angles keep the image facing the camera. Angles are in degrees.