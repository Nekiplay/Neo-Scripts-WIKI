---
icon: bell
---

# Events

## Boss bars, sidebar and player list

Load `examples/client/aurora_hud.lua` in a world. It uses `require("player").getBossBar()` for progress, colors and segment counts. The sidebar panel shows the current objective. Hold the configured player-list key (normally Tab) to switch to a roster with skin heads and latency.

Inside `onHudRender`, call `e.getSidebar()` to read the active team sidebar or the general sidebar. The result is nil without an objective. Its `title` and up to 15 sorted `rows` use the server's formatting. Each row has `name` and `score` strings. A hidden number produces an empty score.

`e.getTabPlayers()` returns nil unless the list key is down and no screen is open. Use `name` for the formatted label, `profileName` for skin lookup, `showHat` for the outer layer and `latency` for ping in milliseconds. Aurora draws both layers in Lua.

```lua
local textures = require("textures")
onHudRender(function(e)
    local players = e.getTabPlayers()
    if not players or #players == 0 then return end
    e.hide("tab")
    for i, p in ipairs(players) do
        local x = 8 + math.floor((i-1)/20)*130
        local y = 8 + ((i-1)%20)*11
        local skin = textures.skin(p.profileName)
        if skin then
            e.renderer.renderTexture(skin, x, y, 9, 9, 8/64, 8/64, 16/64, 16/64)
            if p.showHat then
                e.renderer.renderTexture(skin, x, y, 9, 9, 40/64, 8/64, 48/64, 16/64)
            end
        end
        e.renderer.renderText(x+12, y, p.name, 240, 248, 255, 255, true)
    end
end)
```

## HUD visibility

### Status effects

Use `e.hide("effects")` to replace the entire vanilla HUD panel, or call `e.hideEffect(id)` for one effect per frame. An omitted namespace defaults to `minecraft`. This changes HUD rendering only. The effect remains active, and inventory icons are unaffected.

```lua
local player = require("player")
onHudRender(function(e)
    e.hideEffect("minecraft:speed")
    for _, effect in ipairs(player.entity.active_effects or {}) do
        if effect.type == "minecraft:speed" and effect.showIcon then
            local r = e.renderer
            r.renderSprite("minecraft:mob_effect/speed", 8, 8, 16, 16)
            r.renderText(28, 12, effect.name .. " " .. (effect.amplifier + 1), 96, 235, 202, 255, true)
        end
    end
end)
```

Aurora draws its own list. Set `local mutedEffects = { ["minecraft:night_vision"] = true }` in `examples/client/aurora_hud.lua` to omit that effect from the custom list.

Use `e.heldItem` (a copy of the main-hand stack), `e.actionBar` (formatted text) and `e.actionBarTicks` (remaining ticks) for custom rendering. They are nil when absent and remain available when hidden. `e.firstPerson` reports the camera perspective. See `examples/client/custom_hud_labels.lua` for a custom icon and fading text.

```lua
onHudRender(function(e)
    e.hide("itemname")
    e.hide("actionbar")
    local r = e.renderer
    if e.heldItem then r.renderItemStack(8, 8, e.heldItem, 1, nil, false) end
    if e.actionBar then r.renderText(8, 30, e.actionBar, 255, 255, 255, 255, true) end
end)
```


Call `e.pinItemName(70)` inside `onHudRender` to keep the main-hand name visible above a custom HUD. The argument sets the distance in GUI pixels from the bottom to the top of the last line (default 70). Long names wrap upward and the action bar moves above them. An empty hand restores normal spacing. Hiding `itemname` or `all` overrides pinning.

Use `onHudRender` to draw before the vanilla HUD. Each `e.hide` applies for one frame. Requests from all scripts combine. Stop calling it to restore an element.

```lua
onHudRender(function(e)
    e.hide("jumpbar") -- Horse jump charge
    e.hide("locator")
    e.hide("xpbar") -- Includes the level number
    e.renderer.renderText(8, 8, "LV " .. e.level, 96, 235, 202, 255, true)
end)
```

Use `e.hide("all")` for every supported element. Other mods may draw independently.

* Player and mounts — `health`, `hunger`, `armor`, `air`, `mount` (mount health), `jumpbar`, `effects`
* Bars — `hotbar`, `xpbar`, `xplevel` (number only), `locator`, `bossbar`, `spectator`
* Information — `scoreboard`, `tab`, `chat`, `title`, `actionbar`, `itemname`, `crosshair`, `debug`, `subtitles`, `saving`, `demo`
* Overlays — `camera` (group), `textures`, `spyglass`, `vignette`, `portal`, `confusion`, `sleep`

Read `health`, `maxHealth`, `absorption`, `hunger`, `armor`, `xp` (0–1) and `level` on the event. Use `renderer` only inside the callback. See `examples/client/aurora_hud.lua` for custom bars. Remove a callback with `unregisterHudRender(callback)`.

## Keybind presses

`onKeybindPress(callback)` and `registerKeybindPress(callback)` match the current Minecraft controls on keyboard or mouse press. They work with screens open and follow rebinding. Releases and auto-repeat do not fire the event. Return `false` or `{cancel = true}` to consume the press before Minecraft handles it. If several bindings share an input, all matching callbacks run and cancellation applies to the whole press.

| Field | Meaning |
| --- | --- |
| `name` | Binding ID such as `key.drop`, `key.inventory` or `key.jump` |
| `key` | Localized label of the assigned key or button |
| `mouse` | True for mouse buttons |
| `ctrl`, `shift`, `alt` | Modifier states |
| `mouseX`, `mouseY` | GUI cursor coordinates |
| `screen` | Simple screen class name or nil during gameplay |

```lua
-- Load in a world. Press the bound Drop key (default Q) with no GUI open.
-- The console shows the binding and the item stays in your hand.
local function preventDrop(e)
    if e.name == "key.drop" and not e.screen then
        print("Blocked " .. e.name .. " (" .. e.key .. ")")
        return false
    end
end
onKeybindPress(preventDrop)
-- unregisterKeybindPress(preventDrop)
```

Remove a handler with `unregisterKeybindPress(callback)`. The registration and removal forms ending in `Callback` are also available.

## Screen rendering

Use `registerScreenRender(callback)` or `onScreenRender(callback)` to run a client handler before Minecraft draws a screen each frame. Return `false` or `{cancel = true}` to skip the screen, its background, tooltips and script buttons for that frame. Returning nothing allows normal rendering unless another handler cancels it.

**The screen stays open and can still receive input.** Press Esc to close a hidden chest. This event does not control the in-game HUD.

| Field | Meaning |
| --- | --- |
| `event.renderer` | 2D renderer for this callback only |
| `event.mouseX`, `event.mouseY` | Cursor position in GUI coordinates |
| `event.isCurrent()` | Whether this exact screen is still open. Save the function to guard later mouse input. |
| `event.screen` | Simple class name such as `InventoryScreen`, `PauseScreen` or `ContainerScreen` |
| `event.className` | Fully qualified screen class name |
| `event.title` | Plain text title in the client language, including custom chest names |
| `event.container` | True for inventory and container screens |
| `event.inventory` | True for the player inventory in survival and creative modes |
| `event.chest` | True for chest menus, including double chests and server menus backed by `ChestMenu` |

```lua
-- Load as a client script. Rename a chest to Hidden Shop in an anvil,
-- place it and open it. Its screen stays invisible until you close it with Esc.
-- Other chests remain visible. Input still works, so avoid clicking hidden slots.
-- Enable individual rules below to hide other interfaces.
local hideInventory = false
local hideAllContainers = false
local hiddenScreens = { CraftingScreen = false, FurnaceScreen = false, AnvilScreen = false }

local function beforeScreen(event)
    if hideInventory and event.inventory then return false end
    if hideAllContainers and event.container then return false end
    if hiddenScreens[event.screen] then return false end
    if event.chest and event.title == "Hidden Shop" then
        return false
    end
end

registerScreenRender(beforeScreen)
```

Set `hideInventory` to `true` for both player inventories or `hideAllContainers` for every container. Set any entry in `hiddenScreens` to `true` to hide that screen. You can also add non-container screens such as `PauseScreen` or `ChatScreen`. Remove the handler with `unregisterScreenRender(beforeScreen)`. The aliases `registerScreenRenderCallback` and `unregisterScreenRenderCallback` are also available.

### Custom inventory

Load [aurora_inventory.lua](../examples/aurora_inventory.lua) as a client script and press E in survival. The script draws all 46 menu slots, including equipment, crafting and offhand. Each mouse press and release is handled by Lua through `registerMouseButtonEvent`. Return `false` on both edges to consume the click.

Drag with the left button for a full stack or the right button for half. Shift + left click uses Minecraft quick move between the backpack and hotbar. Equipment may go to empty equipment slots. With a stack already on the cursor, hold the left button and sweep across slots to split evenly, or hold the right button to place one per slot. Release to commit. Hover an item to see its styled tooltip. A single click picks up a stack. Click a destination to place it or right-click to place one item. Press the Drop binding (default **Q**) to drop one item, or hold **Ctrl** with it to drop the stack. Items on the cursor take priority over the hovered slot. With items on the cursor, click outside the panel to drop the stack with the left button or one item with the right button. Clicking a gap inside the panel never drops items. If you pick up a stack and release the same drag outside the grid, Aurora tries to return it to its source. Crafting output stays on the cursor. The server validates transfers through `player.inventory.leftClick` and `rightClick`. Use `getStackFromContainer` for menu indices and `carriedItem` for the cursor.

## Hotbar rendering

`registerHotbarRender` runs before Minecraft draws the item bar, including its offhand slot and hotbar attack indicator. Return `false` to skip this pass. Health, food and experience remain available. Use `event.renderer` only during the callback. `event.selected` is the active slot from 0 to 8.

```lua
local function hideBar(event)
    return false
end
registerHotbarRender(hideBar)
-- unregisterHotbarRender(hideBar)
```

Load [aurora_hotbar.lua](../examples/aurora_hotbar.lua) on its own to draw a custom hotbar. Hold V to preview the backpack.

## Scoreboard sidebar lines

`registerScoreboardLine` runs for each visible sidebar row, numbered from 1 at the top. Return a string or assign `line.text` to replace the displayed label. Unchanged labels retain their styling. Replacement labels use plain text. The numeric score and server data stay intact.

```lua
-- Load on a server with a sidebar. The first row gets a prefix and
-- "Coins" becomes "Balance". Unload the script to restore the original text.
registerScoreboardLine(function(line)
    local text = line.text:gsub("Coins", "Balance")
    if line.index == 1 then return "> " .. text end
    return text
end)
```

Use `unregisterScoreboardLine(callback)` to remove a handler. Both events support the usual `onHotbarRender` and `onScoreboardLine` aliases and the registration and removal forms ending in `Callback`.

## Book events

| Handler | When it runs |
| --- | --- |
| `onBookOpen` / `registerBookOpen` | Opening a book on the client |
| `onBookUpdate` / `registerBookUpdate` | Saving or signing a book |
| `onBookEdit` / `registerBookEdit` | Saving without signing, after BookUpdate |
| `onBookSign` / `registerBookSign` | Signing, after BookUpdate |

`onBookRead` aliases `onBookOpen`. Use `unregisterBookUpdate(callback)` to remove a handler. Pages are plain text indexed from 1. `event.text` joins pages with a newline. Other fields are `player`, `signed`, `author`, `title`, and `slot`. Virtual prompts also provide `tag` to the opening script.

```lua
registerBookUpdate(function(event)
    print(event.text)
    for index, page in ipairs(event.pages) do
        print(index, page)
    end
end)
```

Return `false` to cancel sending the edited book. Return `{ pages = {"New page"} }` to replace pages, or `{ title = "New title" }` while signing. A local editor returns its text only to its owner. An editor opened by a server sends the submitted pages to that server. Closing without submitting does not produce a save event.

## Damage, menus and chat

Use `registerEntityDamage(callback)` or `onEntityDamage(callback)`. Remove the same function with `unregisterEntityDamage(callback)`. The other events in this section follow the same naming convention.

The client receives a damage notification for living entities. Minecraft omits the damage amount. Returning `false` suppresses the local damage reaction only. Server health is unaffected. Player victims also trigger `onPlayerDamage`.

`event.entity` is the victim. `event.player` is present for players. `event.source` identifies the damage type. `event.attacker` and `event.direct` are optional and can differ for projectiles.

```lua
registerEntityDamage(function(event)
    print(event.entity.name, event.source)
end)
```

### Closing a menu

Use `onBeforeInventoryClose` for container menus or `onBeforeChestClose`, `onBeforeAnvilClose`, `onBeforeHopperClose`, `onBeforeShulkerClose`, and `onBeforeSignClose` for individual screens. Return `false` to reject a user close request. Forced screen changes may bypass the before event.

Use `onInventoryClose`, `onChestClose`, `onAnvilClose`, `onHopperClose`, `onShulkerClose` and `onSignClose` for notifications. These cannot undo the closure. Menus provide `player`, `containerId` and `type`. Chest events include other menus with the same layout. Signs provide `player`, four `lines`, and for script prompts `id` and `tag`.

```lua
onBeforeSignClose(function(event)
    if event.lines[1] == "" then return false end
    return { lines = { string.upper(event.lines[1]), event.lines[2], event.lines[3], event.lines[4] } }
end)
```

### Messages

`onPlayerChat` and `onPlayerCommand` receive `player` and `message`. Return `false` to cancel. Return a string or `{ message = "..." }` to change outgoing text. `onSystemMessage` also supports replacement and provides `overlay`.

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

### `registerClientTick(function)`

Registers a tick handler.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
local tick = 0
registerClientTick(function()
    tick = tick + 1
end)
```

### `registerClientTickPre(function)`

Registers a pre-tick handler.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerClientTickPre(function()
    -- runs before main tick
end)
```

### `registerClientTickPost(function)`

Registers a post-tick handler.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerClientTickPost(function()
    -- runs after main tick
end)
```

### `registerWorldRenderer(function(context))`

Registers a world renderer handler.

**Parameters:**
* `function` (function ([WorldRendererObject](../rendering-objects/world-renderer.md))).

**Example Usage:**
```lua
registerWorldRenderer(function(context)
    local filled = {
        x = 0, y = 0, z = 0,
        red = 255, green = 0, blue = 0, alpha = 140,
        through_walls = false
    }
    context.renderFilled(filled)
end)
```

### `register2DRenderer(function(context))`

Registers a 2D renderer handler.

**Parameters:**
* `function` (function ([2DRendererObject](../rendering-objects/2d-renderer.md))).

**Example Usage:**
```lua
register2DRenderer(function(context)
    local obj2 = {
    	x = 3, y = 3, scale = 1,
    	text = "§6Hypixel Cry §7v1.1.3",
    	red = 0, green = 0, blue = 0
    }
    context.renderText(obj2)

    local obj3 = {
    	x = 3, y = 13, scale = 0.75,
    	text = "§7by §bNeki_play§7, §bKreedMan",
    	red = 0, green = 0, blue = 0
    }
    context.renderText(obj3)
end)
```

### `registerImGuiInitEvent(function)`

Registers an ImGui initialization handler.
(usually used to register ImGui fonts)
**Parameters:**
* `function` (function).

**Example Usage:**
```lua
registerImGuiInitEvent(function()
    print("ImGui initialized")
    -- add some fonts here or load images
end)
```

### `registerImGuiRenderEvent(function)`

Registers an ImGui render handler.

**Parameters:**
* `function` (function).

**Example Usage:**
```lua
local imgui = require("imgui")
registerImGuiRenderEvent(function()
    if imgui.begin("My Window") then
        imgui.text("Hello from Lua!")
    end
    imgui.endBegin()
end)
```

### `registerMessageEvent(function(text, overlay, json))`

Registers a receive message handler.

**Parameters:**
* `function` (function (text, overlay, json)).

**Example Usage:**
```lua
registerMessageEvent(function(text, overlay, json)
    if text and not overlay then
        print(text)
        print(json)
    end
end)
```

### `registerSendMessageEvent(function(text))`

Registers a send message handler.

**Parameters:**
* `function` (function (text)).

**Example Usage:**
```lua
registerSendMessageEvent(function(text)
    if text then
        print(text)
    end
end)
```

### `registerSendCommandEvent(function(text))`

Registers a send command handler.

**Parameters:**
* `function` (function (text)).

**Example Usage:**
```lua
registerSendCommandEvent(function(text)
    if text then
        print(text)
    end
end)
```

### `registerCharTypedEvent(callback)`

On Minecraft 26.3, the mod enables SDL text input while a listener is registered. Check whether your field has focus before accepting text, and unregister the listener when you no longer need it.

The callback receives one Unicode code point as a Lua string when Minecraft receives typed text. This includes Russian letters such as `ё` and `Ё`, punctuation and characters committed by an input method when the game receives them. A single key press can produce zero or several characters.

Return `false` to consume the character. Handle shortcuts and editing keys such as Backspace separately with `registerKeyEvent`. See [the input box](../examples/input-box.lua).

```lua
local function onText(text)
    print(text)
end
registerCharTypedEvent(onText)
-- Later, to stop listening:
-- unregisterCharTypedEvent(onText)
```

### `unregisterCharTypedEvent(callback)`

Pass the same function used for registration. Registration and removal return a boolean indicating success.

### `registerKeyEvent(function(key, action))`

Registers a keyboard and mouse event.

Minecraft 26.2 and 26.3 use the same Lua button numbers. Left is `0`, right is `1` and middle is `2`. These numbers also apply to `registerMouseButtonEvent` and GUI button `onClick` callbacks. Keyboard events use GLFW codes, including Enter (`257`), keypad Enter (`335`), Backspace (`259`) and Escape (`256`).

**Parameters:**
* `function` (function (key, action)).

**Example Usage:**
```lua
registerKeyEvent(function(key, action)
    if action == "Release" then
    elseif action == "Press" then
    end
end)
```

### Client entity events

Each handler receives a table containing `entity` ([Entity](/common/datatypes/entity.md)). Pass the same function to the matching unregister call to remove it.

| Register | Unregister |
| --- | --- |
| `registerEntityMove(fn)` | `unregisterEntityMove(fn)` |
| `registerEntityEquipmentUpdate(fn)` | `unregisterEntityEquipmentUpdate(fn)` |
| `registerEntityEffectUpdate(fn)` | `unregisterEntityEffectUpdate(fn)` |
| `registerEntityClick(fn)` | `unregisterEntityClick(fn)` |

#### `registerEntityClick(function(event))`

Runs before the client attacks or uses an entity. Returning **`false`** cancels that action. Returning `true` or nothing allows it unless another handler cancels it. The event describes one attempted interaction, so different hands can produce separate calls.

* `action` is `"attack"` for left click or `"use"` for right click.
* `hand` is `"MAIN_HAND"` or `"OFF_HAND"`.
* `hit_pos` is the world-space hit point when available, otherwise `nil`.

```lua
local function preventAttacks(event)
    if event.action == "attack" then
        return false
    end
end

registerEntityClick(preventAttacks)
-- To enable attacks again, call unregisterEntityClick(preventAttacks).
```

#### Movement, equipment and effects

These three notifications compare client state at the end of each tick. The first observation establishes a baseline. Changes that occur and revert within a tick may be missed. Return values are ignored.

* `registerEntityMove` reports position changes with `from` and `to` vectors.
* `registerEntityEquipmentUpdate` reports each changed slot on a living entity. `slot` is the equipment slot name, such as `HEAD` or `MAINHAND`. `previous` and `item` are copies of the old and new item stacks.
* `registerEntityEffectUpdate` reports `action` (`"added"`, `"updated"` or `"removed"`), `type` (effect identifier), `amplifier` and `duration` in ticks. Removal reports the last observed values. Normal countdown does not trigger an update.

```lua
registerEntityMove(function(event)
    print(event.entity, event.from.x, event.to.x)
end)

registerEntityEquipmentUpdate(function(event)
    print(event.entity, event.slot, event.previous, event.item)
end)

registerEntityEffectUpdate(function(event)
    print(event.entity, event.action, event.type, event.amplifier, event.duration)
end)
```


### `registerBlockUpdate(function(update))`

Registers a block update event.

**Parameters:**
* `function` (function (update)).

**Example Usage:**
```lua
registerBlockUpdate(function(update)
    local x = update.x
    local y = update.y
    local z = update.z
    local oldState = update.old
    local newState = update.new
end)
```

### `registerUseBlock(function(table))`

Registers a block use event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

**Example Usage:**
```lua
registerUseBlock(function(data)
    print("Used block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    print("Hand:", data.hand) -- MAIN_HAND or OFF_HAND
    return true -- return false to cancel
end)
```

### `registerAttackBlock(function(table))`

Registers a block attack event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

**Example Usage:**
```lua
registerAttackBlock(function(data)
    print("Attacked block at", data.blockpos.x, data.blockpos.y, data.blockpos.z)
    print("Direction:", data.direction)
    print("Hand:", data.hand)
    return true -- return false to cancel
end)
```

### Client sign input

Call `registerSignUpdate(fn)` to receive the answer to a local [player.openSign](../player-objects/player/README.md#opensign-lines-tag) prompt. Only the script that opened the prompt receives the event. Editing a world sign or a sign opened by the server does not trigger it. The editor closes before the callback runs, so the callback can open another prompt.

| Field | Value |
| --- | --- |
| `id` | Numeric ID returned by `player.openSign` |
| `tag` | Optional Lua value supplied when opening the prompt |
| `lines` | Four strings, indexed from 1 to 4, including empty lines |
| `player` | Local [player entity](/common/datatypes/entity.md) |
| `world` | Current client world |

```lua
local function readSign(event)
    for i = 1, 4 do
        print(i, event.lines[i])
    end
end
registerSignUpdate(readSign)
-- Later, call unregisterSignUpdate(readSign) to stop listening.
```

Registration aliases include `registerSignSubmit`, `registerSignUpdateCallback` and `registerSignSubmitCallback`. Use the matching `unregisterSignUpdate` or `unregisterSignSubmit` function, with or without the `Callback` suffix, to remove a handler. The callback's return value is ignored.

### `registerSlotClick(function(table))`

See [client container events](../player-objects/player/containers.md#cancellable-events) for cancellable local clicks, item moves, drops, renames, anvil results and book enchantments.

Return `false` to cancel a slot action before Minecraft processes it. On ordinary screens the event contains `slot`, `button` and `clickType`. This includes keyboard actions routed through the screen. Direct calls to `player.inventory.leftClick` and `rightClick` bypass the screen event.

When replacing an inventory, save `event.isCurrent` from `registerScreenRender` as `active` and block the original slots only while that screen is open.

```lua
registerSlotClick(function()
    if active and active() then return false end
end)
```

**Parameters:**
* `function` (function (table)).

**Example Usage:**
```lua
registerSlotClick(function(data)
    print("Slot:", data.slot) -- top left 0
    print("Button:", data.button) -- left/right click
    print("ClickType:", data.clickType) -- shift-click
end)
```

### `registerTitleEvent(function(text, isSubTitle))`

Registers a title event.

**Parameters:**
* `function` (function (text, isSubTitle)).

**Example Usage:**
```lua
registerTitleEvent(function(text, isSubTitle)
    print("Title:", text, "Subtitle:", isSubTitle)
end)
```

### `registerActionBarEvent(function(text))`

Registers an action bar event.

**Parameters:**
* `function` (function (text)).

**Example Usage:**
```lua
registerActionBarEvent(function(text)
    print("ActionBar:", text)
end)
```

### `registerServerSideRotationEvent(function(yaw, pitch))`

Registers a player rotation event from server. Can cancel by returning false.

**Parameters:**
* `function` (function (yaw, pitch)).

**Example Usage:**
```lua
registerServerSideRotationEvent(function(yaw, pitch)	
    if yaw and pitch then
        if (yaw ~= config.rotations.yaw and pitch ~= config.rotations.pitch) and
        (pitch ~= 0 and yaw ~= 0) then
            print("You got rotated!")
        end
    end
    return true
end)
```

### `registerServerTeleportEvent(function(x, y, z))`

Registers a player teleport event from server. Can cancel by returning false.

**Parameters:**
* `function` (function (x, y, z)).

**Example Usage:**
```lua
registerServerSideTeleportEvent(function(x, y, z)
	if x and y and z then
		notifications.snowNotifty("Farm Macro", "You got teleported!")
	end
end)
```

### `registerServerSetTimeEvent(function(dayTime, gameTime, tickDayTime))`

Registers a server time set event.

**Parameters:**
* `function` (function (dayTime, gameTime, tickDayTime)).

**Example Usage:**
```lua
registerServerSetTimeEvent(function(dayTime, gameTime, tickDayTime)
    print("Server time set:", dayTime, gameTime)
end)
```

### `registerPlayerSendMovementEvent(function(table))`

Registers a player send movement event. Can cancel by returning false.

**Parameters:**
* `function` (function (table)).

**Example Usage:**
```lua
registerPlayerSendMovementEvent(function(data)
    print("Position:", data.x, data.y, data.z)
    print("Rotation:", data.yaw, data.pitch)
    print("On ground:", data.on_ground)
end)
```

### `registerInventoryItemChange(function(slot, item))`

Executed whenever there is a change in inventory or container.

**Parameters:**
* `function` (function (slot, item)).

**Example Usage:**
```lua
registerInventoryItemChange(function(slot, item)
    if item then
        print("Slot", slot, "changed to", item.name)
    end
end)
```

### `registerSpawnParticle(function(data))`

Executed when a particle spawns.

**Parameters:**
* `function` (function (data)).

**Example Usage:**
```lua
registerSpawnParticle(function(data)
    local id = data.id -- number
    local x = data.x -- number
    local y = data.y -- number
    local z = data.z -- number
    local x_dist = data.x_dist -- number
    local y_dist = data.y_dist -- number
    local z_dist = data.z_dist -- number
    local max_speed = data.max_speed -- number
    local count = data.count -- number
end)
```

### `registerSoundPlay(function(data))`

Executed when a server sends a sound to the player. Can cancel by returning false.

**Parameters:**
* `function` (function (data)).

**Example Usage:**
```lua
registerSoundPlay(function(info)
    print(info.name) -- example: minecraft:block.anvil.place
    print(info.pitch) -- pitch
    print(info.volume) -- volume
    print(info.position) -- position
end)
```

### `registerPacket(channel, function(data))`

Custom packets from server → client (`neoscripts:lua_packet`). Dispatched via `packets` lib (`packets.sendToClient`). Use `"*"` to listen all channels.

**Aliases:** `registerCustomPacket`, `registerClientPacket`, `registerServerPacket`.

**Parameters:**
* `channel` (string) — packet name, e.g. `"balance"`
* `function` (function (data)) — `data` is Lua value decoded from JSON (number, string, boolean or table). For wildcard `"*"`, signature is `function(channel, data)`.

**Example Usage:**
```lua
local packets = require("packets")

registerPacket("balance", function(data)
    print("balance:", data.value or data)
end)

registerPacket("*", function(channel, data)
    print("any packet", channel, data)
end)

-- unregister later
-- unregisterPacket("balance", myCallback)
-- aliases: unregisterCustomPacket, unregisterClientPacket, unregisterServerPacket
```

**Sending (client→server):**
```lua
packets.sendToServer("balance", 10)
packets.sendToServer("balance", {10})
packets.balance:sendToServer(10)
```

See [Packets lib](../../common/libs/packets.md).

---

## Unregistration Functions

Each registration function has a corresponding unregister function that removes a specific callback.

Though consider that the mod itself unregisters all hooks on unload.

**Example Usage:**
```lua
local myCallback = registerClientTick(function()
    print("tick")
end)
-- Later:
unregisterClientTick(myCallback)
```

### `registerMouseButtonEvent(function(button, action, mouseX, mouseY))`

Registers a client mouse-button callback. Buttons are 0 for left, 1 for right, and 2 for middle. Actions are `"Press"`, `"Release"`, and `"Repeat"`. The callback also receives cursor coordinates `mouseX` and `mouseY` in GUI-scaled pixels. Return `false` to consume the event before Minecraft processes it. Return `true` or nothing to allow it. Use the same callback with `unregisterMouseButtonEvent(callback)` to remove it.

```lua
local menuOpen = true
registerMouseButtonEvent(function(button, action)
    if menuOpen and button == 0 and action == "Press" then
        print("Menu click")
        return false
    end
end)
```
For a complete input field using 2D rendering, keyboard input, and mouse focus, see [input-box.lua](../examples/input-box.lua).

## Resource pack HUD overlays

Run `examples/client/server_hud.lua` to log each source and font or overlay texture once. Set `stripIcons = false` for diagnosis without stripping icons. Temporarily disable scripts that hide the relevant vanilla layer or redraw the raw `onHudRender` action bar.

`onHudText` runs at draw time for `actionbar`, `title`, `subtitle`, `bossbar` names and `scoreboard` sidebar text. A resource pack can position a font glyph far from its normal label. Read `e.message` for the whole unformatted string. Return a string for a plain replacement or false to suppress the text. Boss bars and sidebar backgrounds remain visible. Use `onHudRender` to hide entire layers.

```lua
onHudText(function(e)
    for _, part in ipairs(e.parts) do
        if part.font == "example:map" then
            part.message = ""
        elseif e.source == "actionbar" and part.privateUse then
            part.message = part.withoutPrivateUse
        end
    end
end)

onHudTexture(function(e)
    if e.id == "example:textures/misc/map.png" then
        e.renderer.renderText(8, 8, "Custom map", 95, 235, 205, 255, true)
        return false
    end
end)
```

Editing each existing part's `message` preserves its style. Private-use characters may include unrelated icons or spacing. Prefer a specific font ID where possible. `onHudTexture` exposes the resource ID, `alpha` and a temporary renderer for full-screen texture overlays such as equipped headgear and freezing. These hooks do not identify the originating resource pack or cover arbitrary shader output, world models or all GUI sprites. Use `unregisterHudText(callback)` and `unregisterHudTexture(callback)` to remove listeners.

## First-person hands and swing animation

Use `onHandRender` to change the first-person pose of a held item or bare arm. Each callback receives the displayed stack as `e.item` (nil when `e.empty`), the logical `hand` (`main` or `off`), physical `side` (`left` or `right`), `using` flag and `partialTick`. Minecraft normally skips an empty off hand. Returning false skips the whole draw for that hand, including any map it holds.

```lua
local function pose(e)
    if e.using then return end
    local side = e.side == "right" and 1 or -1
    if e.empty then
        local t = e.setSwingDuration(5)
        e.swing = 0
        local reach = math.sin(math.pi*t)
        e.translate(-side*0.2*reach, 0.1*reach, -0.35*reach)
    else
        e.setSwingDuration(10)
        e.translate(0.06*side, -0.04, 0)
        e.rotate(0, 0, 8*side)
        e.scale(0.95)
    end
end
onHandRender(pose)
-- unregisterHandRender(pose)
```

- `translate(x,y,z)` moves the pose right, up and toward the camera. Negative Z moves forward.
- `rotate(pitch,yaw,roll)` appends XYZ rotations in degrees. `scale(s)` or `scale(x,y,z)` accepts finite nonzero factors. Transforms compose in call order and reset for each hand. Translate to the pivot, rotate and translate back to turn around the wrist.
- `equip` is the writable lowering amount (0 raised, 1 lowered). `swing` is writable progress from 0 to 1.
- Call `setSwingDuration(ticks)` each frame to retime the vanilla motion. It takes a positive number of game ticks (normally 20 per second), updates `swing` and returns the new progress. It returns 0 at rest. For a custom curve, keep the returned value and set `e.swing = 0` to suppress the vanilla swing.
- Each hand uses its own clock. A new accepted swing restarts it. These visual changes leave attack cooldown, damage, third-person animation and server timing unchanged.

Load `examples/client/aurora_swing.lua` for a mirrored diagonal slash with a held item and a shorter bare-handed punch.
