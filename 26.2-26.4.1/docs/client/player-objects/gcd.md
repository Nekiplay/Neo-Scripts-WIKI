# GCD

Use `require("gcd")` in new scripts. The old name `require("gdc")` remains available for compatibility.

Use the built-in `gcd` module to preview a rotation without moving the camera or sending a rotation request.

```lua
local gcd = require("gcd")
local player = require("player")

print("Sensitivity", gcd.getSensitivity())
print("Degrees per mouse step", gcd.getGCD())

local yaw, pitch = 42.37, -12.64
local result = gcd.getRotation(yaw, pitch)
if result then
    print("Predicted rotation", result.yaw, result.pitch)
    player.setServerRotation(yaw, pitch)
end
```

### `getSensitivity()`

Returns the current Minecraft mouse sensitivity as a number from 0 to 1. The default value of 0.5 corresponds to 100% in the settings menu.

### `getGCD()`

Returns the rotation step in degrees for the current sensitivity. At 0.5 sensitivity, one step is 0.15°.

### `getRotation(yaw, pitch)`

Previews the absolute angles for [player.setServerRotation](player/README.md) and its alias `player.setSilentRotation`. Pass the desired yaw and pitch in degrees. The rotation manager takes the shortest yaw path and rounds both changes to whole mouse steps relative to its current rotation. The resulting yaw can cross ±180°.

The preview assumes the request is accepted and the starting rotation and sensitivity stay the same. A higher-priority rotation or an inventory pause can prevent the request from taking effect.

### `getCameraRotation(yaw, pitch)`

Previews `player.setRotation`. This direct camera setter wraps yaw to ±180° and clamps pitch to ±90° without rounding the change to whole mouse steps.

Both preview functions return a table with numeric `yaw` and `pitch` fields, or `nil` if there is no local player or an angle is non-finite.
