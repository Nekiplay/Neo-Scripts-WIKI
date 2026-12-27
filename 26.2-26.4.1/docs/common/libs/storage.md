---
icon: database
---

# Storage

Use `require("storage")` in a client or server script to keep settings and counters across reloads and restarts. On the server, use `player.getData(namespace)` for a specific player's data. Both return the same five methods. Call them with a dot.

```lua
local storage = require("storage")
local launches = storage.increment("launches")
print("Script launches", launches)
```

## Choosing a store

| Access | Scope | Directory |
| --- | --- | --- |
| Client `require("storage")` | Script name, shared across worlds and servers in this game instance | `<game>/config/neoscripts/data/` |
| Server `require("storage")` | Script name in the current world save | `<world>/neoscripts/data/` |
| Server `player.getData(namespace)` | Player UUID and namespace in the current world save | `<world>/neoscripts/players/<player-uuid>/` |

Each store uses a JSON file named with a UUID derived from the script name or namespace. Renaming a script selects a different script store. Client and server stores do not sync.

Player storage defaults to the namespace `"default"`. Scripts using the same namespace share the player's data. Choose a distinct name such as `"arena.stats"` to keep it separate.

## Methods

| Call | Result |
| --- | --- |
| `storage.get(key, default)` | Stored value, or the optional default when missing. Omitting the default gives `nil`. Reading a default does not save it. |
| `storage.set(key, value)` | Saves the value and returns `true`. Passing `nil` removes the key. |
| `storage.exists(key)` | Returns `true` for any stored value, including `false` and `0`. |
| `storage.delete(key)` | Removes the key and returns `true` after writing, even if it was absent. |
| `storage.increment(key, amount)` | Adds the amount to a number, saves it and returns the new value. The starting value is 0 and the default amount is 1. Use a negative amount to subtract. |

## Client settings

A table returned by `get` is a copy. Call `set` after changing it.

```lua
local storage = require("storage")
local hud = storage.get("hud", { visible = true, scale = 1 })
hud.visible = not hud.visible
storage.set("hud", hud)

if storage.exists("oldHud") then
    storage.delete("oldHud")
end
```

## Server counters and player data

```lua
local storage = require("storage")

onPlayerJoin(function(event)
    local stats = event.player.getData("arena.stats")
    local visits = stats.increment("visits")
    storage.increment("totalJoins")
    event.player.sendMessage("Your visits: " .. visits)
end)
```

## Values and disk access

Use string keys. Values can be strings, booleans, finite numbers, or nested tables. Each table must have either string keys or consecutive integer keys starting at 1. Empty tables are saved as JSON objects. Mixed keys, sparse arrays, cycles, nesting deeper than 64 levels, functions and userdata are unsupported. Store a player's UUID or a table of coordinates instead of an entity or vector object.

Each call reads the store from disk. Changes rewrite the JSON file synchronously. Avoid calling these methods on every tick or render frame. Invalid values, nonnumeric counters and file errors can raise errors. Use `pcall` when a script needs to recover.

```lua
local storage = require("storage")
local ok, result = pcall(storage.increment, "balance", -5)
if ok then
    print("Balance", result)
else
    print("Could not update balance", result)
end
```
