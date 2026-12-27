---
icon: bell
---

# Events

## Client script status

Use server.requestClientScript(player, name, source, assets?) to ask an online Neo Scripts client to run Lua source. For a batch, use `server.requestClientScripts(player, name, scripts, files?)`. The client returns one final status for the whole request. Files can include Lua modules, images, fonts and shaders. See the [Client scripts](client-scripts.md) page for accepted file types, transfer limits, policy behavior, and cleanup.

onClientScriptStatus(function(event) ... end) fires once in the script that created a request. The event has player, id, and status fields. Status values include accepted, declined, unavailable, timeout, busy, error, and disconnected.


## Book events

| Handler | When it runs |
| --- | --- |
| `onBookOpen` / `registerBookOpen` | Opening a book from a held item or through `server.openBook` |
| `onBookUpdate` / `registerBookUpdate` | Saving or signing a book |
| `onBookEdit` / `registerBookEdit` | Saving without signing, after BookUpdate |
| `onBookSign` / `registerBookSign` | Signing, after BookUpdate |

`onBookRead` aliases `onBookOpen`. Use `unregisterBookUpdate(callback)` to remove a handler. Pages are plain text indexed from 1. `event.text` joins pages with a newline. Other fields are `player`, `signed`, `author`, `title`, and `slot`. Virtual prompts also provide `tag` to the opening script and a numeric `id`.

```lua
registerBookUpdate(function(event)
    print(event.text)
    for index, page in ipairs(event.pages) do
        print(index, page)
    end
end)
```

Return `false` to cancel a normal save or signing operation. Return `{ pages = {"New page"} }` to replace pages, or `{ title = "New title" }` while signing. The server receives ordinary book edits after Minecraft filters the text. A virtual reply is delivered only to the requesting script. Treat all input as untrusted. Closing without submitting does not produce a save event.

## Damage, menus and chat

Use `registerEntityDamage(callback)` or `onEntityDamage(callback)`. Remove the same function with `unregisterEntityDamage(callback)`. The other events in this section follow the same naming convention.

The event runs for living entities before damage mitigation. Return a number or `{ damage = amount }` to replace incoming damage. Return `false`, `{ cancel = true }`, or `{ allow = false }` to cancel. Player victims also trigger `onPlayerDamage` with the adjusted amount.

`event.entity` is the victim. `event.player` is present for players. `event.source` identifies the damage type. `event.attacker` and `event.direct` are optional and can differ for projectiles.

```lua
registerEntityDamage(function(event)
    if event.source == "fall" then return false end
    if event.player then return { damage = event.damage * 0.5 } end
end)
```

### Closing a menu

Use `onBeforeInventoryClose` for container menus or `onBeforeChestClose`, `onBeforeAnvilClose`, `onBeforeHopperClose`, `onBeforeShulkerClose`, and `onBeforeSignClose` for individual screens. Return `false` to reject a user close request. The server reopens supported menus after the close packet. Forced closures and the player inventory cannot be vetoed.

Use `onInventoryClose`, `onChestClose`, `onAnvilClose`, `onHopperClose`, `onShulkerClose` and `onSignClose` for notifications. These cannot undo the closure. Menus provide `player`, `containerId` and `type`. Chest events include other menus with the same layout. Signs provide `player`, four `lines`, and for script prompts `id` and `tag`. A sign close is detected only when the server receives the submitted text.

```lua
onBeforeSignClose(function(event)
    if event.lines[1] == "" then return false end
    return { lines = { string.upper(event.lines[1]), event.lines[2], event.lines[3], event.lines[4] } }
end)
```

### Messages

`onPlayerChat` and `onPlayerCommand` receive `player` and `message`. Return `false` to cancel. Return a string or `{ message = "..." }` to replace displayed chat text. Signed commands support cancellation only.

### Gameplay

`onPlayerGameModeChange` accepts `gamemode`, `onPlayerHungerChange` accepts `value`, and `onPlayerSneak` and `onPlayerSprint` accept `active` in the returned table. These events also accept `false`. `onPlayerTeleport`, `onPlayerChangeWorld`, `onPlayerPickupItem`, `onPlayerConsumeItem`, `onBlockPlace` and `onExplosion` support cancellation.

Return `{ to = vector }` from a teleport handler to replace the target vector, or `{ radius = 3 }` from `onExplosion` to change the radius. Return `false` from `onPlayerDeath` to keep the player alive with one health point. To allow death while preserving items and XP, use the following handler. A string replaces the death message and `false` hides it.

```lua
onPlayerDeath(function(event)
    return { keepInventory = true, keepExperience = true, deathMessage = false }
end)
```

Notifications include `onPlayerKill`, `onPlayerRespawn`, `onPlayerJump`, `onEntityDeath`, `onEntitySpawn`, and `onProjectileHit`.

## Registration Functions

### `registerUnloadCallback(function)`

Registers a callback when the script is unloaded.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerUnloadCallback(function()
    print("Script unloaded")
end)
```

### Cancellable inventory events

Return **`false`** to cancel a player action before the server applies it. The server sends the inventory state back to the client. A handler that returns nothing or `true` allows the action unless another handler vetoes it.

Each event includes `player`, `world`, `containerId` and `action`. In a [LuaContainer menu](containers.md), `event.container` is the same object returned by `server.openContainer`. In ordinary inventories it is `nil`. Stack fields contain copies and are `nil` for empty stacks. Slot numbers are zero-based menu indices. The same number can refer to different slots in a chest and the player inventory.

| Register | Unregister |
| --- | --- |
| `registerSlotClick(fn)` | `unregisterSlotClick(fn)` |
| `registerItemMove(fn)` | `unregisterItemMove(fn)` |
| `registerItemDrop(fn)` | `unregisterItemDrop(fn)` |

The register and unregister names also accept a `Callback` suffix. Unregister with the same function reference. These events cover player requests. They do not monitor changes made by hoppers, commands or other server code.

#### `registerSlotClick(function(event))`

Runs before the move or drop handler for a menu click. Cancelling the click skips the other handlers for that request. The event includes `slot`, `button`, numeric `clickType`, `item` in the slot and `carried` on the cursor. Slot `-999` represents a click outside the menu.

Actions include `PICKUP`, `QUICK_MOVE`, `SWAP`, `CLONE`, `THROW`, `QUICK_CRAFT` and `PICKUP_ALL`. Creative inventory writes use `CREATIVE_SET`, with `button` and `clickType` set to `-1` and the proposed stack in `carried`. Creative clients can send separate requests for each slot.

```lua
registerSlotClick(function(event)
    if event.containerId == 0 and event.slot == 36 then
        return false
    end
end)
```

#### `registerItemMove(function(event))`

Reports the attempted transfer with `fromSlot`, `toSlot`, `item`, `target` and `button`. Stack sizes are the values before the transfer. Vanilla determines the final amounts. The cursor is `-1` and `-2` means an automatic or unavailable slot.

A normal move takes two actions, first from a slot to the cursor, then from the cursor to another slot. Shift-click uses `QUICK_MOVE` with an automatic destination. Dragging uses `QUICK_CRAFT` for each selected slot. Swaps use `SWAP` or `SWAP_ITEM_WITH_OFFHAND`. Double-click collection uses `PICKUP_ALL` with the cursor stack as the item to collect.

```lua
registerItemMove(function(event)
    if event.action == "QUICK_MOVE" or event.toSlot == 36 then
        return false
    end
end)
```

#### `registerItemDrop(function(event))`

Reports `item`, `count`, `wholeStack` and the source `slot`. Actions include `DROP_ITEM` (Q), `DROP_ALL_ITEMS` (Ctrl+Q), `THROW` from a menu slot, `OUTSIDE` from the cursor and `CREATIVE_DROP`. Creative slot changes and drops arrive separately, so cancelling a drop does not undo a previous slot change.

```lua
local function preventDrops(event)
    print(event.player, event.action, event.count)
    return false
end

registerItemDrop(preventDrops)
-- unregisterItemDrop(preventDrops)
```

### Anvil events

These cancellable server events work in ordinary anvils and [LuaContainer anvils](containers.md#anvils). Each callback receives `player`, `world`, `containerId`, `action`, `name`, `item` (left input) and `material` (right input). Stack fields are copies or `nil`. The `container` field holds the LuaContainer or `nil` for an ordinary anvil.

| Register | Unregister |
| --- | --- |
| `registerAnvilRename(fn)` | `unregisterAnvilRename(fn)` |
| `registerAnvilResult(fn)` | `unregisterAnvilResult(fn)` |
| `registerAnvilEnchant(fn)` | `unregisterAnvilEnchant(fn)` |

The register and unregister names also support a `Callback` suffix. Returning `false` vetoes the request. The server resynchronizes the menu.

#### Name edits

`registerAnvilRename` runs before Minecraft applies a changed name. `previousName` contains the last accepted text. `name` contains the proposed text after Minecraft's character filter. An empty string can clear a name. The action is `RENAME`. This callback can run on each keystroke or when an input changes. Do not treat it as a completed transaction.

```lua
registerAnvilRename(function(event)
    if event.name:find("[<>]") then return false end
end)
```

#### Result attempts

`registerAnvilResult` runs when the player tries to take a nonempty output. It includes `result`, `cost` in levels, `slot` (2), `button` and the inventory action, such as `PICKUP` or `QUICK_MOVE`. Use this event to confirm a text prompt. It runs after the slot click and before the book check. Cancelling it prevents the book event. Minecraft may still reject an allowed request, for example if the player lacks XP.

#### Book enchantments

`registerAnvilEnchant` runs before taking a result that adds or upgrades an enchantment from a book. Returning `false` prevents consumption of the inputs and XP for that request. It includes all result fields plus the following.

| Field | Meaning |
| --- | --- |
| `book` | Copy of the enchanted book in slot 1 |
| `enchantments` | Map of all enchantment IDs to levels on the proposed result |
| `changes` | Map of enchantments added or improved by this book to their resulting levels |

```lua
registerAnvilEnchant(function(event)
    local sharpness = event.changes["minecraft:sharpness"]
    if sharpness and sharpness > 3 then return false end
end)
```

### Player join and leave

`registerPlayerJoin(fn)` runs when a player enters the server. `registerPlayerLeave(fn)` runs when the connection ends, including kicks. `registerPlayerQuit` is an alias for the leave event. These are notifications. Returning `false` does not cancel login or logout. A respawn or dimension change does not count as a new connection.

Both callbacks receive a table with `player` ([Entity](/common/datatypes/entity.md)), `world` ([World](world.md)), `name` and `uuid` (strings). Use the UUID for session state. On leave, clean up stored data rather than sending packets to the departing player. Loading a script does not replay joins for players already online. Use `server.getOnlinePlayers()` for those players.

| Subscribe | Unsubscribe with the same function |
| --- | --- |
| `registerPlayerJoin`, `registerPlayerJoinCallback` | `unregisterPlayerJoin`, `unregisterPlayerJoinCallback` |
| `registerPlayerLeave`, `registerPlayerLeaveCallback` | `unregisterPlayerLeave`, `unregisterPlayerLeaveCallback` |
| `registerPlayerQuit`, `registerPlayerQuitCallback` | `unregisterPlayerQuit`, `unregisterPlayerQuitCallback` |

This example offers a [resource pack](server.md#player-resource-packs) on join. Set the ZIP URL, save it as `join_pack.lua` and run `/slua load join_pack` before connecting.

```lua
-- Replace this URL with a direct link to your resource pack ZIP.
local server = require("server")
local url = "https://example.com/arena.zip"
local requests = {}

registerPlayerJoin(function(event)
    print(event.name .. " joined")
    requests[event.uuid] = server.sendResourcePack(event.player, url, {
        prompt = "Use the arena textures?",
        required = false
    })
end)

registerResourcePackStatus(function(event)
    local key = event.player.uuid
    if requests[key] ~= event.id then return end
    if event.status == "SUCCESSFULLY_LOADED" then
        event.world.playSoundFor(event.player, "minecraft:entity.player.levelup", 60)
    end
    if event.terminal then requests[key] = nil end
end)

registerPlayerLeave(function(event)
    requests[event.uuid] = nil
    print(event.name .. " left")
end)
```

### Client script status

`registerClientScriptStatus(callback)` reports answers to `server.requestClientScript` and `server.requestClientScripts` calls made by the same server script. The callback receives `player`, request `id` and one of `accepted`, `declined`, `unavailable`, `timeout`, `busy`, `error` or `disconnected`. `accepted` means the client reports that the Lua source ran successfully. This event is informational. Returning `false` has no effect.
### Resource pack status

`registerResourcePackStatus(callback)` reports client responses for [resource packs requested by this script](server.md#player-resource-packs). The alias is `registerResourcePackStatusCallback`. To unsubscribe, pass the same function to `unregisterResourcePackStatus` or `unregisterResourcePackStatusCallback`.

The callback receives `player`, `world`, the request UUID string `id`, the uppercase `status` and a boolean `terminal`. This event is informational. Returning `false` has no effect.

| Status | Meaning |
| --- | --- |
| `ACCEPTED` | The client agreed to the request. |
| `DOWNLOADED` | The file was downloaded. Loading is still in progress. |
| `SUCCESSFULLY_LOADED` | The client reports that it applied the pack. |
| `DECLINED` | The player or client settings declined the request. |
| `INVALID_URL`, `FAILED_DOWNLOAD`, `FAILED_RELOAD`, `DISCARDED` | The request failed or was discarded. |

Only `ACCEPTED` and `DOWNLOADED` are intermediate statuses. A disconnect or explicit removal may end the request without a final callback.

### Virtual sign responses

`registerSignUpdate(fn)` receives one response per submitted [virtual sign](server.md#virtual-sign-input) opened by this script. Aliases include `registerSignSubmit` and `registerSignUpdateCallback`. Use `unregisterSignUpdate(fn)` to remove the handler. Ordinary sign edits do not trigger this event.

| Field | Meaning |
| --- | --- |
| `player`, `world` | Responding player and current server world |
| `lines` | Four strings, indexed from 1 to 4, including blank lines |
| `id` | Numeric ID returned by `server.openSign` |
| `tag` | Optional server-side value supplied when opening the editor |

The server matches the player and virtual sign before dispatch. The prompt is consumed before handlers run. A handler can open another prompt. Returning `false` has no effect on a response. Timeouts and disconnects produce no response.

### Server entity events

Each event includes `entity` and `world`. Equipment and effect notifications compare snapshots at the end of each server tick. The first observation establishes a baseline. Changes that revert within a tick may be missed. Only the server movement event is cancellable.

| Register | Unregister |
| --- | --- |
| `registerEntityMove(fn)` | `unregisterEntityMove(fn)` |
| `registerEntityEquipmentUpdate(fn)` | `unregisterEntityEquipmentUpdate(fn)` |
| `registerEntityEffectUpdate(fn)` | `unregisterEntityEffectUpdate(fn)` |

The register and unregister names also accept a `Callback` suffix, for example `registerEntityMoveCallback(fn)`. Unregister with the same function reference.

#### `registerEntityMove(function(event))`

Player movement packets are checked before the server applies the step. Returning **`false`** cancels the move and synchronizes the player's position. Turning in place is allowed. A player can send multiple movement requests in one tick. The `player` field is present for server players. The `from` and `to` vectors contain the previous and proposed coordinates.

Other movement, including same-world teleports and mob movement, is checked at the end of the tick. A veto restores the last observed position and clears velocity. This correction cannot undo other effects that already happened during that tick. A dimension change starts a new position baseline.

```lua
local frozen = {}

local function freeze(player)
    frozen[player.uuid] = true
end

local function unfreeze(player)
    frozen[player.uuid] = nil
end

registerEntityMove(function(event)
    if event.player and frozen[event.player.uuid] then
        return false
    end
end)

-- Call freeze(player) or unfreeze(player) from another server handler.
```

#### `registerEntityEquipmentUpdate(function(event))`

Fires once per changed equipment slot on a living entity. The event includes `slot` (for example `MAINHAND` or `HEAD`), and copies of the old and new item stacks in `previous` and `item`.

```lua
registerEntityEquipmentUpdate(function(event)
    print(event.entity, event.slot, event.previous, event.item)
end)
```

#### `registerEntityEffectUpdate(function(event))`

Reports `action` (`"added"`, `"updated"` or `"removed"`), `type` (effect identifier), `amplifier` and `duration` in ticks. Removal reports the last observed values. Normal countdown is ignored.

```lua
registerEntityEffectUpdate(function(event)
    print(event.entity, event.type, event.action, event.amplifier, event.duration)
end)
```

### `registerServerTick(function)`

Registers a post-tick handler for the whole server. Alias of `registerServerTickPost`.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
local tick = 0
registerServerTick(function()
    tick = tick + 1
end)
```

### `registerServerTickPre(function)`

Registers a pre-tick handler for the whole server.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerServerTickPre(function()
    -- runs before main tick
end)
```

### `registerServerTickPost(function)`

Registers a post-tick handler for the whole server.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerServerTickPost(function()
    -- runs after main tick
end)
```

### `registerServerWorldTick(function(world))`

Registers a pre-tick handler for each world (level). Alias of `registerServerWorldTickPre`.

**Parameters:**
* `function` (function ([World](/server/world.md))).

**Example Usage:**
```lua
registerServerWorldTick(function(world)
    print(world.getDimension())
end)
```

### `registerServerWorldTickPre(function(world))`

Registers a pre-tick handler for each world (level).

**Parameters:**
* `function` (function ([World](/server/world.md))).

**Example Usage:**
```lua
registerServerWorldTickPre(function(world)
    -- runs before main world tick
end)
```

### `registerServerWorldTickPost(function(world))`

Registers a post-tick handler for each world (level).

**Parameters:**
* `function` (function ([World](/server/world.md))).

**Example Usage:**
```lua
registerServerWorldTickPost(function(world)
    -- runs after main world tick
end)
```

### `registerServerStoppingCallback(function(world))`

Registers a callback that fires when the server (or world) is shutting down, **before** the worlds are unloaded - all levels are still loaded and accessible. Called once per loaded world.

Also unregistered with `unregisterServerStoppingCallback`.

**Parameters:**
* `function` (function ([World](/server/world.md))).

**Example Usage:**
```lua
registerServerStoppingCallback(function(world)
    print("Shutting down " .. world.getDimension() .. ", saving state...")
end)

registerUnloadCallback(function()
    print("Script unloaded")
end)
```

### `registerServerStartedCallback(function)`

Registers a callback that fires once after the server has **fully started** - all worlds are loaded and autoload scripts have been executed. Also unregistered with `unregisterServerStartedCallback`.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerServerStartedCallback(function()
    print("Server is fully loaded!")
end)
```

### `registerWorldLoadedCallback(function(world))`

Registers a callback that fires when a world (level) is fully loaded. Called once for every dimension right after the server has fully started.

Also unregistered with `unregisterWorldLoadedCallback`.

**Parameters:**
* `function` (function ([World](/server/world.md))).

**Example Usage:**
```lua
registerWorldLoadedCallback(function(world)
    print("World loaded: " .. world.getDimension())
end)
```

### `registerSluaInvokeCallback(function(info))`

Registers a callback that fires when this script is started through the `/slua load` or `/slua toggle` command.

Also unregistered with `unregisterSluaInvokeCallback`.

**Parameters:**
* `function` (function (info)).
  * `info` (table).
    * `command` (string) - `"load"` or `"toggle"`.
    * `was_loaded` (boolean) - for `load`: whether the script was restarted (was already loaded).
    * `executor` (string) - name of the source that ran the command.

**Example Usage:**
```lua
registerSluaInvokeCallback(function(info)
    print("Invoked via /slua " .. info.command .. " by " .. info.executor)
end)
```

---

## Interaction Callbacks

All interaction callbacks receive a single table argument with event data.

Common table fields:

* `player` ([entity](/common/datatypes/entity.md)) - Player who triggered the event.
* `world` ([World](/server/world.md)) - World where the event happened.
* `hand` (string) - `MAIN_HAND` or `OFF_HAND` (if present).

Cancellable callbacks stop the action when returning `false`.

### `registerAttackBlockCallback(function(table))`

Registers a block attack (left click) event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `blockpos` ([BlockPos](/common/datatypes/blockPos.md)), `direction` ([Direction](/common/datatypes/direction.md)).

**Example Usage:**
```lua
registerAttackBlockCallback(function(data)
    print("Attacked block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    return true -- return false to cancel
end)
```

### `registerUseBlockCallback(function(table))`

Registers a block use event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `blockpos`, `direction`.

**Example Usage:**
```lua
registerUseBlockCallback(function(data)
    print("Used block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    return true -- return false to cancel
end)
```

### `registerUseItemOnBlockCallback(function(table))`

Registers an item use on block event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `item` ([Item](/common/datatypes/item.md)), `blockpos`, `blockstate` ([Block](/common/datatypes/block.md)).

**Example Usage:**
```lua
registerUseItemOnBlockCallback(function(data)
    if data.item then
        print("Used item:", data.item.name)
    end
    return true -- return false to cancel
end)
```

### `registerUseWithoutItemCallback(function(table))`

Registers a block use without item event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `blockpos`, `blockstate`.

**Example Usage:**
```lua
registerUseWithoutItemCallback(function(data)
    print("Used block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    return true -- return false to cancel
end)
```

### `registerBreakBlockBeforeCallback(function(table))`

Registers an event before a block is broken. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `blockpos`, `blockstate`, `blockentity` ([Block entity](/common/datatypes/blockEntity.md)).

**Example Usage:**
```lua
registerBreakBlockBeforeCallback(function(data)
    print("Breaking block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    return true -- return false to cancel
end)
```

### `registerBreakBlockAfterCallback(function(table))`

Registers an event after a block was broken.

**Parameters:**
* `function` (function (table)).

Table fields: same as [before break](#registerbreakblockbeforecallback-function-table).

**Example Usage:**
```lua
registerBreakBlockAfterCallback(function(data)
    print("Broken block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
end)
```

### `registerBreakBlockCancelCallback(function(table))`

Registers an event when breaking a block was cancelled.

**Parameters:**
* `function` (function (table)).

Table fields: same as [before break](#registerbreakblockbeforecallback-function-table).

**Example Usage:**
```lua
registerBreakBlockCancelCallback(function(data)
    print("Break cancelled at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
end)
```

### `registerAttackEntityCallback(function(table))`

Registers an entity attack event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `entity` ([Entity](/common/datatypes/entity.md)), `hit_pos` ([Vector3](/common/datatypes/vector3.md)).

**Example Usage:**
```lua
registerAttackEntityCallback(function(data)
    print("Attacked entity:", data.entity.name)
    return true -- return false to cancel
end)
```

### `registerUseEntityCallback(function(table))`

Registers an entity use event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `entity`, `hit_pos`.

**Example Usage:**
```lua
registerUseEntityCallback(function(data)
    print("Used entity:", data.entity.name)
    return true -- return false to cancel
end)
```

### `registerUseItemCallback(function(table))`

Registers an item use event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `item`.

**Example Usage:**
```lua
registerUseItemCallback(function(data)
    if data.item then
        print("Used item:", data.item.name)
    end
    return true -- return false to cancel
end)
```

### `registerUseItemOnCallback(function(table))`

Registers an item use on block event (item context). Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `world`, `hand`, `item`, `blockpos`, `direction`.

**Example Usage:**
```lua
registerUseItemOnCallback(function(data)
    print("Direction:", data.direction)
    return true -- return false to cancel
end)
```

### `registerPickItemFromBlockCallback(function(table))`

Registers a pick block event. Return an item stack to override the picked item.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `blockpos`, `blockstate`, `include_data` (boolean).

**Example Usage:**
```lua
registerPickItemFromBlockCallback(function(data)
    print("Picked block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
end)
```

### `registerPickItemFromEntityCallback(function(table))`

Registers a pick entity event. Return an item stack to override the picked item.

**Parameters:**
* `function` (function (table)).

Table fields: `player`, `entity`, `include_data` (boolean).

**Example Usage:**
```lua
registerPickItemFromEntityCallback(function(data)
    print("Picked entity:", data.entity.name)
end)
```

---

## Server Message Callbacks

All server message callbacks receive a single table argument with event data.
`LuaEntity` and `LuaComponent` objects are created once per event and shared across all callbacks - modifications in one callback are visible to subsequent callbacks.

### `registerMessageDecoratorContentCallback(function(table))`

Registers a callback for the **Content Phase** of chat message decorators. Use this when the decorator modifies the text content of the message.

Return a `Component` to modify the message, or `nil` to pass through unchanged.

**Parameters:**
* `function` (function (table)).

Table fields:
* `sender` ([Entity](/common/datatypes/entity.md)?) - The message sender (may be nil for system messages). Use `sender.name` for player name.
* `message` ([Component](/common/datatypes/component.md)) - Shared message component. Modifications affect all subsequent callbacks.
* `message_raw` (Component) - The original vanilla component (read-only).

**Example Usage:**
```lua
registerMessageDecoratorContentCallback(function(data)
    if data.sender then
        local name = data.sender.name
        data.message:prepend("[" .. name .. "] ")
    end
    return data.message
end)
```

### `registerMessageDecoratorStylingCallback(function(table))`

Registers a callback for the **Styling Phase** of chat message decorators. Use this when the decorator only modifies styling (color, formatting) with the text content intact.

Return a `Component` to modify the message, or `nil` to pass through unchanged.

**Parameters:**
* `function` (function (table)).

Table fields:
* `sender` ([Entity](/common/datatypes/entity.md)?) - The message sender.
* `message` ([Component](/common/datatypes/component.md)) - Shared message component.
* `message_raw` (Component) - The original vanilla component (read-only).

**Example Usage:**
```lua
registerMessageDecoratorStylingCallback(function(data)
    if data.sender and data.sender.custom_name and data.sender.custom_name:find("Admin") then
        data.message:setColor("#FFD700") -- gold color for admins
    end
    return data.message
end)
```

### `registerAllowChatMessageCallback(function(table))`

Registers a callback to allow or block chat messages sent by players (from GUI or commands like `/msg`, `/say`, `/tellraw`).

Return `false` to block the message (prevents broadcast and `CHAT_MESSAGE` event). Called only if `ALLOW_COMMAND_MESSAGE` didn't block it first.

**Parameters:**
* `function` (function (table)).

Table fields:
* `player` ([Entity](/common/datatypes/entity.md)) - The player who sent the message.
* `message` ([Component](/common/datatypes/component.md)) - The decorated message content.
* `chat_message` ([Component](/common/datatypes/component.md)) - Same as `message`.
* `bound_chat_type` (string) - Chat type bound info.

**Example Usage:**
```lua
registerAllowChatMessageCallback(function(data)
    if data.player.name == "Spammer" then
        return false -- block
    end
    return true -- allow
end)
```

### `registerAllowGameMessageCallback(function(table))`

Registers a callback to allow or block game messages (death messages, join/leave messages, advancement messages).

Return `false` to block the message (prevents broadcast and `GAME_MESSAGE` event).

**Parameters:**
* `function` (function (table)).

Table fields:
* `server` ([Server](/server/server.md)) - The server instance.
* `message` ([Component](/common/datatypes/component.md)) - The game message.
* `overlay` (boolean) - Whether the message is an overlay (action bar).

**Example Usage:**
```lua
registerAllowGameMessageCallback(function(data)
    if data.overlay then
        return false -- hide action bar messages
    end
    return true
end)
```

### `registerAllowCommandMessageCallback(function(table))`

Registers a callback to allow or block command messages (from `/me`, `/say`, `/tellraw`, etc. - not `/msg`).

Return `false` to block the message (prevents broadcast and `COMMAND_MESSAGE` event). If allowed, `ALLOW_CHAT_MESSAGE` and `CHAT_MESSAGE` events will also fire.

**Parameters:**
* `function` (function (table)).

Table fields:
* `source` ([Entity](/common/datatypes/entity.md)?) - Command source entity (may be nil for console/command block).
* `message` ([Component](/common/datatypes/component.md)) - The decorated message content.
* `chat_message` ([Component](/common/datatypes/component.md)) - Same as `message`.
* `bound_chat_type` (string) - Chat type bound info.

**Example Usage:**
```lua
registerAllowCommandMessageCallback(function(data)
    if data.source and data.source.name == "Console" then
        return false -- block console commands
    end
    return true
end)
```

### `registerChatMessageCallback(function(table))`

Registers a callback fired when a chat message is broadcast to all players. Not called if message was blocked by `ALLOW_CHAT_MESSAGE`.

**Parameters:**
* `function` (function (table)).

Table fields:
* `player` ([Entity](/common/datatypes/entity.md)) - The player who sent the message.
* `message` ([Component](/common/datatypes/component.md)) - The decorated message content.
* `chat_message` ([Component](/common/datatypes/component.md)) - Same as `message`.
* `bound_chat_type` (string) - Chat type bound info.

**Example Usage:**
```lua
registerChatMessageCallback(function(data)
    print("Chat:", data.player.name, "->", data.message:getString())
    -- Log to Discord, database, etc.
end)
```

### `registerGameMessageCallback(function(table))`

Registers a callback fired when a game message is broadcast to all players. Not called if message was blocked by `ALLOW_GAME_MESSAGE`.

**Parameters:**
* `function` (function (table)).

Table fields:
* `server` ([Server](/server/server.md)) - The server instance.
* `message` ([Component](/common/datatypes/component.md)) - The game message.
* `overlay` (boolean) - Whether the message is an overlay.

**Example Usage:**
```lua
registerGameMessageCallback(function(data)
    if data.overlay then
        return -- ignore action bar
    end
    print("Game:", data.message:getString())
end)
```

### `registerCommandMessageCallback(function(table))`

Registers a callback fired when a command message is broadcast (from `/me`, `/say`, `/tellraw`). Fires before `ALLOW_CHAT_MESSAGE` and `CHAT_MESSAGE`.

**Parameters:**
* `function` (function (table)).

Table fields:
* `source` ([Entity](/common/datatypes/entity.md)?) - Command source entity.
* `message` ([Component](/common/datatypes/component.md)) - The decorated message content.
* `chat_message` ([Component](/common/datatypes/component.md)) - Same as `message`.
* `bound_chat_type` (string) - Chat type bound info.

**Example Usage:**
```lua
registerCommandMessageCallback(function(data)
    local src = data.source and data.source.name or "Console"
    print("Command msg from", src, ":", data.message:getString())
end)
```

### `registerPacket(channel, function(player, data))`

Custom packets from client → server (`neoscripts:lua_packet`). Dispatched via `packets` lib (`packets.sendToServer`). Use `"*"` to listen all channels.

**Aliases:** `registerCustomPacket`, `registerClientPacket`, `registerServerPacket`.

**Parameters:**
* `channel` (string) — packet name, e.g. `"balance"`
* `function` (function (player, data)) — `player` is [Entity](../common/datatypes/entity.md) (`ServerPlayer`), `data` is Lua value decoded from JSON. For wildcard `"*"`, signature is `function(player, channel, data)`.

**Example Usage:**
```lua
local packets = require("packets")

registerPacket("balance", function(player, data)
    print("balance request from", player.name, data)
    packets.sendToClient(player, "balance", {value = 12345})
    -- broadcast: packets.sendToClient("balance", {value=1})
end)

registerPacket("*", function(player, channel, data)
    print("any packet", channel, "from", player.name)
end)

-- unregister later
-- unregisterPacket("balance", myCallback)
-- aliases: unregisterCustomPacket, unregisterClientPacket, unregisterServerPacket
```

**Sending (server→client):**
```lua
packets.sendToClient(player, "balance", {value=10})
packets.sendToClient("balance", data) -- broadcast
packets.broadcast("balance", data)     -- alias
packets.balance:sendToClient(player, 10)
```

See [Packets lib](../common/libs/packets.md).

---

## Unregistration Functions

Each registration function has a corresponding unregister function (`unregister...`) that removes a specific callback.

The mod itself unregisters all hooks on unload.

**List:** `unregisterUnloadCallback`, `unregisterServerTick`, `unregisterServerTickPre`, `unregisterServerTickPost`, `unregisterServerWorldTick`, `unregisterServerWorldTickPre`, `unregisterServerWorldTickPost`, `unregisterAttackBlockCallback`, `unregisterUseBlockCallback`, `unregisterUseItemOnBlockCallback`, `unregisterUseWithoutItemCallback`, `unregisterBreakBlockBeforeCallback`, `unregisterBreakBlockAfterCallback`, `unregisterBreakBlockCancelCallback`, `unregisterAttackEntityCallback`, `unregisterUseEntityCallback`, `unregisterUseItemCallback`, `unregisterUseItemOnCallback`, `unregisterPickItemFromBlockCallback`, `unregisterPickItemFromEntityCallback`, `unregisterMessageDecoratorContentCallback`, `unregisterMessageDecoratorStylingCallback`, `unregisterAllowChatMessageCallback`, `unregisterAllowGameMessageCallback`, `unregisterAllowCommandMessageCallback`, `unregisterChatMessageCallback`, `unregisterGameMessageCallback`, `unregisterCommandMessageCallback`, `unregisterPacket`, `unregisterCustomPacket`, `unregisterClientPacket`, `unregisterServerPacket`.

**Example Usage:**
```lua
local myCallback = registerServerTick(function()
    print("tick")
end)
-- Later:
unregisterServerTick(myCallback)
```
