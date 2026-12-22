---
icon: earth-africa
---

# World

## `getBlock(x, y, z)` / `getBlockState(x, y, z)`

Gets information about a block by coordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.

**Returns:**

* ([Block data](/common/datatypes/block.md)) Return block information

**Example Usage:**


```lua
-- Example code showing how to use the function
local world = require("world")
local blockInfo = world.getBlock(1, 1, 1)
-- getBlockState is an alias for getBlock
local blockInfo2 = world.getBlockState(1, 1, 1)
```

## `getBlocksInBox(box)` / `getBlocksInBox(pos1, pos2)`

Gets information about a blocks by box or two positions.

**Parameters:**

* `box` ([box](/common/datatypes/box.md)).
* `pos1` ([blockpos](/common/datatypes/blockPos.md)).
* `pos2` ([blockpos](/common/datatypes/blockPos.md)).

**Returns:**

* table

**Example Usage:**


```lua
-- Example code showing how to use the function
local creator = require("creator")
local player = require("player")
local world = require("world")

local pos = player.getPos()
local x = math.floor(pos.x)
local y = math.floor(pos.y)
local z = math.floor(pos.z)
local radius = 164

local box = creator.createBox(x - radius, y - radius, z - radius, x + radius, y + radius, z + radius)
local blocks = world.getBlocksIsBox(box)
for index, value in ipairs(blocks) do
    local pos = value.pos
    local block = value.state
end


local min = creator.createBlockPos(x - radius, y - radius, z - radius)
local max = creator.createBlockPos(x + radius, y + radius, z + radius)
local blocks = world.getBlocksIsBox(min, max)
for index, value in ipairs(blocks) do
    local pos = value.pos
    local block = value.state
end
```

## `setBlock(x, y, z, id)`

Sets the block to the desired coordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.
* `id` (number) - Raw block id.

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
world.setBlock(1, 1, 1, 1) -- Set stone to 1, 1, 1
```

## `isBlockLoaded(x, y, z)`

Sets the block to the desired coordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.

**Returns:**

* (boolean)

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local loaded = world.isBlockLoaded(1, 1, 1)
```

## `getOutlineBoxes(x, y, z, blockState)`

Sets the block to the desired coordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.
* `blockState` (Block data)

**Returns:**

* table ([boxes](/common/datatypes/box.md))

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local blockState = world.getBlock(x, y, z)
if blockState then
    local collisions = world.getOutlineBoxes(x, y, z, blockState)
    if collisions then
        for i = 1, #collisions do
            local collision = collisions[i]
            
            local mixX = collision.minX
            local mixY = collision.minY
            local mixZ = collision.minZ
            
            local maxX = collision.maxX
            local maxY = collision.maxY
            local maxZ = collision.maxZ
        end
    end
end
```

## `getCollisionBoxes(x, y, z, blockState)`

Sets the block to the desired coordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.
* `blockState` (Block data)

**Returns:**

* table ([boxes](/common/datatypes/box.md))

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local blockState = world.getBlock(x, y, z)
if blockState then
    local collisions = world.getCollisionBoxes(x, y, z, blockState)
    if collisions then
        for i = 1, #collisions do
            local collision = collisions[i]
            
            local mixX = collision.minX
            local mixY = collision.minY
            local mixZ = collision.minZ
            
            local maxX = collision.maxX
            local maxY = collision.maxY
            local maxZ = collision.maxZ
        end
    end
end
```

## `getEntities()`

Returns a list of entities.

**Returns:**

* ([List of entitites](https://skillshop.gitbook.io/hypixelcry/datatypes/entity-data)[entity.md](/common/datatypes/entity.md "mention")) Return table (list) of entities

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local entities = world.getEntities()
for index, entity in ipairs(entities) do
    if entity ~= nil then
        local entityName = entity.name
        local entityId = entity.id
        
        print(string.format("Entity %d: %s", 
              index, entityName))
    end
end
```

## `getEntitiesInBox(entity, box)`

Returns a list of entities.

**Parameters:**

* `entity` ([entity](/common/datatypes/entity.md)) - From entity.
* `box` ([box](/common/datatypes/box.md)) - Search box.

**Returns:**

* ([List of entitites](https://skillshop.gitbook.io/hypixelcry/datatypes/entity-data)[entity.md](/common/datatypes/entity.md "mention")) Return table (list) of entities

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local function findArmorStandAboveEntity(entity)
    if not entity then return nil end
  
	local entities = world.getEntitiesInBox(entity.box.expand(0, 2, 0))
	if entities then
		for _, ent in ipairs(entities) do
			if ent and ent.type == "entity.minecraft.armor_stand" then
				return ent
			end
		end
	end
    
    return nil
end
```

## `getLivingEntities()`

Returns a list of entities.

**Returns:**

* ([List of entitites](https://skillshop.gitbook.io/hypixelcry/datatypes/entity-data)[entity.md](/common/datatypes/entity.md "mention")) Return table (list) of entities

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local entities = world.getLivingEntities()
for index, entity in ipairs(entities) do
    if entity ~= nil then
        local entityName = entity.name
        local entityId = entity.id
        
        print(string.format("Entity %d: %s", 
              index, entityName))
    end
end
```

## `getEntityById(id)`

Returns a list of entities.

**Parameters:**

* `id` (number) - Entity id.

**Returns:**

* ([Entity](/common/datatypes/entity.md)) Return entity

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local entity = world.getEntityById(0)
if entity then
    local entityName = entity.name
    local entityId = entity.id
        
    print(string.format("Entity %d: %s", 
          index, entityName))
end
```

## `getLight(x, y, z)` / `getBrightness(x, y, z)`

Gets the block light level at the specified coordinates.

**Parameters:**

* `x` (number) - X coordinate.
* `y` (number) - Y coordinate.
* `z` (number) - Z coordinate.

**Returns:**

* (number) Light level (0-15).

**Example Usage:**

```lua
local world = require("world")
local light = world.getLight(0, 64, 0)
print("Block light: " .. light)
```

## `getLightSky(x, y, z)` / `getBrightnessSky(x, y, z)`

Gets the sky light level at the specified coordinates.

**Parameters:**

* `x` (number) - X coordinate.
* `y` (number) - Y coordinate.
* `z` (number) - Z coordinate.

**Returns:**

* (number) Sky light level (0-15).

**Example Usage:**

```lua
local world = require("world")
local light = world.getLightSky(0, 64, 0)
print("Sky light: " .. light)
```

## `getArmorStandEntities()`

Returns a list of all armor stand entities.

**Returns:**

* (table) List of armor stand [entities](/common/datatypes/entity.md).

**Example Usage:**

```lua
local world = require("world")
local armorStands = world.getArmorStandEntities()
for _, stand in ipairs(armorStands) do
    print(stand.name)
end
```

## `getArmorStandEntitiesInBox(box)`

Returns a list of armor stand entities within the specified box.

**Parameters:**

* `box` ([Box](/common/datatypes/box.md)) - The search box.

**Returns:**

* (table) List of armor stand [entities](/common/datatypes/entity.md).

**Example Usage:**

```lua
local world = require("world")
local player = require("player")

-- Find armor stands near the player
local searchBox = player.entity.box.expand(5, 5, 5)
local armorStands = world.getArmorStandEntitiesInBox(searchBox)
for _, stand in ipairs(armorStands) do
    print("Found armor stand: " .. stand.name)
end
```

## `getRotation(x, y, z)`

Get yaw and pitch for 3d cordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.

**Returns:**

* (table) Return table (yaw, pitch)

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local rotation = world.getRotation(1, 1, 1)
local player = require("player")
player.setRotation(rotation.yaw, rotation.pitch)
```

## `playSound(x, y, z, soundIdentifier, volume, pitch)`

Get yaw and pitch for 3d cordinates.

**Parameters:**

* `x` (number) - X cordinate.
* `y` (number) - Y cordinate.
* `z` (number) - Z cordinate.
* `soundIdentifier` (string) - example: minecraft:block.anvil.place
* `volume` (number)
* `pitch` (number)

**Returns:**

* boolean

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local player = require("player")
world.playSound(player.getPos().x, player.getPos().y, player.getPos().z, "minecraft:block.anvil.place")
```

## `raycastVisiblePoints(query)`

Checks multiple lines of sight from one origin. Returns a Lua array of **one-based indices** into `query.points`, in input order. An empty array means no point qualified or the player or world is unavailable.

| Query field | Type | Description |
| --- | --- | --- |
| `points` | table | Required array of destinations without gaps. |
| `start` | [Vector3](/common/datatypes/vector3.md) or table | Optional origin. Defaults to the player's eyes. |
| `range` | number | Maximum distance from the origin in blocks. Defaults to 128 and is clamped to 0–128. |

Both the origin and destinations accept a Vector3 or a table with numeric `x`, `y` and `z` world coordinates. The scan skips out-of-range points before tracing. Block outlines obstruct the ray. Fluids and entities are ignored. A ray that hits a block exactly at the destination counts as visible, so you can test points on block faces.

```lua
local world = require("world")
local query = {
    start = {x = 10.5, y = 65.6, z = 10.5},
    points = {
        {x = 12, y = 65.5, z = 10.5},
        {x = 20, y = 65.5, z = 10.5},
        {x = 11, y = 66.5, z = 10.5}
    },
    range = 5
}
for _, index in ipairs(world.raycastVisiblePoints(query)) do
    print(index, query.points[index].x)
end
```

## `raycastFirstVisiblePoint(query)`

Accepts the same query as `raycastVisiblePoints` and stops at the first visible point. Returns its one-based index or `nil` if none qualifies or the player or world is unavailable. Put preferred destinations first. The function checks array order, regardless of distance.

```lua
local world = require("world")
local points = {
    {x = 12, y = 65.5, z = 10.5},
    {x = 11, y = 66.5, z = 10.5}
}
local index = world.raycastFirstVisiblePoint({points = points, range = 8})
if index then
    local point = points[index]
    print(point.x, point.y, point.z)
end
```


## `raycast(obj)`

Return raycast result.

**Parameters:**

* `obj` (table).

**Returns:**

* (table) Return table

**Example Usage:**

```lua
-- Example code showing how to use the function
local world = require("world")
local player = require("player")

local eyePos = player.getEyePosition()
local targetX, targetY, targetZ = 0, 0, 0
local raycastResult = world.raycast({
    startX = eyePos.x,
    startY = eyePos.y, 
    startZ = eyePos.z,
    endX = targetX + 0.5,
    endY = targetY + 0.5,
    endZ = targetZ + 0.5
})
if raycastResult ~= nil then
    if raycastResult.type == "block" then
        local block = world.getBlock(raycastResult.blockPos.x, raycastResult.blockPos.y, raycastResult.blockPos.z)
        player.addMessage("Block: " .. raycastResult.blockPos.x .. ", " .. raycastResult.blockPos.y .. ", " .. raycastResult.blockPos.z .. " | " .. block.name)
    elseif raycastResult.type == "entity" then
        player.addMessage("Entity: " .. raycastResult.data.name)
    elseif raycastResult.type == "miss" then
        player.addMessage("Miss")
    end
end
```

## `getBreakingBlocksInfo()`

Returns information about currently breaking blocks.

**Returns:**

* (table) List of breaking block info with `progress` 0->10, `blockpos` ([BlockPos](/common/datatypes/blockPos.md)), `id`, and `updatedRenderTick`.

**Example Usage:**

```lua
local world = require("world")
local brokeInfo
registerClientTick(function ()
    brokeInfo = world.getBreakingBlocksInfo()
    for _, info in ipairs(brokeInfo) do
        print("Block breaking: " .. info.progress .. " at " .. info.blockpos.x .. ", " .. info.blockpos.y .. ", " .. info.blockpos.z)
    end
end)
```
