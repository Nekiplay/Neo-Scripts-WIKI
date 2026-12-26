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

## Generated relief geometry

`textures.relief(kind, id, callback)` builds a three dimensional item or block model
from the original texture and a Lua height function.

```lua
local textures = require("textures")

local function diamondDepth(x, y, red, green, blue, alpha)
    if alpha < 128 then return 0 end
    local radius = math.max(math.abs(x - 7.5), math.abs(y - 8.5))
    return math.max(0.75, 4 - math.floor(radius * 0.8) * 0.65)
end

textures.relief("item", "minecraft:diamond", diamondDepth)
```

Call `relief` once when the script starts. `kind` is `"item"` or `"block"`.
The identifier selects a registered item or block and its matching texture.
The callback runs for each nontransparent texel cell and receives `x, y, r, g, b, a`.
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
