---
icon: box
---

# Client LuaContainer menus

Use `local player = require("player")` to open a local menu from a client script. Minecraft displays a copy of the player's inventory. Taking, dropping, repairing or enchanting items in this window only changes the preview. Closing the window discards the preview. Use [server menus](/server/containers.md) for purchases, real item transfers and server commands.

## Try a quantity picker

Load this client script in a world. Press **F8**, left-click the paper, type a number and click the result slot. The script prints the selected quantity in local chat. Press Escape to cancel.

```lua
local player = require("player")
local buttons, prompt

registerKeyEvent(function(key, action)
    if key ~= 297 or action ~= "Press" then return end -- F8
    buttons = player.openContainer("chest", "Quantity", 1)
    if not buttons then return end
    buttons:setItem(4, {
        id = "minecraft:paper", name = "Enter a quantity",
        lore = { "Choose a number from 1 to 64" }, glow = true
    })
    return false
end)

registerSlotClick(function(e)
    if not buttons or e.container ~= buttons then return end
    if e.slot == 4 and e.action == "PICKUP" and e.button == 0 then
        prompt = player.openContainer({
            type = "anvil", title = "Enter 1 to 64", text = ""
        })
    end
    return false
end)

registerAnvilRename(function(e)
    if prompt and e.container == prompt then
        return e.name:match("^%d%d?$") ~= nil or e.name == ""
    end
end)

registerAnvilResult(function(e)
    if not prompt or e.container ~= prompt then return end
    local count = tonumber(e.name)
    if count and count >= 1 and count <= 64 then
        prompt:close()
        player.addMessage("Selected quantity: " .. count)
    else
        player.addMessage("Enter a number from 1 to 64.")
    end
    return false
end)
```

## Opening a menu

Call `player.openContainer(options)` or `player.openContainer(type, title, rows)` on the client thread, for example in a key or tick callback. `player.openMenu` is an alias. The call returns a `LuaContainer` or `nil` if no player is in a world, a server container is active, the real inventory cursor holds an item or the screen could not open.

| Option | Meaning |
| --- | --- |
| `type` | `"chest"` (default), `"hopper"` (5 slots), `"dispenser"` or `"dropper"` (9), `"shulker"` (27), `"anvil"` (3) |
| `title` | Screen title, defaults to `"Menu"` |
| `rows` | Chest rows from 1 to 6, defaults to 3 |
| `allowTake` | Allow withdrawals into the preview inventory, defaults to `false`. Anvils use `mode` instead. |
| `mode` | Anvil `"input"` starts with paper. `"vanilla"` lets the user combine copied inventory items. |
| `text` | Initial input anvil text, up to 50 characters |

`player.getOpenContainer()` returns the active local handle or `nil`. Compare handles directly. The local ID is always `-1`. Replacing the screen, closing it or unloading the owning script invalidates the handle.

## Editing the window

Read `type`, `title`, `size`, `player`, `id` and `containerId` on the handle. Anvils also expose `mode`, `name` and `cost`. Slot numbers start at zero. The top section ends at `size - 1`. The next 36 slots in click events belong to the copied inventory.

```lua
local menu = player.openContainer({ type = "hopper", title = "Preview" })
if menu then
    menu:setItem(0, "minecraft:apple", 3)
    menu:setItem(1, { item = menu:getItem(0), name = "Sample", allowTake = true })
    menu:setCanTake(0, true)
    print(menu:canTake(0), menu:isOpen())
    menu:removeItem(1)
end
```

`getItem(slot)` returns a copy or `nil`. Use `clear()` to reset the contents and withdrawal rules, and `close()` to dismiss the window. Input anvils accept script edits in slots 0 and 1. Minecraft calculates slot 2. Vanilla anvil slots are read-only to scripts.

## Cancellable events

Each handler receives a table with `player`, `world`, `container` and `containerId`. Check the handle before acting. Ordinary client screens send only `slot`, `button` and `clickType`. Returning `false` also cancels these screen clicks. Return `false` to cancel the current local action and skip later stages. A handler can also replace the window or update its contents to stop the pending click.

| Handler | Additional fields |
| --- | --- |
| `registerSlotClick` | `slot`, `button`, numeric `clickType`, `action`, `item`, `carried` |
| `registerItemMove` | `fromSlot`, `toSlot`, `button`, `action`, `item`, `target` |
| `registerItemDrop` | `slot`, `count`, `wholeStack`, `action`, `item` |
| `registerAnvilRename` | `name`, `previousName`, `item`, `material`, `action` |
| `registerAnvilResult` | `name`, `item`, `material`, `result`, `cost`, `slot`, `button`, `action` |
| `registerAnvilEnchant` | Result fields plus `book`, `enchantments` and `changes` keyed by enchantment ID |

Empty stacks appear as `nil`. Slot `-1` means cursor, `-2` means automatic selection and `-999` means outside the window. A click fires first, followed by any result and book upgrade checks, then a move or drop attempt. These events describe intent. A locked slot can still receive a click. Rename runs separately as the user types.

Use `registerItemMove(fn)` or `registerItemMoveCallback(fn)` to subscribe. Remove the same function with `unregisterItemMove(fn)` or `unregisterItemMoveCallback(fn)`. All six events follow this pattern.

```lua
local preview = player.openContainer({ type = "anvil", mode = "vanilla" })
registerAnvilEnchant(function(e)
    if not preview or e.container ~= preview then return end
    for id, level in pairs(e.changes) do
        player.addMessage(id .. " -> " .. level)
    end
    return false -- Leave the inputs in place for another preview.
end)
```
