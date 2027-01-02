---
icon: keyboard
---

# Input

## getAttackProgress()

`require("player").input.getAttackProgress()` returns the vanilla attack indicator for the held weapon. It ranges from 0 to 1, where 1 means fully charged. It returns 0 without a player. This measures cooldown only and does not guarantee a critical hit. See `examples/client/aurora_hud.lua` for a dynamic crosshair.


## `getKeyboardLayout()`

Reads the active keyboard layout on the Minecraft client thread. Call it again after switching layouts.

The first result is a language code such as `"en"` or `"ru"`. The second identifies the layout.

* Windows returns an eight-digit hexadecimal keyboard layout identifier (KLID), such as `"00000409"` for US English.
* Linux with X11 or XWayland returns the active XKB layout and optional variant, such as `"ru"` or `"us(dvorak)"`. The language is estimated from the layout code and may be `nil` for unmapped layouts.
* On Wayland, including XWayland, a recognized Chinese input method takes precedence over the underlying keyboard layout. The results are `"zh"` and the engine ID, for example `"pinyin"`, `"libpinyin"`, `"rime"`, `"chewing"` or `"table:wubi86"`. This identifies the selected engine. Its internal ASCII mode or simplified/traditional character settings may change independently.
* The first call starts a background check using `fcitx5-remote -n` or `ibus engine`. Install the matching tool for your input framework. Repeated calls refresh the result at most twice per second. The first call may report the underlying layout until the check finishes.
* On native Wayland or when XKB metadata is missing, the fallback checks GLFW key labels. It estimates `"ru"` for standard Russian or `"en"` for Latin QWERTY. Several languages share those keys. The identifier is `nil`.

Unavailable values are `nil`. On unsupported platforms or outside the client thread the function returns `nil`.

```lua
local player = require("player")
local language, layoutId = player.input.getKeyboardLayout()
if language == "zh" then
    print("Chinese input", layoutId)
elseif language == "ru" then
    print("Russian input", layoutId)
end
```

## `attackEntity()`

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
local player = require("player")
player.input.attackEntity()
```

## `attackBlock()`

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
local player = require("player")
player.input.attackBlock()
```

## `mineBlock()`
* Mine current looking block

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
local player = require("player")
player.input.mineBlock()
```

## `setSelectedSlot(slot)`

**Parameters:**

* `slot` (number) (0-8 range).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local status = player.input.setSelectedSlot(0)
```

## `getSelectedSlot()`

**Returns:**

* (number) Range 0-8.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local slot = player.input.getSelectedSlot()
```

## `silentUse(slot)`

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local status = player.input.silentUse(0)
```

## `leftClick()`

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local status = player.input.leftClick()
```

## `rightClick()`

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local status = player.input.rightClick()
```

## `setPressedSprinting(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedSprinting(true)
```

## `setPressedJump(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedJump(true)
```

## `setPressedSneak(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedSneak(true)
```

## `setPressedForward(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedForward(true)
```

## `setPressedBack(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedBack(true)
```

## `setPressedLeft(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedLeft(true)
```

## `setPressedRight(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedRight(true)
```

## `setPressedAttack(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedAttack(true)
```

## `setPressedUse(enable)`

**Parameters:**

* `enable` (boolean).

**Returns:**

* (boolean) Return `true` if successfully.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
player.input.setPressedUse(true)
```

## `isPressedSprinting()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedSprinting()
```

## `isPressedJump()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedJump()
```

## `isPressedSneak()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedSneak()
```

## `isPressedForward()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedForward()
```

## `isPressedBack()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedBack()
```

## `isPressedLeft()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedLeft()
```

## `isPressedRight()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedRight()
```

## `isPressedAttack()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedAttack()
```

## `isPressedUse()`

**Returns:**

* (boolean) Return `true` if pressed.

**Example Usage:**

```lua
-- Example code showing how to use the function
local player = require("player")
local pressed = player.input.isPressedUse()
```

## Mouse capture

`player.input.grabMouse()` releases mouse capture and shows the cursor. `player.input.ungrabMouse()` captures the mouse and hides the cursor. Both return a boolean indicating whether the operation succeeded.

```lua
local player = require("player")
player.input.ungrabMouse() -- capture mouse
player.input.grabMouse()   -- release capture and show cursor
```
