---
description: Client texture helpers and Lua generated relief models
icon: image
---

# Textures

`require("textures")` provides helpers for reading and displaying client textures.
Texture handles returned below are Lua userdata. They can be passed to drawing APIs that accept a texture.

## Item and block textures

```lua
local textures = require("textures")
local itemTexture = textures.item(itemStack)
local blockTexture = textures.block(blockState)
```

`textures.item(stack)` returns the first-frame texture for a `LuaItemStack`.
It also has the aliases `getFromItem` and `getItemTexture`.
`textures.block(state)` captures the rendered texture for a `LuaBlockState`.
It also has the aliases `getFromBlock` and `getBlockTexture`.
Pass the Lua stack or state object, rather than a registry ID. The call returns `nil`
when it cannot get a suitable stack or state. Captures are queued and can initially be blank.

## Player and resource textures

```lua
local textures = require("textures")
local skin = textures.skin(player)
local head = textures.head(player)
local cape = textures.cape(player)
local elytra = textures.elytra(player)
local resource = textures.resource("minecraft:textures/block/diamond_ore.png")
```

`textures.entity(player)` and `textures.skin(player)` return a player skin.
For `textures.entity`, a supported living entity can also be supplied to get its body texture.
Player arguments can be a `LuaEntity` or player name. `head`, `cape` and `elytra`
look up the corresponding player texture. `textures.resource(id)` returns a loaded
resource texture by resource identifier. Each lookup can return `nil` if unavailable.

## Read neighboring pixels

`TexturePixels` is a read-only snapshot. Its `width` and `height` count pixels.
`source:getPixel(x, y)` returns four integers (red, green, blue, alpha) from 0 to 255.
Coordinates start at (0, 0) in the upper left. Outside the image the result is
`nil`, so a transparent pixel (alpha 0) remains distinguishable from a missing neighbor.

~~~lua
local textures = require("textures")
local ore = textures.pixels("block", "minecraft:diamond_ore")
if ore then
    print(ore.width, ore.height)
    local r, g, b, a = ore:getPixel(1, 0)
    print(r, g, b, a)
end
local main = textures.heldPixels() -- same as "main"
local off = textures.heldPixels("off")
~~~

| Call | Source |
|---|---|
| `textures.pixels("block", state)` | Block model particle sprite, which can differ from a particular face |
| `textures.pixels("item", stack)` or `textures.pixels("item", droppedEntity)` | First sprite of the ground model |
| `textures.pixels("entity", entity)` | Living entity body or readable player skin |
| `textures.heldPixels("main")` or `textures.heldPixels("off")` | First sprite of the local player's first-person model for that hand |
| `textures.pixels(kind, name)` | PNG under `textures/<kind>/`, using the same names as `replace` |

Lookups can return `nil` for an empty hand or unavailable texture. Block and item
snapshots use the first frame. Colors are raw texels before lighting and tinting.
Keep a snapshot for repeated reads and request a new one after changes. Snapshots
are limited to 16,777,216 pixels.

## Edit pixel colors

`textures.edit(kind, name, callback)` visits the full PNG, including transparent
pixels and all rows of animation frames. It accepts `block`, `item` or `entity`.
Return RGB to preserve alpha, RGBA to replace it, or nil to keep the pixel.
All reads see the original image, regardless of earlier callback results.
The replacement affects every use of the resource and triggers a resource reload.
Call once at startup. Clearing the library removes the replacement.

~~~lua
local textures = require("textures")
-- Brighten the left edge of an opaque region.
textures.edit("item", "minecraft:diamond", function(x, y, r, g, b, a, source)
    local _, _, _, left = source:getPixel(x - 1, y)
    if a > 0 and (left or 0) == 0 then
        return math.min(255, r + 50), math.min(255, g + 50), b
    end
end)
~~~

## Replace a texture resource

Call `textures.replace(kind, name, path)` once at startup. The name is relative to
`textures/<kind>/` and omits the PNG extension. Every model referencing the resource
uses the replacement. Installing or clearing replacements reloads client resources.

~~~lua
local textures = require("textures")
textures.replace("block", "minecraft:diamond_ore", "shaders/ore.gif")
textures.replace("item", "minecraft:diamond", "shaders/diamond.png")
textures.replace("entity", "minecraft:zombie/zombie", "shaders/zombie.png")
~~~

Item and block images become square sprites of 16 to 512 pixels. GIF frame times
round to game ticks. The full frame strip must fit within 16384 pixels vertically.
Entity replacements use static images. Use `ctx.renderShader("mobs", path)` for a GIF.

## Cache cleanup

`textures.clear()`, `textures.clearCache()` and `textures.cleanup()` release cached textures.
Script unload also releases the cache automatically. Clearing invalidates texture handles
owned by that library instance. It also removes relief models registered by that instance.

## 3D player skin layers

`textures.skinRelief("self", callback)` gives the local player's outer skin layer
depth. Pass another player's LuaEntity instead of `"self"` to apply the effect
to that player on this client. The hat, jacket, sleeves and trousers follow
the model pose and the visible skin parts. Use third-person view to see them.

~~~lua
local textures = require("textures")
local function depth(x, y, r, g, b, a, skin)
    if a < 128 then return 0 end
    local _, _, _, left = skin:getPixel(x - 1, y)
    return (left or 0) < 128 and 0.55 or 0.9
end
registerClientTick(function()
    textures.skinRelief("self", depth)
end)
~~~

The callback receives a full 64×64 snapshot and runs for nontransparent pixels
in the outer layer regions. Coordinates are skin PNG coordinates. Return a depth
from 0 to 2 model pixels. Zero, false and nil hide a cell. The method returns
false if the player or a readable 64×64 skin is unavailable. Repeated calls
reuse the first result for the same player ID and skin texture. Clear the
library or restart the script to change the function. This effect is local
and leaves the skin file unchanged.

[Full Lua example with four neighboring pixels](../examples/render-shaders/skin_relief.lua)

## Generated relief geometry

`textures.relief(kind, id, callback)` builds a three dimensional item or block model
from the original texture and a Lua height function.

```lua
local textures = require("textures")

local function diamondDepth(x, y, red, green, blue, alpha, grid)
    if alpha < 128 then return 0 end
    local _, _, _, left = grid:getPixel(x - 1, y)
    if (left or 0) == 0 then return 0.5 end
    local radius = math.max(math.abs(x - 7.5), math.abs(y - 8.5))
    return math.max(0.75, 4 - math.floor(radius * 0.8) * 0.65)
end

textures.relief("item", "minecraft:diamond", diamondDepth)
```

Call `relief` once when the script starts. `kind` is `"item"` or `"block"`.
The identifier selects a registered item or block and its matching texture.
The callback runs for each nontransparent texel cell and receives `x, y, r, g, b, a, grid`.
The seventh argument is a shared 16 by 16 `TexturePixels` snapshot sampled at cell centers.
Use `grid:getPixel(x + 1, y)` to read the cell on the right, even for HD textures.
Coordinates range from 0 to 15. RGBA channels range from 0 to 255.
Return a finite height from 0 to 8, measured in sixteenths of a block.
For items, this is half the model thickness. Return `0`, `false` or `nil` to skip a cell.

HD textures are sampled at the center of each cell on a 16 by 16 grid.
Animated textures use the first frame. The resource manager reloads after installing
or removing a generated model. If the texture pack changes, restart the script to
sample the replacement texture. Block geometry changes wherever that block model is
used, including its inventory item. The block collision shape remains the same.

Examples:

- [3D diamond item](../examples/render-shaders/diamond_3d.lua)
- [Raised diamond ore crystals](../examples/render-shaders/diamond_ore_3d.lua)
