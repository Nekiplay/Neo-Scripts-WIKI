---
description: Returned information about items
icon: sword
---

# Item

## Client models

`stack.getModel()` and `stack.model` return the first readable model selected for this stack in the GUI. `stack.getModels()` and `stack.models` return all active parts of a composite in order.

**Migration.** The `stack.model` property now returns a read-only model reference. Replace old string reads and assignments with `stack.model_id`, for example `stack.model_id = "ruby"`. Use `stack.item_model` to change the item definition ID.

The client reads the active pack definition at `items/<item_model>.json` in the component's namespace. It evaluates conditions, selects and numeric ranges for the current stack. Special renderers expose only their base JSON. Empty stacks, dedicated servers and selections without readable JSON return `nil`.

Each entry includes its model `id`, original `json`, optional `parent`, inherited `textures` with resolved aliases, optional `elements` and a one-based `group` index. A stone item resolves to `minecraft:block/stone`. Pass both cuboid and generated item models to `renderModel` for rotation in the HUD or world. Generated items use the texture outline to build side faces. Special renderer geometry is unavailable.

```lua
local stack = require("player").inventory.getStack(0)
local model = stack and stack.model
if model then
    print(model.id, model.parent)
    for slot, texture in pairs(model.textures) do
        print(slot, texture)
    end
end
```

## Client texture

`stack.getTexture()` and `stack.texture` return the full PNG resource ID for the first sprite of the current GUI model, falling back to its particle sprite, for example `minecraft:textures/item/diamond.png`. Pass it directly to a texture slot in `renderModel`. The actual stack is used, so component-based model overrides can change the result. A layered model returns one sprite.

`stack.texture_pack` identifies the active pack providing the PNG. A pack can replace the image without changing its ID. Mod namespaces are preserved. These lookups return `nil` on a dedicated server and when the sprite has no available PNG, including generated textures.

```lua
local stack = require("player").inventory.getStack(0)
if stack then
    local texture = stack.getTexture()
    if texture then print(texture, stack.texture_pack) end
end
```

`item.display_name` returns the formatted hover name. It omits Minecraft's chat brackets and preserves brackets typed into the name. Use `renderer.renderTooltip(x, y, item)` for the styled item tooltip.

## Variables

**count** (_number_)

**max\_count** (_number_)

**name** (_string_)

**id** (_number_) - numeric item ID

**identifier** (_string_) (example: minecraft:coal_ore)

**translation_id** (_string_) (example: item.minecraft.coal_ore)

**blockstate** ([block](block.md))

**display\_name** (_string_)

**is\_empty** (_boolean_)

**is\_stackable** (_boolean_)

**is\_enchanted** _(boolean)_

**is\_sword** (_boolean_) - is item in sword tag

**is\_pickaxe** (_boolean_)

**is\_axe** (_boolean_)

**is\_hoe** (_boolean_)

**is\_shovel** (_boolean_)

**is\_map** (_boolean_)

**is\_trident** (_boolean_)

**is\_instrument** (_boolean_)

**is\_shield** (_boolean_)

**is\_shears** (_boolean_)

**is\_mace** (_boolean_)

**is\_fishing_rod** (_boolean_)

**is\_block** (_boolean_) - is block item

**head\_texture** (_string_)

**skyblock\_id** (_string_)

**neu\_id** (_string_)

**uuid** (_string_)

**reforge\_modifier** (_string_)

**is\_recombobulated** (_boolean_)

**is\_museum\_donated** (_boolean_)

**lore** (_table list_)

**enchantments** / **ench** (_table list_, writable_) - vanilla enchantments

**hypixel\_enchantments** / **hypixel\_ench** (_table list_, writable_) - Hypixel enchantments with name and level fields

**model\_id** (_string_, writable_) - string model selector in custom model data used by resource packs.

**custom\_model\_data** (_number_, writable_) - numeric model selector in custom model data.

**item\_model** (_string_, writable_) - direct item model identifier, for example minecraft:item/diamond_sword.

**map** ([map](map.md))

**nbt** (_string_, writable_) - item NBT data in SNBT format. Assigning NBT requires the same item ID as the current stack.

**profile** (_table_) - player head profile of the item (only for items with a profile component, e.g. player heads):
* `id` (_table_) - UUID split into 4 numbers
* `name` (_string_)
* `properties` (_table list_) - properties with fields `name`, `value`, `signature` (e.g. the `textures` property)

**lores** - alias for `lore`

### Custom variables

Any unknown property name acts as a **custom variable** stored in the item's `CUSTOM_DATA` component. Works on both the server and the client. Values can be booleans, numbers, strings, lists (`{1, 2, 3}`) or tables (`{a = 1}`); reading returns the same shape (booleans are stored as NBT bytes, so they read back as numbers). Setting a variable to `nil` removes it.

> [!NOTE]
> Changes made on the **server** are permanent and synced to clients together with the item.
> Changes made on the **client** only modify the local copy of the item and are discarded when the server re-syncs the slot (e.g. on window reopen or item move).

**Example Usage (server):**

```lua
-- tag an item
item.my_data = { owner = "Neki_play", charges = 3 }
print(item.my_data.charges) -- 3
print(item.my_data.owner)   -- "Neki_play"

item.my_charges = 5
item.my_flag = true

-- delete
item.my_data = nil
```

**Example Usage (client):**

```lua
local player = require("player")
local item = player.inventory.getStack(0)
if item and not item.is_empty then
    print(item.my_charges) -- reads data written by a server script
end
```

## Functions

### `item["is_correct_tool"](block)`

Check if this item is the correct tool for mining a block.

**Parameters:**
* `block` ([block](block.md) or [BlockState](block.md)).

**Returns:**
* (boolean)

**Example Usage:**

```lua
local blocks = require("blocks")
local stone = blocks.getBlock("minecraft:stone")
print(item.is_correct_tool(stone))
```

## Settable Properties

```lua
local player = require("player")
local item = player.inventory.getStack(0)
if item then
    item.display_name = "§cCustom Name"
    item.count = 16
    item.lore = {"Line 1", "Line 2", "Line 3"}
end
```

Additional writable properties:

* **display\_name** (`nil`) - setting to `nil` removes the custom name
* **count** (_number_) - clamped between `1` and `max_count`
* **lore** / **lores** (_table_) - empty table removes the lore
* **profile** (_string or table_) sets the skin of a player head on Fabric and NeoForge for Minecraft 26.2 and 26.3. Reading the field returns a profile table or `nil`.

Set the profile once before drawing. Minecraft loads the skin asynchronously, so a default skin may appear on the first frames.

```lua
item.profile = "Notch"
-- Equivalent assignment
item.profile = { name = "Notch" }

-- Inside the 2D render callback
renderer.renderItemStack(10, 10, item, 2)
```

A four-integer `id` without a name also requests a skin lookup. Explicit `textures` properties take priority. Preserve the original `signature` when copying signed textures. Minecraft 26.3 may display a default skin for unsigned data.

```lua
item.profile = {
    -- optional, random UUID if omitted
    id = { 123456789, -2044773845, -1075434026, -1900000000 },
    properties = {
        {
            name = "textures",
            value = "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUv...."
        }
    }
}
```
