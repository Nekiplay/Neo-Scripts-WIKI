# LuckPerms

Server scripts can read and modify permissions and groups through the optional LuckPerms API 5.5 integration. Load the module with `require("luckperms")` or use `server.luckPerms` (alias `server.luckperms`).

Run these calls on the server thread. From a worker thread, use `server.runTask`. Pass an online player entity, a player name or a UUID string as `player`. Group names and permission nodes are strings.

| Call | Returns | Behavior |
| --- | --- | --- |
| `lp.isAvailable()` | `boolean` | Checks whether the LuckPerms provider is ready. |
| `lp.hasPermission(player, permission)` | `boolean` | Checks effective permissions in the online player's current context. |
| `lp.groupHasPermission(group, permission)` | `boolean` | Checks effective group permissions in the server context. |
| `lp.getPrimaryGroup(player)` | `string?` | Returns the primary group name or nil if unavailable. |
| `lp.getGroups(player)` | `string[]` | Lists active group names including inherited groups. |
| `lp.getPlayersInGroup(group)` | `entity[]` | Lists online players with direct or inherited membership. |
| `lp.createGroup(group)` | `boolean` | Creates and saves a group; false if it already exists or LuckPerms is unavailable. |
| `lp.addToGroup(player, group)` | `boolean` | Adds an online player to an existing group and saves the user. |
| `lp.addPermission(player, permission, value?)` | `boolean` | Adds a permission node to an online player. `value` defaults to true. |
| `lp.addGroupPermission(group, permission, value?)` | `boolean` | Adds a permission node to a group. `value` defaults to true. |
| `lp.getPrefix(player)` | `string?` | Returns the effective prefix, or nil if unset/unavailable. |
| `lp.getSuffix(player)` | `string?` | Returns the effective suffix, or nil if unset/unavailable. |

Player modification and metadata methods operate on online players. If LuckPerms is unavailable or the player/group cannot be found, boolean methods return `false`, the primary group and prefix/suffix return `nil`, and list queries return empty tables. An unset permission evaluates to `false`. Group queries do not load offline players.

## Example

```lua
local lp = require("luckperms")

onPlayerJoin(function(event)
    local player = event.player
    if not lp.isAvailable() then return end

    local group = lp.getPrimaryGroup(player)
    if group then
        print(event.name, group, table.concat(lp.getGroups(player), ", "))
        print("Prefix", lp.getPrefix(player))
        print("Suffix", lp.getSuffix(player))
    end
end)

-- Run administrative changes on the server thread.
server.runTask(function()
    lp.createGroup("builder")
    lp.addGroupPermission("builder", "arena.build")
    lp.addToGroup("PlayerName", "builder")
end)
```

See the [server module](server.md) for player lookup and world paths.
