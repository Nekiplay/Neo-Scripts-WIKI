---
icon: user-alien
---

# Player

## Oxygen

`player.getOxygen()` returns remaining air in ticks, with a minimum of zero. `player.getMaxOxygen()` returns the current capacity (usually 300 ticks). Both return zero without a player.

```lua
local player = require("player")
local capacity = player.getMaxOxygen()
if capacity > 0 then print(player.getOxygen() / capacity) end
```


## Opening and reading books

`player.openBook(book)` opens a read-only book without giving the player an item. Pass a written book item, a string, a list of pages, or a table containing `title`, `author` and `pages`. Pages accept strings, `LuaComponent` and `LuaComponentBuilder`.

```lua
local player = require("player")

    player.openBook({
        title = "Rules",
        author = "Arena",
        pages = {"Welcome!", "Stay inside the arena."}
    })

```

`player.readBook(item)` returns `nil` for a non-book. Omit the item to read the main hand. Read the resulting `pages`, `text`, `title`, `author` and `signed` fields without opening a screen.

### Collecting text

`player.openBookEditor(pages, tag)` opens a separate writable book without changing the inventory. This is local to the client. Each editable page accepts up to 1024 characters, with at most 100 pages.

```lua
local player = require("player")
onBookUpdate(function(event)
    if event.tag ~= "feedback" then return end
    print(event.text)
end)
player.openBookEditor({""}, "feedback")
```

## Player utilities

Use `player` from `require("player")` on the client and a player entity such as `event.player` on the server. These methods affect one viewer.

* `clearTitle()`
* `setTitleTimes(fadeIn,stay,fadeOut)`
* `setTabHeaderFooter(header,footer)`
* `setSidebar(title,lines)`
* `clearSidebar()`
* `stopSound(id)`
* `setCompassTarget(pos)`
* `setWeather(weather)`
* `setTime(ticks)`
* `sendParticle(id,pos,count,offset,speed)`
* `closeInventory()`
* `getCooldown(item)`
* `countItem(item)`
* `hasItem(item,amount)`
* `getNearbyPlayers(radius)`
* `getTargetBlock(distance)`
* `getTargetEntity(distance)`
* `getLocale()`
* `getPing()`
* `openBook(book)`
* `sendToast(title,description,item)`

Title times are in ticks. Weather accepts `clear`, `rain` or `thunder`. Time and weather are visual changes and may be overwritten by server updates. Sidebar lines are ordered from top to bottom, up to 15. Use a simple particle ID and a vector or `{x=0,y=0,z=0}` for positions and offsets. Cooldown is a fraction from 0 to 1. Target block returns a position. Item queries match item type.

### Timers and boss bars

Use `player` on the client and `server` on the server. Timers use game ticks and stop on script unload. Use `runAsync(fn)` for independent background work and `runSync(fn)` to return to the game thread before touching the world.

```lua
local api = require("player")
local bar = api.createBossBar({title = "Ready", color = "GREEN", progress = 1})
local seconds = 10
api.runRepeating(20, 20, function(task)
    seconds = seconds - 1
    bar.setProgress(seconds / 10)
    if seconds == 0 then
        task.cancel()
        bar.remove()
    end
end)
```

`runLater(delay, fn)` runs once. Timer handles have `cancel()` and `isCancelled()`. Boss bars support `setTitle`, `setColor`, `setProgress`, `setVisible` and `remove`.

### Storage

[`require("storage")`](../../../common/libs/storage.md) provides `get(key, default)`, `set(key, value)`, `exists(key)`, `delete(key)` and `increment(key, amount)`. Each script has a JSON file. Use strings, finite numbers, booleans, arrays and tables with string keys. Writes are synchronous.

## Variables

### [input](input.md)

### [inventory](inventory.md)

### [entity](/common/datatypes/entity.md)

### [fishHook](/common/datatypes/entity.md)

## Functions

### `openSign(lines, tag)`

Open a local sign editor on the client thread. The alias is `player.openSignEditor`. Both arguments are optional. Pass up to four strings in a Lua table indexed from 1 to 4. Missing lines start blank. The cursor starts on line 1 and the player can edit all four lines. Each initial line accepts up to 384 characters. The editor uses Minecraft's normal visual width limit for typing.

The call returns a numeric prompt ID or `nil` if no live player is available, a sign editor or server container is already open, the inventory cursor holds an item or the screen cannot open. The optional `tag` is returned unchanged with the [sign update event](../../general/events.md#client-sign-input).

**Done** closes the editor and delivers the four strings to the script that opened it. **Escape**, replacing the screen and unloading the script cancel the prompt without submitting. No block is placed and no sign update is sent to the server.

Load this client script in a world. Press **F8**, type a quantity and click **Done**. The script displays the result in local chat.

```lua
-- Press F8, type a quantity on line 1 and click Done.
local player = require("player")
local pending

registerKeyEvent(function(key, action)
    if key ~= 297 or action ~= "Press" then return end
    local id = player.openSign({
        "",
        "Quantity",
        "Enter 1 to 64",
        "Click Done"
    }, "quantity")
    if id then
        pending = id
        return false
    end
end)

registerSignUpdate(function(event)
    if event.id ~= pending or event.tag ~= "quantity" then return end
    pending = nil
    local digits = event.lines[1]:match("^%s*([1-9]%d?)%s*$")
    local amount = tonumber(digits)
    if not amount or amount > 64 then
        player.addMessage("Enter a number from 1 to 64. Press F8 to retry.")
        return
    end
    player.addMessage("Selected quantity: " .. amount)
end)
```

### [openContainer, openMenu and getOpenContainer](containers.md)

Build local inventory menus and anvil prompts from a client script.

### `addMessage(text)`

Add message to chat.

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.addMessage("Hypixel Cry - Only me see this")
local ComponentBuilder = require("textbuilder")
local message = ComponentBuilder.new("Hello! ")
    :color("white")
    :append(
        ComponentBuilder.new("[Teleport]")
            :color("gold")
            :bold(true)
            :underlined(true)
            :clickRunCommand("/spawn")
            :hoverText("§eClick here to teleport!")
    )
    :append(
        ComponentBuilder.new(" | ")
            :color("gray")
    )
    :append(
        ComponentBuilder.new("[Copy IP]")
            :color("#55FFFF")
            :clickCopyToClipboard("hypixel.net")
            :hoverText(
                ComponentBuilder.new("Click to copy")
                    :color("yellow")
                    :italic(true)
            )
    )
    :build()
	
player.addMessage(message)
```

### `sendMessage(text)`

Send message to server.

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.sendMessage("Hypixel Cry - All see this")
```

### `sendCommand(text)`

Send command to server.

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.sendCommand("/warp hub")
```

### `getName()`

Returns the player name.

**Returns:**

* (string) Player name.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local name = player.getName()
```

### `getRotation()`

Returns the player rotation.

**Returns:**

* (table) - Position table (yaw, pitch)

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local rotation = player.getRotation()
local yaw = rotation.yaw -- Number
local pitch = rotation.pitch -- Number
```

### `setRotation(yaw, pitch)`

Returns the player rotation.

**Parameters:**

* `yaw` (number) - Player yaw.
* `pitch` (number) - Player yaw.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.setRotation(90, 90)
```

### `getPosition()`

Returns the player vector3.

**Returns:**

* [vector3](/common/datatypes/vector3.md).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pos = player.getPosition()
local x = pos.x -- Number
local y = pos.y -- Number
local z = pos.z -- Number
```

### `actionBar(text)`

Display a message above the local player's hotbar.

### `title(title, subtitle?)`

Show a title in the center of the local player's screen. Omitting the subtitle clears the previous one.

Both methods accept a string, `LuaComponent`, or `LuaComponentBuilder` for each argument and preserve text formatting.

```lua
local player = require("player")
local ComponentBuilder = require("textbuilder")

player.actionBar(ComponentBuilder.new("Checkpoint reached"))
player.title("Stage 2", "Find the exit")
```

### `getTitle()`

Returns the current title text shown on screen.

**Returns:**

* (string) Title text.

**Example Usage:**

```lua
local player = require("player")
local title = player.getTitle()
print("Current title:", title)
```

### `getSubTitle()`

Returns the current subtitle text shown on screen.

**Returns:**

* (string) Subtitle text.

**Example Usage:**

```lua
local player = require("player")
local subtitle = player.getSubTitle()
print("Current subtitle:", subtitle)
```

### `getActionBar()`

Returns the current action bar text.

**Returns:**

* (string) Action bar text.

**Example Usage:**

```lua
local player = require("player")
local actionBar = player.getActionBar()
print("Action bar:", actionBar)
```

### `isSneaking()`

Returns the player is sneaking.

**Returns:**

* (boolean) is player sneaking.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local isSneaking = player.isSneaking()
```
### `isSprinting()`

Returns the player is sprinting.

**Returns:**

* (boolean) is player sprinting.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local isSprinting = player.isSprinting()
```

### `isOnGround()`

Returns the player is on ground.

**Returns:**

* (boolean) is player on ground.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local isOnGround = player.isOnGround()
```

Returns scoreboard lines.

### `getScoreBoardLines()`

**Returns:**

* (table) list of lines.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local scoreboard = player.getScoreBoardLines()
for index, line in ipairs(scoreboard) do
    player.addMessage(line)
end
```

### `getScoreboard()`

Returns the [Scoreboard](/common/datatypes/scoreboard.md) object of the current level. Changes are local and visible only to this player.

**Returns:**

* ([Scoreboard](/common/datatypes/scoreboard.md)) - scoreboard object.

**Example Usage:**

```lua
local player = require("player")
local sb = player.getScoreboard()

local sidebar = sb:get_display("sidebar")
if sidebar then
    print(sidebar.name, sb:get_score(sidebar.name, player.getName()))
end
```

### `getTab()`

**Returns:**

* (table) list of lines.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local tab = player.getTab()
if tab.header then
    player.addMessage(tab.header)
end    

if tab.body then
    for index, line in ipairs(tab.body) do
        player.addMessage(line)
    end
end

if tab.footer then
    player.addMessage(tab.footer)
end
```

### `getEyePosition()`

Returns player eye position.

**Returns:**

* (table) eye position (x, y, z).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local eyePostion = player.getEyePosition()
local x = eyePostion.x -- Number
local y = eyePostion.y -- Number
local z = eyePostion.z -- Number
```

### `addToast(title, description, time)`

Returns player eye position.

**Parameters:**

* title (string)
* description (title)
* time (number milliseconds)

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.addToast("Hypixel Cry", "Script has new version", 10000) -- Show toast to 10 seconds
```

### `getLookEndPos(number)`

Returns player eye end position.

**Parameters:**

* `distance` (number) - Distance from the player's view.

**Returns:**

* (table) eye end position (x, y, z).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local lookEndPosition = player.getLookEndPos(5.0)
local x = lookEndPosition.x -- Number
local y = lookEndPosition.y -- Number
local z = lookEndPosition.z -- Number
```

### `getLookEndPos(table)`

Returns player eye end position.

**Parameters:**

* `table` (x, y, z) - Table with end point coordinates.

**Returns:**

* (table) eye end position (x, y, z).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local look = {
   x = 1,
   y = 1,
   z = 1
}

local lookEndPosition = player.getLookEndPos(look)
local x = lookEndPosition.x -- Number
local y = lookEndPosition.y -- Number
local z = lookEndPosition.z -- Number
```

### `raycast(number)`

Returns raycast result from eye.

**Parameters:**

* `number` - Raycast distances from eyes.

**Returns:**

**Global**

* (table) Result of raycast.

**If block**

* (table) (type, x, y, z) Result of raycast.

**If entity**

* (table) (type, [entityData](/common/datatypes/entity.md)) Result of raycast.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local raycastResult = player.raycast(4.5)
if raycastResult == nil then
   print("MISS")
else
   local resultType = raycastResult.type
   if resultType == "block" then
      local x = raycastResult.blockPos.x -- Number
      local y = raycastResult.blockPos.y -- Number
      local z = raycastResult.blockPos.z -- Number
   elseif resultType == "entity" then
      local entityData = raycastResult.data
   end
end
```

### `swingHand(offHand)`

Swing player hand.

**Parameters:**

* `boolean` - Use off hand (optional, default false).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
registerClientTick(function()
    player.swingHand() -- swing main hand
    player.swingHand(true) -- swing off hand
end)
```

### `isHasLineOfSight(entity)`

Check if player has line of sight to an entity.

**Parameters:**

* `entity` ([Entity](/common/datatypes/entity.md)).

**Returns:**

* (boolean)

**Example Usage:**

```lua
local player = require("player")
local entities = require("world").getEntities()
for _, entity in ipairs(entities) do
    if player.isHasLineOfSight(entity) then
        print("Can see:", entity.name)
    else
        print("Cannot see:", entity.name)
    end
end
```

### `getVisibleEntities(distance?)`

Returns an array of targetable entities with at least one visible aim point. **The closest entity comes first.** Sorting uses the distance from the player's eyes to the nearest point on each hitbox. The first visible aim point can be farther away.

Both entity queries accept an optional distance in blocks. The default is the smaller of 2.99 and the player's entity interaction range. The maximum scan distance is 128 blocks. Increasing the scan distance does not extend interaction reach. A nonpositive distance, missing player or world, or no matches produces an empty array.

Each result contains an `entity` ([Entity](/common/datatypes/entity.md)) and a non-empty `angles` array. Each entry in `angles` has these fields.

| Field | Type | Description |
| --- | --- | --- |
| `yaw`, `pitch` | number | Absolute rotation in degrees, rounded to the mouse sensitivity step. |
| `location` | [Vector3](/common/datatypes/vector3.md) | Hit point in world coordinates. |
| `distance` | number | Distance from the eyes to this hit point in blocks. |

The scanner tests the nearest point and a 3 × 3 × 3 grid inside each hitbox. A direction counts only if the ray hits that entity first. Narrow gaps can fall between samples.

```lua
local player = require("player")
local nearest = player.getVisibleEntities(6)[1]
if nearest then
    for _, hit in ipairs(nearest.angles) do
        print(nearest.entity, hit.distance, hit.yaw, hit.pitch, hit.location)
    end
end
```

### `getReachableEntities(distance?)`

Uses the same distance, result format and nearest-first order as `getVisibleEntities`. It stops after the first successful ray **per entity**, so each `angles` array contains exactly one point. Use this when you only need one valid direction for each target.

```lua
local player = require("player")
for _, target in ipairs(player.getReachableEntities()) do
    local hit = target.angles[1]
    print(target.entity, hit.location, hit.distance)
end
```


### `getVisibleBlocks(distance?)` {#getvisibleblocks}

Scans in all directions from the player's eyes, including behind the camera. Each ray stops at the first block or targetable entity. Fluids are ignored.

All three visible block queries accept an optional final `distance` in blocks. It defaults to the player's block interaction range and is capped at 128. Nonpositive distances return an empty array. A longer scan does not extend interaction reach.

The scanner rounds each rotation to the mouse sensitivity step (GCD) before tracing the ray. It samples directions about 1.37° apart, so a narrow opening can fall between rays.

**Returns:**

All three visible block functions return a Lua array with one entry per block position. The array is empty if no blocks match or the player or world is unavailable.

| Field | Type | Description |
| --- | --- | --- |
| `pos` | [BlockPos](/common/datatypes/blockPos.md) | Integer block coordinates. |
| `identifier` | string | Block identifier, such as `minecraft:prismarine`. |
| `state` | [Block](/common/datatypes/block.md) | Block state at scan time. |
| `angles` | table | Non-empty array of aim points that hit this block. |

Each entry in `angles` contains absolute `yaw` and `pitch` in degrees and a `location` ([Vector3](/common/datatypes/vector3.md)) with the hit coordinates in world space.

**Example Usage:**

```lua
local player = require("player")
for _, block in ipairs(player.getVisibleBlocks(6)) do
    print(block.identifier, block.pos.x, block.pos.y, block.pos.z, #block.angles)
end
```

### `getVisibleBlocksFromIdentifier(identifier, distance?)` {#getvisibleblocksfromidentifieridentifier}

Returns the same array as [getVisibleBlocks()](#getvisibleblocks), filtered by one block identifier string.

```lua
local player = require("player")
local blocks = player.getVisibleBlocksFromIdentifier("minecraft:prismarine", 7)
if blocks[1] then
    local point = blocks[1].angles[1]
    player.setServerRotation(point.yaw, point.pitch)
end
```

### `getVisibleBlocksFromIdentifiers(identifiers, distance?)` {#getvisibleblocksfromidentifiersidentifiers}

Pass a Lua array of block identifier strings. The result has the same format as [getVisibleBlocks()](#getvisibleblocks) and includes blocks matching any listed identifier. An empty array returns no blocks.

```lua
local player = require("player")
local blocks = player.getVisibleBlocksFromIdentifiers({
    "minecraft:prismarine",
    "minecraft:dark_prismarine",
    "minecraft:light_blue_wool"
}, 8)

for _, block in ipairs(blocks) do
    for _, point in ipairs(block.angles) do
        local hit = point.location
        print(block.identifier, point.yaw, point.pitch, hit.x, hit.y, hit.z)
    end
end
```

Each call performs a full scan. Reuse the result when evaluating several targets and scan again when the player moves or visibility changes.

### `raycastToBlocksFromId(distance, blocks)`

Raycast targeting specific block IDs (useful for block scanning).

**Parameters:**

* `distance` (number) - max distance.
* `blocks` (table) - list of block IDs to target.

**Returns:**

* ([Raycast](/common/datatypes/raycast.md) or nil).

**Example Usage:**

```lua
local player = require("player")
local result = player.raycastToBlocksFromId(4.5, {1, 56}) 
if result and result.type == "block" then
    print("Found block at", result.blockPos.x, result.blockPos.y, result.blockPos.z)
end
```

### `raycastToBlocksFromId(distance, blockIds)`

Raycast targeting specific blocks by numeric ID.

**Parameters:**

* `distance` (number) - max distance.
* `blockIds` (table) - list of block numeric IDs.

**Returns:**

* ([Raycast](/common/datatypes/raycast.md) or nil).

### `raycastToBlocksFromIdentifier(distance, identifiers)`

Raycast targeting specific blocks by identifier strings.

**Parameters:**

* `distance` (number) - max distance.
* `identifiers` (table) - list of block identifier strings (e.g. "minecraft:stone").

**Returns:**

* ([Raycast](/common/datatypes/raycast.md) or nil).

**Example Usage:**

```lua
local player = require("player")
local result = player.raycastToBlocksFromIdentifier(4.5, {"minecraft:stone", "minecraft:diamond_ore"})
if result and result.type == "block" then
    print("Found block at", result.blockPos.x, result.blockPos.y, result.blockPos.z)
end
```

### `raycastToEntity(distance)`

Raycast targeting only entities (ignores blocks).

**Parameters:**

* `distance` (number) - max distance.

**Returns:**

* ([Raycast](/common/datatypes/raycast.md) or nil).

**Example Usage:**

```lua
local player = require("player")
local hit = player.raycastToEntity(4.5)
if hit and hit.type == "entity" then
    print("Looking at entity:", hit.data.name)
end
```

### `getBossBar()`

Returns boss bar information.

**Returns:**

* (table) List of boss bars with fields: uuid, name, percent, color, overlay, shouldCreateFog, shouldDarkenScreen, shouldPlayBossMusic.

**Example Usage:**

```lua
local player = require("player")
local bars = player.getBossBar()
for _, bar in ipairs(bars) do
    print(bar.name, bar.percent)
end
```

### `getDirectionFromYawPitch(yaw, pitch)`

Calculate direction vector from yaw/pitch angles.

**Parameters:**

* `yaw` (number).
* `pitch` (number).

**Returns:**

* (table) with `direction` ([Vector3](/common/datatypes/vector3.md)).

**Example Usage:**

```lua
local player = require("player")
local dir = player.getDirectionFromYawPitch(45, 30)
print(dir.direction.x, dir.direction.y, dir.direction.z)
```

### `setServerRotation(yaw, pitch, movementCorrection, silentMovementCorrection)`

Set rotation server-side only (silent/ghost rotation).

**Parameters:**

* `yaw` (number).
* `pitch` (number).
* `movementCorrection` (boolean, optional) - default true.
* `silentMovementCorrection` (boolean, optional) - default false.

**Example Usage:**

```lua
local player = require("player")
player.setServerRotation(0, 90) -- look straight down server-side
```

### `getServerRotation()`

Get the current silent/server rotation.

**Returns:**

* (table) { yaw, pitch }.

**Example Usage:**

```lua
local rot = player.getServerRotation()
print("Server yaw:", rot.yaw, "pitch:", rot.pitch)
```
