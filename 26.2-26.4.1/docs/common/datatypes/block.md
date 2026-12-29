---
description: Returned information about the blocks
icon: cube
---

# Block

## Client texture

`state.getTexture()` and `state.texture` return the full PNG resource ID for the particle sprite of this block state, for example `minecraft:textures/block/stone.png`. Pass it directly to a texture slot in `renderModel`. For individual face textures, inspect `state.getModel().textures` when a JSON model is available.

`state.texture_pack` identifies the active pack providing the PNG. A pack can replace the image without changing its ID. Mod namespaces are preserved. These lookups return `nil` on a dedicated server and when the sprite has no available PNG, including generated textures.

```lua
local state = require("world").getBlockState(0, 64, 0)
if state then
    local texture = state.getTexture()
    if texture then print(texture, state.texture_pack) end
end
```

## Variables

**id** (_number_)

**name** (_string_)

**identifier** (_string_) (example: minecraft:coal_ore)

**translation_id** (_string_) (example: block.minecraft.coal_ore)

**type** (_string_) - raw block state string

**hardness** (_number_)

**blast\_resistance** (_number_)

**is\_solid** (_boolean_)

**is\_liquid** (_boolean_)

**is\_air** (_boolean_)

### Crops only (wheat, carrots, ...)

**age** (_number_) - crop growth stage

### Repeater only

**delay** (_number_) - repeater delay (`1`-`4` ticks)

**locked** (_boolean_) - whether the repeater is locked

### Snow Layer only

**layers** (_number_) - number of snow layers

### Piston only

**extended** (_boolean_) - whether the piston is extended

### Directional blocks only (doors, pistons, ...)

**facing** ([Direction](direction.md)) - facing direction

### Attached blocks only (levers, torches, ...)

**face** (_string_) - attach face: `floor`, `wall` or `ceiling`

### Redstone Torch only

**lit** (_boolean_) - whether the torch is lit

### Comparator only

**mode** (_string_) - comparator mode: `compare` or `subtract`

### Redstone Wire only

**power** (_number_) - redstone power level (`0`-`15`)

### Water and waterlogged blocks only

**is\_still** (_boolean_) - whether the fluid state is a source (still) block

### Any block

**properties** ([Block Properties](block_properties.md))

## Resource pack models

On the client, `state.model` or `state.getModel()` returns the first matching JSON model from the active resource packs. `state.models` or `state.getModels()` returns all matching multipart parts and weighted alternatives. The result is `nil` on a dedicated server or when no matching JSON model can be read. This also applies to blocks drawn entirely by a special renderer without a JSON model.

```lua
local state = require("world").getBlock(0, 64, 0)
local model = state and state.model
if model then
    print(model.id, model.x, model.y, model.z)
    print(model.json)
    for key, texture in pairs(model.textures) do
        print(key, texture)
    end
end
```

* `id` is the namespaced model ID. `json` is the original model file. `parent` is the direct parent, if present.
* `elements` and `textures` include inherited data and resolved texture aliases. Element coordinates are local to the model. `x`, `y`, `z` (degrees) and `uvlock` describe the blockstate transform separately.
* Entries with the same `group` are alternatives with relative `weight`. Different groups render together. A block state alone has no world position to seed the random selection.
* Each access reads current resources. Keep the returned table when using it repeatedly and read again after a pack reload or state change.

## Settable Properties

Some block state properties can be modified for fake blocks:

```lua
local world = require("world")
local block = world.getBlock(0, 64, 0)
if block then
    block.extended = true    -- for pistons
    block.layers = 3         -- for snow layers
    block.lit = true         -- for redstone torch
    block.power = 15         -- for redstone wire
    block.locked = true      -- for repeaters
    block.delay = 3          -- for repeaters
    block.age = 7            -- for crops
    block.facing = "north"   -- for directional blocks
    block.face = "wall"      -- for attached blocks
end
```
