---
description: Inventory functions
icon: backpack
---

# Inventory

## Variables

### [carriedItem](/common/datatypes/item.md)

The stack picked up and held on the cursor.

### [hoveredItem](/common/datatypes/item.md)

The stack in the slot under the pointer in the local player's inventory or an open container. Returns `nil` when the slot is empty, the pointer is outside the slots, or no inventory screen is open.

For example, if you pick up stone and hover over diamonds in a chest, `hoveredItem` gives you the diamonds and `carriedItem` gives you the stone.

### `hoveredSlot`

The zero-based index of the slot under the pointer in the open menu. The first slot in a chest is `0`. Empty slots still have an index, even when `hoveredItem` is `nil`. Returns `nil` outside the slots or when no inventory screen is open.

## Functions

## `getHoveredSlot()`

Returns the same integer or `nil` as `player.inventory.hoveredSlot`.

```lua
local player = require("player")
local previous

registerClientTick(function()
    local slot = player.inventory.getHoveredSlot()
    if slot == previous then return end
    previous = slot
    if slot == nil then return end

    local item = player.inventory.hoveredItem
    print(("Slot %d - %s"):format(slot, item and item.identifier or "empty"))
end)
```

## `getHoveredItem()`

Returns the same [item](/common/datatypes/item.md) or `nil` as `player.inventory.hoveredItem`.

```lua
local player = require("player")
local previous

registerClientTick(function()
    local item = player.inventory.getHoveredItem()
    local id = item and item.identifier
    if id ~= previous then
        previous = id
        if id then print(id) end
    end
end)
```

## `isAnyScreenOpened()`

Returns true if any screen opened.

**Returns:**

* (boolean).

```lua
-- Example code showing how to use the function
local player = require("player")
local isOpened = player.inventory.isAnyScreenOpened()
```

## Local sign controls

For [local prompts](README.md#opensign-lines-tag), `getSignText` and `setSignText` use line indices 0 through 3. The submitted Lua table uses indices 1 through 4. Use `doneSign()` or `confirmSign()` to submit locally and `closeScreen()` to cancel. For ordinary world signs, `doneSign()` sends the edit to the server.

## `isSignOpened()`

Returns true if sign opened.

**Returns:**

* (boolean).

```lua
-- Example code showing how to use the function
local player = require("player")
local isOpened = player.inventory.isSignOpened()
```

## `getSignText(line)`

Returns line of sign.

**Returns:**

* (string).

```lua
-- Example code showing how to use the function
local player = require("player")
if player.inventory.isSignOpened() then
    local line = player.inventory.getSignText(0)
end
```

## `setSignText(line, text)`

Returns true if success.

**Returns:**

* (boolean) return `true` is successfully.

```lua
-- Example code showing how to use the function
local player = require("player")
if player.inventory.isSignOpened() then
    local status = player.inventory.setSignText(0, "1000")
end
```

## `doneSign()`

Returns true if success.

**Returns:**

* (boolean) return `true` is successfully.

```lua
-- Example code showing how to use the function
local player = require("player")
if player.inventory.isSignOpened() then
    local status = player.inventory.setSignText(0, "1000")
    player.inventory.doneSign()
end
```

## `getChestTitle()`

Returns chest title.

**Returns:**

* (string).

```lua
-- Example code showing how to use the function
local player = require("player")
local title = player.inventory.getChestTitle()
```

## `getStack(slot)`

Returns the item in the slot.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* ([item data](/common/datatypes/item.md)).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local item = player.inventory.getItemStack(36)
```

## `getStackFromContainer(slot)`

Returns the item in the slot.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* ([item data](/common/datatypes/item.md)).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local item = player.inventory.getItemStackFromContainer(36)
```

## `getContainerSlots()`

Returns the number of slots in an open container.

**Returns:**

* (number) - Int.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local slots = player.inventory.getContainerSlots()
```

## `getContainerTitle()`

Returns the title of the open container (alias for getChestTitle).

**Returns:**

* (string).

**Example Usage:**

```lua
local player = require("player")
local title = player.inventory.getContainerTitle()
player.addMessage(title)
```

## `setStack(slot, item)`

Sets an item in the player's inventory slot.

**Parameters:**

* `slot` (number) - Slot id.
* `item` ([item data](/common/datatypes/item.md)) - Item to set.

**Returns:**

* (boolean).

**Example Usage:**

```lua
local player = require("player")
local creator = require("creator")
local stone = creator.createItemStackFromIdentifier("minecraft:stone")
player.inventory.setStack(0, stone)
```

## `setItemInContainer(slot, item)`

Sets an item in a container slot (chest, etc.).

**Parameters:**

* `slot` (number) - Slot id.
* `item` ([item data](/common/datatypes/item.md)) - Item to set.

**Returns:**

* (boolean).

**Example Usage:**

```lua
local player = require("player")
local creator = require("creator")
local stone = creator.createItemStackFromIdentifier("minecraft:stone")
player.inventory.setItemInContainer(0, stone)
```

## Distributing the cursor stack

`player.inventory.canDistribute(slot)` checks whether a menu slot accepts the carried item. `player.inventory.distribute(slots, button)` sends one quick craft gesture. Use zero-based menu indices in visit order. Button 0 (default) divides the stack evenly. Button 1 places one item in each destination. Excess items remain on the cursor. Duplicate and incompatible destinations are ignored. The function returns true when the gesture is sent. The server validates the result. Creative inventory and local Lua menus are excluded.

```lua
local inv = require("player").inventory
-- With items already held on the cursor in the survival inventory:
if inv.canDistribute(9) then inv.distribute({9, 10, 11}, 0) end
```

See [Aurora](../../examples/aurora_inventory.lua) for mouse handling and Shift + left click.

## `leftClick(slot)`

Returns true if successfully.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.leftClick(0)
```

## `middleClick(slot)`

Returns true if successfully.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.middleClick(0)
```

## `shiftLeftClick(slot)`

Shift-left click on a slot. Moves items between container and player inventory.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
local player = require("player")
player.inventory.shiftLeftClick(0) -- must have inventory open to grab the item
```

## `shiftRightClick(slot)`

Shift-right click on a slot.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
local player = require("player")
player.inventory.shiftRightClick(0)
```

## `rightClick(slot)`

Returns true if successfully.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.rightClick(0)
```

## `drop(slot)`

Drops a single item from the specified slot.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
local player = require("player")
player.inventory.drop(0)
```

## `dropAll(slot)`

Returns true if successfully.

**Parameters:**

* `slot` (number) - Slot id.

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.dropAll(0)
```

## `closeScreen()`

Closes an open screen (chest, inventory, etc.)

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.closeScreen()
```

## `openInventory()`

Open player inventory

**Returns:**

* (boolean).

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.inventory.openInventory()
```

## Swap with a hotbar slot

`player.inventory.swapHotbar(slot, index)` sends a single Minecraft swap action. The first argument is the menu slot, and the second is a zero-based hotbar index (0–8). For example, `player.inventory.swapHotbar(9, 0)` exchanges the first backpack slot with hotbar slot 1 in survival. An occupied hotbar slot swaps its contents back into the source when allowed by Minecraft.

The cursor must be empty and a matching container screen must be open. Creative inventory and local script menus are excluded. The return value reports whether the action was sent, not server acceptance. In [Aurora](../../examples/aurora_inventory.lua), hover a slot and press its target hotbar binding (default 1–9).
