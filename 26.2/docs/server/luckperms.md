# LuckPerms

Server scripts can read permissions and groups through the optional LuckPerms API 5.5 integration. Load the module with `require("luckperms")` or use `server.luckPerms` (alias `server.luckperms`).

Run these calls on the server thread. From a worker thread, use `server.runTask`. Pass an online player entity, a player name or a UUID string as `player`. Both `group` and `permission` are strings.

| Call | Returns | Behavior |
| --- | --- | --- |
| `lp.isAvailable()` | `boolean` | Checks whether the LuckPerms provider is ready. |
| `lp.hasPermission(player, permission)` | `boolean` | Checks effective permissions in the online player’s current context. |
| `lp.groupHasPermission(group, permission)` | `boolean` | Checks effective group permissions in the server context. |
| `lp.getPrimaryGroup(player)` | `string?` | Returns the primary group name or nil if unavailable. |
| `lp.getGroups(player)` | `string[]` | Lists active group names including inherited groups. |
| `lp.getPlayersInGroup(group)` | `entity[]` | Lists online players with direct or inherited membership. |

Player checks use loaded LuckPerms data. If LuckPerms is unavailable or the target cannot be found, permission checks return `false`, the primary group is `nil` and list queries return empty tables. An unset permission also returns `false`. Group queries do not load offline players.

## Example

```lua
local lp = require("luckperms")

onPlayerJoin(function(event)
    if not lp.isAvailable() then return end
    local player = event.player
    local group = lp.getPrimaryGroup(player)
    if not group then return end

    print(event.name, group, table.concat(lp.getGroups(player), ", "))
    print("Player permission", lp.hasPermission(player, "arena.join"))
    print("Group permission", lp.groupHasPermission(group, "arena.join"))
    for _, member in ipairs(lp.getPlayersInGroup(group)) do
        print(member.uuid)
    end
end)
```

See the [server module](server.md) for player lookup and world paths.
