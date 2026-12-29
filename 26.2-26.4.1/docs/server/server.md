---
icon: network-wired
---

# Server

## Optional client installation

Players with and without Neo Scripts can share a dedicated server. No JVM flag or mode file is needed. Use the current connection's Lua channel to choose a client feature or a vanilla fallback.

```lua
local server = require("server")
local packets = require("packets")

local function showWelcome(player)
    if server.hasNeoScripts(player) then
        packets.sendToClient(player, "welcome", "Welcome!")
    else
        server.openBook(player, "Welcome!")
    end
end
```

`server.hasNeoScripts(player)` accepts a player entity, name or UUID. It returns false for offline players and while the channel is unavailable. Negotiation can finish several ticks after join, so check again when using the feature. Channel support is not proof of client identity.

Send common scripts with `server.requestClientScripts` and wait for `accepted` before giving the player custom items. See `examples/server/common_blocks.lua`. Players without the mod see the corresponding vanilla shapes, including stone, stone stairs, slabs, fences, doors, trapdoors, barrels and crafting tables. Server physics still apply, so custom shapes and movement can differ from client predictions. This fallback covers Neo Scripts runtime slots only. Other mods and custom registry entries added by startup scripts may still require matching client content.

## Opening and reading books

`server.openBook(player, book)` opens a read-only book without giving the player an item. This works with vanilla clients. Pass a written book item, a string, a list of pages, or a table containing `title`, `author` and `pages`. Pages accept strings, `LuaComponent` and `LuaComponentBuilder`. The first argument accepts an online player, name or UUID. The player entity also exposes `player.openBook(book)` and `player.readBook(item)`.

```lua
local server = require("server")
local function showRules(player)
    server.openBook(player, {
        title = "Rules",
        author = "Arena",
        pages = {"Welcome!", "Stay inside the arena."}
    })
end
onPlayerJoin(function(event) showRules(event.player) end)
```

`server.readBook(player, item)` returns `nil` for a non-book. Omit the item to read the main hand. Read the resulting `pages`, `text`, `title`, `author` and `signed` fields without opening a screen.

### Collecting text

`server.openBookEditor(player, pages, tag, forceVanilla)` works with or without Neo-Scripts on the client. The fourth argument is optional.

* On a vanilla client, the server selects a free hotbar slot and shows a temporary book and quill. Aim at empty space, right-click the book, enter text and press Done or sign the book. If all nine slots are occupied, the call returns `nil`. The item is only displayed on the client. The server restores the slot after submission or timeout.
* With Neo-Scripts on the client the editor opens automatically. Pass `true` for `forceVanilla` to test the hotbar flow.

A server prompt expires after 1200 ticks, accepts one reply and replaces the previous prompt for that player. The network limit is 30000 bytes of encoded JSON. Each editable page accepts up to 1024 characters, with at most 100 pages.

```lua
local server = require("server")
onBookUpdate(function(event)
    if event.tag ~= "feedback" then return end
    print(event.text)
end)
onPlayerJoin(function(event)
    local id = server.openBookEditor(event.player, {""}, "feedback")
    if not id then event.player.sendMessage("Please free a hotbar slot.") end
end)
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
local api = require("server")
local bar = api.createBossBar({title = "Ready", color = "GREEN", progress = 1})
for _, p in pairs(api.getOnlinePlayers()) do bar.addPlayer(p) end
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

[`require("storage")`](../common/libs/storage.md) provides `get(key, default)`, `set(key, value)`, `exists(key)`, `delete(key)` and `increment(key, amount)`. Each script has a JSON file. Use strings, finite numbers, booleans, arrays and tables with string keys. Writes are synchronous.

### Server methods

* `server.getOfflinePlayer(uuid)`
* `server.broadcastTitle(title,subtitle)`
* `server.broadcastActionBar(text)`

`server.whitelist.add(name)`, `remove(name)` and `contains(name)` use cached profiles. Offline lookup returns a cached name, UUID and online status.

For an arena, call `server.getWorld(dimension).createRegion(first, last)` with two opposite corners. Both corners are included. Region methods include `contains`, `getPlayers`, `getEntities`, `onEnter` and `onLeave`. `save(name)` captures blocks and block entities in memory. `restore(name, done)` and `fill(blockId, done)` process up to 1024 blocks per tick and return a task handle. The callback is optional. Snapshots belong to the region object and are limited to 1048576 blocks.

Server object. Loaded with `require("server")`.

**Example Usage:**

```lua
local server = require("server")
```

## World folder

`server.getWorldFolder()` returns the absolute, normalized path to the world save folder shared by all dimensions, or `nil` if the server is unavailable. The existing `server.getRootLevelPath()` returns Minecraft's original path string, which can be relative.

```lua
local server = require("server")
local folder = server.getWorldFolder()
if folder then print(folder) end
```

## Permissions and groups

Use `server.luckPerms` or `require("luckperms")` to [check permissions and list group members](luckperms.md).

## Scoreboard and teams

Use `server.getScoreboard()`, `server.scoreboard` or `require("scoreboard")` to manage [teams and scores](/common/datatypes/scoreboard.md#teams). Follow the [team race tutorial](teams.md) for a playable example.

## Player moderation

These server-side functions use Minecraft's player list, operator list and profile bans. Pass an online player entity, a player name or a UUID string. Kicking requires an online player. Operator and ban functions can also use an offline name or UUID when the server can resolve the profile. Calls must run on the server thread. Use `server.runTask` from worker threads.

| Function | Behavior |
| --- | --- |
| `server.kickPlayer(target [, reason])` | Disconnect the player. They may reconnect. |
| `server.opPlayer(target)` | Grant the server's default operator permissions. |
| `server.deopPlayer(target)` | Remove the player's explicit operator entry. |
| `server.isOp(target)` | Check Minecraft's operator status. |
| `server.banPlayer(target [, reason [, seconds]])` | Add a profile ban and disconnect the player if online. Omit the duration for a permanent ban. |
| `server.unbanPlayer(target)` | Remove the profile ban. |
| `server.isBanned(target)` | Check for an active profile ban. |

Short aliases are `kick`, `op`, `deop`, `ban` and `unban`. Changes return `true` when applied and `false` when the target cannot be resolved or no change was made. Existing bans are preserved. Kick and ban protect the singleplayer host. Reasons accept strings or text components. A duration must be a positive whole number of seconds. Use `nil` for the default reason when specifying a duration.

```lua
local server = require("server")

-- Example calls for trusted server code. Only run the action you intend.
-- server.kickPlayer("Alex", "Please reconnect")
-- server.opPlayer("Alex")
-- server.deopPlayer("Alex")
-- server.banPlayer("Alex", "Match rules violation", 600)
-- server.unbanPlayer("Alex")

registerCommand("checkban", function(name, args, sender, ctx)
    if not args[1] then ctx.reply("Usage: /checkban <player>") return false end
    ctx.reply(server.isBanned(args[1]) and "Banned" or "No active ban found")
end, nil, true)
```

These functions run with server authority. The fourth argument `true` restricts the example command to administrators. Keep moderation actions out of public callbacks unless you check the caller's permissions.

## Sending Lua scripts to clients

`server.requestClientScript(player, name, source)` sends Lua source to a Neo Scripts client and returns a request ID. It returns `nil` if another request is already pending for that player. Script names may contain letters, digits, dots, underscores and hyphens, up to 48 characters. Source must be between 1 and 30000 UTF-8 bytes.

Use `server.requestClientScripts(player, name, scripts, files?)` or pass a script array to `server.requestClientScript` for one approval and one final status. Entries accept Lua source strings, `{file = "hud/main.lua"}` or inline `{file = "hud/main.lua", lines = {"local ui = require('ui')", "ui.draw()"}}`. See [batch requests and relative require](client-scripts.md#multiple-scripts-in-one-request).

Calls from `registerPlayerJoin` are supported. The request waits for the player to finish joining and for the network channel to become ready.

Clients choose a policy for each server address in the multiplayer screen. **Ask** is the default and prompts once per request. **Allow** runs scripts automatically. **Deny** rejects requests. The setting is stored in `config/neoscripts/server-scripts.properties`.

```lua
local server = require("server")
local pending = {}

registerClientScriptStatus(function(event)
    local playerName = pending[event.id]
    if not playerName then return end
    pending[event.id] = nil
    print(("Client script for %s: %s"):format(playerName, event.status))
end)

registerPlayerJoin(function(event)
    local id = server.requestClientScript(event.player, "welcome", [[
        print("Welcome to the server!")
    ]])
    if not id then
        print("Could not queue client script for", event.name)
        return
    end
    pending[id] = event.name
    print("Queued client script for", event.name, id)
end)
```

`registerClientScriptStatus(callback)` receives `player`, request `id` and `status`. Status values are `accepted`, `declined`, `unavailable`, `timeout`, `busy`, `error` and `disconnected`. `accepted` means the client reported that the source ran successfully. Responses are informational and must not be used as proof of trust or permissions.

Allow mode runs scripts sent by this server automatically.

### Sending shaders and GIFs

Pass a fourth argument to `server.requestClientScript` with a list of filenames.
Place them under `config/neoscripts/server-modules/` on the server. Each filename
uses 1–64 ASCII letters, digits, underscores or hyphens before the extension.
Transfer starts after approval. The client runs the script once all files arrive.
The renderer accepts inline GLSL starting with `#version` and files from this request.
The client deletes temporary files when the session ends.

~~~lua
local server = require("server")
onPlayerJoin(function(event)
    local source = [=[
        local player = require("player")
        registerWorldRenderer(function(ctx)
            assert(ctx.renderShader("sky", {source = "aurora.gif", layout = "repeat"}))
            assert(ctx.renderShader("world", {source = "twilight.fsh", condition = player.isSneaking}))
        end)
    ]=]
    local id = server.requestClientScript(event.player, "twilight", source,
        {"twilight.fsh", "aurora.gif"})
    if not id then print("Another client request is pending") end
end)
~~~

The sky animates continuously. Crouching enables the world effect. Stage tables
can also refer to uploaded files, for example `{vert = "pass.vsh", frag = "twilight.fsh"}`.
Shader files must contain UTF-8 GLSL starting with `#version` and fit within 1 MiB.
Supported extensions are .glsl, .frag, .fsh, .vert, .vsh, .geom, .gsh, .tesc, .tese,
.comp and .csh. GIFs can be up to 32 MiB with at most 4096 frames, 4096 pixels per
side and 16,777,216 total canvas pixels across frames. Both peers need this update.
## Player resource packs

Use `server.sendResourcePack(player, url [, options])` to request a resource pack for one online player. The player argument accepts a player entity, an online player name or a UUID string. The client downloads the ZIP directly from the supplied HTTP or HTTPS URL. Use a link to the ZIP itself, not a file sharing preview page. The archive should contain `pack.mcmeta` at its root.

```lua
local server = require("server")
local id = server.sendResourcePack("Alex", "https://example.com/arena.zip")
```

The result is a UUID string identifying this request, or `nil` if the player is unavailable. Each call creates a new ID. Keep the ID to match status events or remove the pack. A returned ID only confirms that the request was sent. The client may accept automatically, prompt or decline according to its settings. Wait for `SUCCESSFULLY_LOADED` before using pack-specific assets.

| Option | Default | Meaning |
| --- | --- | --- |
| `sha1` | `""` | Optional 40-character hexadecimal SHA-1 of the ZIP. Refresh it whenever the file changes. |
| `prompt` | `nil` | A string or text component shown when Minecraft asks the player to accept |
| `required` | `false` | Mark the pack as required in the Minecraft prompt. Declining a required pack can disconnect the player. |

You can also pass the SHA-1 string directly as the third argument. Invalid URLs and malformed hashes raise a Lua error. Calls run on the server thread. Use `server.runTask` when calling from a worker.

`server.removeResourcePack(player, id)` returns `true` when the removal packet was sent. Any server script can remove a pack sent through this API by passing its ID and the original player on the same connection. The script that sent the pack receives its status events. Other packs stay in place. Unloading the script requests removal of its active packs. Disconnecting clears the player's requests. The aliases are `pushResourcePack` and `popResourcePack`.

### Try the arena pack command

Replace the example URL, save the code as `<world>/neoscripts/scripts/resource_pack.lua` and run `/slua load resource_pack`. Run `/arenapack` as a player. Check the server log for [status events](events.md#resource-pack-status). Use `/arenapack remove` to remove the pack.

```lua
-- Replace this URL with a direct link to your resource pack ZIP.
local server = require("server")
local url = "https://example.com/arena.zip"
local packs = {}

registerResourcePackStatus(function(event)
    local key = event.player.uuid
    if packs[key] ~= event.id then return end
    print("Arena pack", key, event.status)
    if event.terminal and event.status ~= "SUCCESSFULLY_LOADED" then
        packs[key] = nil
    end
end)

registerCommand("arenapack", function(name, args, sender, ctx)
    local player = ctx.player
    if not player then ctx.reply("Players only.") return false end
    local key = player.uuid
    if args[1] and args[1] ~= "remove" then
        ctx.reply("Usage: /arenapack [remove]")
        return false
    end

    if packs[key] then
        server.removeResourcePack(player, packs[key])
        packs[key] = nil
    end
    if args[1] == "remove" then return end

    packs[key] = server.sendResourcePack(player, url, {
        prompt = "Use the arena textures for this match?",
        required = false
    })
    if not packs[key] then
        ctx.reply("Could not send the resource pack.")
        return false
    end
    ctx.reply("Resource pack requested.")
end)
```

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
