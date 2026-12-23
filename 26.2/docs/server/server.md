---
icon: network-wired
---

# Server

Server object. Loaded with `require("server")`.

**Example Usage:**

```lua
local server = require("server")
```

## Scoreboard and teams

Use `server.getScoreboard()`, `server.scoreboard` or `require("scoreboard")` to manage [teams and scores](/common/datatypes/scoreboard.md#teams). Follow the [team race tutorial](teams.md) for a playable example.

## Player containers and commands

See [LuaContainer menus](containers.md) for all layouts, methods, transfer rules and a complete server script.

- `server.openContainer(player, options)` opens a private window and returns a LuaContainer or `nil`.
- `server.getOpenContainer(player)` returns the active LuaContainer or `nil`.
- `server.executePlayerCommand(player, command)` submits a command using the player's permissions.

```lua
local server = require("server")
local menu = server.openContainer("Alex", "hopper", "Server info")
if menu then
    menu:setItem(2, { id = "minecraft:book", name = "Player list" })
    registerSlotClick(function(event)
        if event.container == menu and event.slot == 2 then
            if event.action == "PICKUP" and event.button == 0 then
                menu:close()
                server.executePlayerCommand(event.player, "list")
            end
            return false
        end
    end)
end
```

## Anvil text input

Open [an anvil](containers.md#anvils) with `server.openContainer(player, { type = "anvil", title = "Enter a name", text = "" })`. Use `registerAnvilRename` for text changes and `registerAnvilResult` for a result click. For a portable anvil with real inputs, set `mode = "vanilla"`. See [anvil events](events.md#anvil-events) for book enchantments and cancellation.

## Virtual sign input

Use `server.openSign(player, lines [, tag])` to open the vanilla sign editor for one player. The alias `server.openSignEditor` works the same way. Pass an online player name or a player from a server event. This must run on the server thread.

- `lines` is a Lua table indexed from 1 to 4. Missing entries start blank. The editor starts on line 1.
- `tag` is an optional value kept by the server and returned to the script with the answer.
- The result is a numeric prompt ID, or `nil` if the player is unavailable, already has a prompt, or has no suitable nearby position.

The server searches down to the dimension's minimum build height, including Y = -64 in the standard Overworld. It finds the highest collision surface beneath the player's footprint, including slabs and platform edges. The sign goes below that surface and skips blocks with block entities. The landing block stays intact. If there is no suitable position under the floor, the call returns `nil`.

During a long fall, the call returns a prompt ID immediately. The server waits until the sign is within editing range and checks the floor again before opening the editor. The timeout includes this waiting period. The server closes the current container when it shows the temporary sign to the player. The real world stays unchanged. On submission, timeout or script unload, the server sends the current block state back to the player, including any changes made while the editor was open. A prompt expires after 1,200 server ticks (about 60 seconds at 20 TPS). Disconnecting, dying or changing dimension invalidates the prompt.

```lua
local server = require("server")

registerSignUpdate(function(event)
    if event.tag ~= "quantity" then return end
    for i = 1, 4 do
        print(i, event.lines[i])
    end
    local digits = event.lines[1]:match("^%s*([1-9]%d?)%s*$")
    local amount = tonumber(digits)
    if not amount or amount > 64 then return end
    print(event.player, event.id, amount)
end)

local function askQuantity(player)
    return server.openSign(player, {
        [2] = "Buy bread",
        [3] = "1 emerald each",
        [4] = "Enter 1-64"
    }, "quantity")
end
```

Call `askQuantity(event.player)` from a menu button in the same script. Return `false` from the slot click to prevent taking the button. See [sign update events](events.md#virtual-sign-responses) for the response fields.

**Treat all four lines as player input.** Vanilla can submit the current text when the editor closes, including on Escape. Leave the first line blank so an unchanged response does nothing. Keep prices and item IDs on the server. For purchases requiring explicit confirmation, show a separate confirmation button after validating the amount.

### Working example ? bread shop

Save the following as `<world>/neoscripts/scripts/sign_shop.lua` and run `/slua load sign_shop`. Use a piece of paper in the main hand while pointing at the air. Enter an integer from 1 to 64 and click Done. Each loaf costs one emerald. The example requires one empty main inventory or hotbar slot and counts currency by item ID, including renamed emeralds.

```lua
-- Right-click the air with paper. Type a quantity on line 1.
local server = require("server")
local items = require("items")
local product = "minecraft:bread"
local currency = "minecraft:emerald"
local price = 1

registerUseItemCallback(function(event)
    if event.hand ~= "MAIN_HAND" or not event.item
        or event.item.identifier ~= "minecraft:paper" then return end

    server.openSign(event.player, {
        "",
        "Buy bread",
        "1 emerald each",
        "Enter 1-64"
    }, "bread_shop")
    return false
end)

registerSignUpdate(function(event)
    if event.tag ~= "bread_shop" then return end
    -- All four lines are editable. Only the quantity comes from the client.
    local digits = event.lines[1]:match("^%s*([1-9]%d?)%s*$")
    local amount = tonumber(digits)
    if not amount or amount > 64 then return end

    local inventory = event.player.inventory
    local cost = amount * price
    local balance, empty = 0, nil
    -- LuaInventory uses slots 1..36 for the hotbar and main storage.
    for slot = 1, 36 do
        local stack = inventory[slot]
        if not stack then
            empty = empty or slot
        elseif stack.identifier == currency then
            balance = balance + stack.count
        end
    end
    if not empty or balance < cost then return end

    local goods = items.getFromIdentifier(product)
    if not goods or amount > goods.max_count then return end
    goods.count = amount
    local paid = inventory.removeItem(currency, cost)
    if paid ~= cost or not inventory.setItem(empty, goods) then
        if paid and paid > 0 then
            inventory.giveItem(items.getFromIdentifier(currency), paid)
        end
    end
end)
```

## `getLevel(identifier)` / `getWorld(identifier)`

Returns a world (level) object by dimension identifier. `getWorld` is an alias for `getLevel`.

**Parameters:**

* `identifier` (string) - Dimension id, example: `minecraft:overworld`, `minecraft:the_nether`, `minecraft:the_end`. Default is `minecraft:overworld`.

**Returns:**

* ([World](/server/world.md)) World object or `nil` if the level is not loaded.

**Example Usage:**

```lua
local server = require("server")
local overworld = server.getLevel("minecraft:overworld")
local nether = server.getWorld("minecraft:the_nether")
```

## `getLevels()` / `getWorlds()`

Returns a list of all loaded levels (dimensions) on the server.

**Returns:**

* (table) List of [world](/server/world.md) objects.

**Example Usage:**

```lua
local server = require("server")
for index, world in ipairs(server.getLevels()) do
    print(world.getDimension())
end
```

## `getOnlinePlayers()`

Returns a list of all online players.

**Returns:**

* table ([List of entities](/common/datatypes/entity.md)) Return table (list) of players.

**Example Usage:**

```lua
local server = require("server")
local players = server.getOnlinePlayers()
for index, player in ipairs(players) do
    print(string.format("Player %d: %s", index, player.name))
end
```

## `getPlayer(nameOrUuid)`

Finds an online player by name (case-insensitive) or UUID.

**Parameters:**

* `nameOrUuid` (string) - Player name or UUID string.

**Returns:**

* ([Entity](/common/datatypes/entity.md)) Player or `nil` if not found.

**Example Usage:**

```lua
local server = require("server")
local player = server.getPlayer("Neki_play")
if player then
    print(player.name .. " is online")
end
```

## `broadcast(message)`

Sends a message to all players.

**Parameters:**

* `message` (string or component) - Message text.

**Returns:**

* (boolean) `true` if the message was sent.

**Example Usage:**

```lua
local server = require("server")
server.broadcast("Server restart in 1 minute!")
```

## `executeCommand(command [, x, y, z])` / `server.runCommand(...)`

Executes a server command as the console with full operator permissions (`PermissionSet.ALL_PERMISSIONS`). Command output is suppressed. The leading `/` is optional.

**Parameters:**

* `command` (string) - Server command without the leading slash.
* `x`, `y`, `z` (number) - Optional. Reference position for relative coordinates (`~`).

**Returns:**

* Multiple values:
  * Result:
    * ([Entity](/common/datatypes/entity.md)) - If the command spawned exactly one entity (for example `summon`).
    * table ([List of entities](/common/datatypes/entity.md)) - If several entities were spawned.
    * boolean `true` - If no new entities were detected.
    * boolean `false` - If command execution failed.
  * (number) - Numeric result of the command or `nil`.
  * (string) - Error message if execution failed, otherwise `nil`.

**Example Usage:**

```lua
local server = require("server")

local pig = server.executeCommand("summon minecraft:pig ~ ~ ~")
if pig then
    print("Spawned: " .. pig.name)
end

local ok = server.executeCommand("time set day")
```

## `schedule(ticks, callback)`

Calls the function after the given amount of ticks (1 tick = 50 ms). The callback runs on the main server thread.

**Parameters:**

* `ticks` (number) - Delay in ticks.
* `callback` (function)

**Returns:**

* (boolean) Always `true`.

**Example Usage:**

```lua
local server = require("server")

schedule(100, function()
    server.broadcast("5 seconds passed!")
end)
```

## `runTask(callback)`

Runs the function on the main server thread. Useful from other threads (see [threads](/common/libs/threads.md)).

**Parameters:**

* `callback` (function)

**Example Usage:**

```lua
local threads = require("threads")

threads.createThread(function()
    -- heavy work off-thread
    runTask(function()
        print("Back on the main thread")
    end)
end)
```

## `getTps()`

Returns the current server TPS (max `20`).

**Returns:**

* (number) Server TPS.

**Example Usage:**

```lua
print("TPS: " .. string.format("%.1f", getTps()))
```

## `getMspt()`

Returns the average time per tick in milliseconds.

**Returns:**

* (number) Milliseconds per tick.

**Example Usage:**

```lua
print("MSPT: " .. string.format("%.2f", getMspt()))
```

## `gameRule(name [, value])`

Reads or writes a gamerule by its vanilla name.

**Parameters:**

* `name` (string) - Gamerule name, example: `keepInventory`, `randomTickSpeed`.
* `value` (boolean/number/string) - Optional. New value. If omitted, returns the current value.

**Returns:**

* Current value on read; new value as a string on write. `false` for unsupported types.

**Example Usage:**

```lua
local server = require("server")
print(server.gameRule("keepInventory"))
server.gameRule("keepInventory", true)
server.gameRule("randomTickSpeed", 0)
```

## `difficulty([value])`

Reads or sets the world difficulty.

**Parameters:**

* `value` (string or number) - Optional. `"peaceful"` | `"easy"` | `"normal"` | `"hard"`, or id `0-3`. If omitted, returns the current difficulty.

**Returns:**

* (string) Difficulty name.

**Example Usage:**

```lua
local server = require("server")
print(server.difficulty())
server.difficulty("hard")
```

## `saveAll()`

Saves the world and all player data synchronously.

**Returns:**

* (boolean) `true` on success.

**Example Usage:**

```lua
if saveAll() then
    print("World saved")
end
```

## `stop()`

Stops the server (vanilla shutdown path with saving). Use with care — usually bound to admin commands only.

**Example Usage:**

```lua
stop()
```
