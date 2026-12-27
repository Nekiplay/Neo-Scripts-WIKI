---
icon: box
---

# LuaContainer menus

For a local preview in a client script, see [client menus](/client/player-objects/player/containers.md).

Open a private inventory window for one player, fill its slots from Lua and use the [server inventory events](events.md#cancellable-inventory-events) to handle actions. The player sees a vanilla container. No client-side Lua script is required.

## Try a single button

Save this as `menu.lua` under `<world>/neoscripts/scripts/`. Run `/slua load menu` as a server administrator. Hold a compass in your main hand and right-click the air. Click the book to close the window and run `/list` as the player.

```lua
local server = require("server")
local windows = setmetatable({}, { __mode = "k" })

registerUseItemCallback(function(event)
    if event.hand ~= "MAIN_HAND" or not event.item
        or event.item.identifier ~= "minecraft:compass" then return end

    local window = server.openContainer(event.player, "chest", "Player list", 1)
    if not window then return end
    windows[window] = true
    window:setItem(4, { id = "minecraft:book", name = "Who's online?", glow = true })
    return false
end)

registerSlotClick(function(event)
    local window = event.container
    if not window or not windows[window] then return end
    if event.slot < 0 or event.slot >= window.size then return end

    if event.slot == 4 and event.action == "PICKUP"
        and event.button == 0 and not event.carried then
        window:close()
        server.executePlayerCommand(event.player, "list")
    end
    return false
end)
```

Register handlers once when the script loads. Registering them inside the function that opens a menu would add a new handler on every opening. Run `/slua unload menu` before trying the complete example below, since both scripts use a compass.

## Opening a container

`server.openContainer(player, options)` returns a new `LuaContainer` or `nil` if the player is unavailable or the opening fails. Pass a server player from an event, a value from `server.getPlayer(name)`, or an online player name. Use the server thread for all container operations.

```lua
local server = require("server")
local window = server.openContainer("Alex", {
    type = "chest",
    title = "Choose a destination",
    rows = 3,
    allowTake = false
})
if window then
    window:setItem(13, "minecraft:ender_pearl", 3)
end
```

The positional form is `server.openContainer(player, type, title, rows)`. The alias `server.openMenu` accepts the same arguments. Titles accept plain text or a text component. The default is a three-row chest titled `Menu`.

| Type | Layout | Top slot numbers |
| --- | --- | --- |
| `chest` | 1–6 rows of 9 | 0 through rows × 9 − 1 |
| `hopper` | 1 row of 5 | 0–4 |
| `dispenser` or `dropper` | 3 rows of 3 | 0–8 |
| `shulker` | 3 rows of 9 | 0–26 |

The `rows` option applies only to chests. Slot numbers start at **zero** and match the packet events. The center slot of a 3-row chest is 13.

```text
 0   1   2   3   4   5   6   7   8
 9  10  11  12  13  14  15  16  17
18  19  20  21  22  23  24  25  26
```

## Window identity and lifetime

`server.getOpenContainer(player)` returns the currently open Lua container or `nil` for a closed window or an ordinary Minecraft menu. Compare the returned object directly with `event.container`. Minecraft reuses numeric window IDs. Two players can have the same ID.

| Property | Meaning |
| --- | --- |
| `window.id`, `window.containerId` | Numeric Minecraft window ID |
| `window.size` | Number of top slots, excluding the player's inventory |
| `window.type` | Layout name |
| `window.title` | Plain text title |
| `window.player` | Viewer, or `nil` once closed |

Opening another window replaces the old one. Closing, disconnecting or unloading the owning script ends the session. A stale handle cannot edit a later window. Use a weak-key Lua table to keep per-window state without retaining closed windows.

## Editing the top slots

Anvils have [separate rules](#anvils) for editing and taking items. For other layouts, both `window:setItem(...)` and `window.setItem(...)` work. Edits synchronize automatically. Using a slot outside `0 .. window.size - 1` raises a Lua error.

| Method | Result |
| --- | --- |
| `setItem(slot, item [, count])` | Copies the item into a slot. Accepts an item ID, an ItemStack, a settings table, or `nil` to clear. |
| `getItem(slot)` | Returns a copy of the stack or `nil`. Write the copy back to apply edits. |
| `removeItem(slot)` | Clears one slot. |
| `clear()` | Clears the top slots and resets their withdrawal rules. |
| `setCanTake(slot, boolean)` | Changes withdrawal permission for the current entry. |
| `canTake(slot)` | Reads the slot's withdrawal setting. |
| `isOpen()` | Tests whether this particular window is still active. |
| `close()` | Closes this window and returns the carried item through Minecraft's normal close handling. |

Mutators return `true` on success and `false` on a closed window. In the table form, `item` can replace `id` and can also hold an ItemStack. The optional third argument overrides `count`. Counts are clamped to the item's stack limit.

```lua
window:setItem(12, {
    id = "minecraft:diamond",
    count = 2,
    name = "Preview",
    lore = { "Line one", "Line two" },
    glow = true,
    allowTake = false
})
window:setItem(14, window:getItem(12))
window:setCanTake(14, true)
```

## Controlling clicks, transfers and drops

1. `registerSlotClick` receives the click first. Return `false` to cancel it and stop the corresponding move or drop stage. For normal clicks, `action` is `"PICKUP"` and `button` is 0 for left or 1 for right.
2. If the click continues, `registerItemMove` or `registerItemDrop` can veto the requested action. Moving an item via the cursor takes two requests. The cursor is slot `-1` and an automatically chosen destination is `-2`.
3. The server applies the window's withdrawal policy. The default is locked. To allow taking an item, set `allowTake = true` for the item or use `setCanTake(slot, true)`, then let the events continue. Returning `true` cannot override another handler's veto or a locked slot.

Replacing a stack, redrawing the menu or changing windows inside a callback prevents the old click from acting on the new contents. For a button, return `false` even when its action succeeds. For unrelated inventories, return nothing. Check `0 <= event.slot and event.slot < window.size` before treating a click as a menu button.

With the exception of vanilla-mode anvils, these temporary menus reject deposits into the top section, Shift-clicks from the player's inventory, drag distribution and double-click collection. Unclaimed menu contents disappear when closed. A script that refills a takeable reward on every opening creates a new reward each time. Track claims separately for limited rewards.

## Anvils

Use `server.openContainer(player, {type = "anvil", ...})` to open a vanilla anvil screen. It returns a LuaContainer. Each [anvil event](events.md#anvil-events) includes the same object in `event.container`. Compare it with the handle you opened to avoid acting on other players' windows.

| Mode | Inputs and output | On close |
| --- | --- | --- |
| `"input"` (default) | A virtual paper in slot 0 starts with `text`. The player can edit the name and click the preview. The server blocks transfers of these temporary items and charges no XP. | Temporary items disappear. |
| `"vanilla"` | The player puts real items into slots 0 and 1. Minecraft calculates the result and charges the normal XP and materials on a successful take. | Minecraft returns remaining inputs to the player or drops them if necessary. |

```lua
local server = require("server")
local menu = server.openContainer("Alex", {
    type = "anvil", title = "Name a tool", mode = "input", text = "Pick a name"
})
if menu then
    menu:setItem(0, { id = "minecraft:iron_pickaxe", name = "Pick a name" })
end
```

- **Slot 0** holds the item being renamed or enchanted. Changing this slot also changes the initial text.
- **Slot 1** holds an optional material or enchanted book.
- **Slot 2** is the calculated result. Read the preview with `menu:getItem(2)`. Minecraft controls this slot.
- **`menu.mode`**, **`menu.name`** and **`menu.cost`** expose the mode, current accepted name and displayed XP cost. During a rename callback, use `event.name` for the proposed text. The input field accepts at most 50 characters under Minecraft's name validation.
- In input mode, use `setItem`, `removeItem` and `clear` for the two inputs. In vanilla mode, stacks are read-only from Lua. The anvil mode and cancellable events control withdrawals. Calling `setCanTake` on an anvil raises an error.

A result click submits the input in the example below. Typing alone does not submit it. If the item name is unchanged, Minecraft may show no result. Closing with Escape does not submit a result. An input window can show the vanilla cost preview even though it never charges the player.

### Complete example ? label input and book rules

Save the following as `<world>/neoscripts/scripts/anvil_menu.lua` and run `/slua load anvil_menu`. Right-click the air with a name tag in your main hand, type a label and left-click the result. A hopper window displays the label. Right-click the air with an anvil item to open a portable anvil.

The last handler blocks adding Mending with a book in **every anvil** while this script is loaded. It permits other enchantments on a tool that already has Mending. Remove the handler to disable that rule or run `/slua unload anvil_menu` to unload the example.

```lua
-- Server script for Neo Scripts 26.2. Right-click the air with a name tag.
local server = require("server")
local prompts = setmetatable({}, { __mode = "k" })

registerUseItemCallback(function(event)
    if event.hand ~= "MAIN_HAND" or not event.item then return end
    if event.item.identifier == "minecraft:name_tag" then
        local menu = server.openContainer(event.player, {
            type = "anvil", title = "Enter a label", mode = "input", text = ""
        })
        if menu then prompts[menu] = true end
        return false
    elseif event.item.identifier == "minecraft:anvil" then
        server.openContainer(event.player, {
            type = "anvil", title = "Portable anvil", mode = "vanilla"
        })
        return false
    end
end)

registerAnvilRename(function(event)
    if not event.container or not prompts[event.container] then return end
    -- This runs on edits, possibly many times. Do not issue rewards here.
    if event.name:find("[<>]") then return false end
end)

registerAnvilResult(function(event)
    local menu = event.container
    if not menu or not prompts[menu] then return end
    if event.action ~= "PICKUP" or event.button ~= 0 then return false end

    local label = event.name:match("^%s*(.-)%s*$")
    if label == "" or label:find("[<>]") then return false end
    prompts[menu] = nil
    menu:close()
    local preview = server.openContainer(event.player, "hopper", "Your label")
    if preview then
        preview:setItem(2, {id = "minecraft:paper", name = label, glow = true})
    end
    return false
end)

-- This rule applies to all anvils, including blocks placed in the world.
registerAnvilEnchant(function(event)
    if event.changes["minecraft:mending"] then
        return false
    end
end)
```

## Running commands as a player

`server.executePlayerCommand(player, command)` accepts a string with or without a leading slash. Its alias is `server.executeCommandAsPlayer`. Commands use the player's identity, location, dimension and normal permissions. A return value of `true` means the command was submitted. Minecraft may still reject it. A missing player or empty command returns `false`. Use fixed command strings for buttons.

## Complete example

Save the following as `<world>/neoscripts/scripts/container_menu.lua` and run `/slua load container_menu`. To load it automatically on startup, use the world's `neoscripts/scripts/startup.lua` if that file is available. Avoid loading the same handlers twice.

Use a compass in the main hand. Left-click the book for `/list` or right-click it for `/help`. The chest opens a catalog with two pages. The compass returns home. Only creative players may pick up the test paper with a normal click. The drop handler blocks throwing items directly from the menu.

```lua
-- Server script for Neo Scripts 26.2. Use a compass in your main hand.
local server = require("server")

-- Each opening has a distinct key. Closed windows can be garbage-collected.
local pages = setmetatable({}, { __mode = "k" })
local catalog = {
    "apple", "bread", "carrot", "potato", "cookie", "melon_slice", "pumpkin_pie",
    "oak_log", "spruce_log", "birch_log", "jungle_log", "acacia_log", "cherry_log"
}
local pageSize = 7
local lastPage = math.ceil(#catalog / pageSize)

local function button(menu, slot, id, label, ...)
    menu:setItem(slot, {
        id = "minecraft:" .. id,
        name = label,
        lore = { ... },
        glow = true
    })
end

local function draw(menu, page)
    menu:clear()
    pages[menu] = page
    if page == 0 then
        button(menu, 11, "book", "Server info", "Left: player list", "Right: help")
        button(menu, 13, "chest", "Browse items", "Open the catalog")
        button(menu, 15, "paper", "Test withdrawal", "Creative players only")
        -- Opt this slot into transfers. The move handler still checks access.
        menu:setCanTake(15, true)
        button(menu, 22, "barrier", "Close")
        return
    end

    for offset = 0, pageSize - 1 do
        local id = catalog[(page - 1) * pageSize + offset + 1]
        if id then menu:setItem(10 + offset, "minecraft:" .. id) end
    end
    if page > 1 then button(menu, 18, "arrow", "Previous") end
    button(menu, 22, "compass", "Home", "Page " .. page .. " of " .. lastPage)
    if page < lastPage then button(menu, 26, "arrow", "Next") end
end

local function openFor(player)
    local menu = server.openContainer(player, {
        type = "chest", rows = 3, title = "Server menu"
    })
    if menu then draw(menu, 0) end
    return menu
end

registerUseItemCallback(function(event)
    if event.hand == "MAIN_HAND" and event.item
        and event.item.identifier == "minecraft:compass" then
        openFor(event.player)
        return false
    end
end)

registerSlotClick(function(event)
    local menu = event.container
    if not menu or pages[menu] == nil then return end
    local page, slot = pages[menu], event.slot
    if slot < 0 or slot >= menu.size then return end

    -- Route the test item to the move and drop events below.
    if page == 0 and slot == 15 then return end
    if event.action ~= "PICKUP" or event.carried then return false end

    if page == 0 then
        if slot == 11 then
            menu:close()
            server.executePlayerCommand(event.player, event.button == 1 and "help" or "list")
        elseif slot == 13 then
            draw(menu, 1)
        elseif slot == 22 then
            menu:close()
        end
    elseif slot == 18 and page > 1 then
        draw(menu, page - 1)
    elseif slot == 26 and page < lastPage then
        draw(menu, page + 1)
    elseif slot == 22 then
        draw(menu, 0)
    end
    return false
end)

registerItemMove(function(event)
    local menu = event.container
    if not menu or pages[menu] == nil then return end
    if pages[menu] == 0 and event.fromSlot == 15 then
        return string.upper(event.player.gamemode or "") == "CREATIVE" and event.action == "PICKUP"
    end
    if event.toSlot >= 0 and event.toSlot < menu.size then return false end
end)

registerItemDrop(function(event)
    local menu = event.container
    if menu and pages[menu] ~= nil and event.slot >= 0 and event.slot < menu.size then
        return false
    end
end)
```

## Test checklist

- Open the menu for two players and navigate to different pages. Only the window that received the click should change.
- Try Shift-click, a number key, Q and Ctrl+Q over the catalog. No catalog items should enter the inventory or land on the ground.
- Compare the paper slot in survival and creative modes. Try clicking it with an empty cursor.
- Close the window and open a real chest. The example must leave its clicks alone.
- Run `/slua unload container_menu` while a menu is open. The script's window should close.
