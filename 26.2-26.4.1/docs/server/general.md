---
icon: gears
---

# General

Global functions available in every server script.

## Server commands

Register commands in a server script with `registerCommand(name, callback, suggestions, adminOnly)`. The last two arguments are optional. Players can use these commands without a client script. The server console can run them too.

```lua
registerCommand("hello", function(name, args, sender, ctx)
    ctx.reply("Hello, " .. (args[1] or sender) .. "!")
end)
```

Save the script under `<world>/neoscripts/scripts/hello.lua`, run `/slua load hello`, then try `/hello` and `/hello Alex`.

### Registration and access

Use a lowercase command name without a slash. Start with a letter, digit or underscore. Later characters may also include dots and hyphens. Registration returns `true` on success and `false` for invalid names, invalid callbacks or occupied names. Existing commands keep their owners.

**Commands are public by default.** Pass `true` as the fourth argument to require Minecraft's `COMMANDS_ADMIN` permission for execution and suggestions. Use `nil` for the third argument if you have no completions.

```lua
registerCommand("staffcheck", function(name, args, sender, ctx)
    ctx.reply("Admin access confirmed for " .. sender)
end, nil, true)
```

Call `unregisterCommand("hello")` from the owning script to remove a command. It returns `false` if the command is missing or belongs to another script. Unloading the script removes its commands automatically. Connected players receive an updated command tree on a server tick. After `/reload`, the script commands are restored unless another command now occupies a name. Register and remove commands on the server thread. Use `server.runTask` from a worker thread.

### Command callback

The first three arguments match the [client API](/client/general/general.md). Server callbacks also receive a fourth argument, `ctx`.

| Value | Meaning |
| --- | --- |
| `name` | Registered name without the slash |
| `args` | One-based list of words separated by spaces. Quotes are ordinary characters. |
| `sender` or `ctx.sender` | Command source name |
| `ctx.player` | [Entity](/common/datatypes/entity.md) for a player source, otherwise `nil` |
| `ctx.rawArgs` | Unsplit argument text, useful for messages with spaces |
| `ctx.reply(text)` | Send a message to the command source |

Return `false` for result 0, a number for a custom integer result, or leave out the return statement for result 1. Validate arguments before performing an action. Never forward unchecked player input to a console command.

### Tab completion

The optional suggestions function receives one table. Return a string, a list of strings or a list containing entries such as `{ text = "name", tooltip = "Show your player name" }`. The server matches the current prefix without regard to case and replaces only the current word.

| Field | Example while completing `/mymenu n` |
| --- | --- |
| `input`, `currentArg` | `"n"` |
| `argIndex` | `1` |
| `args` | `{}`, only completed words |
| `fullInput` | Full input supplied by Brigadier |
| `sender`, `player` | Source name and optional player entity |

### Example menu command

Save this as `menu_command.lua` in the server scripts directory. Run `/slua load menu_command`, type `/mymenu ` and press Tab. Try `/mymenu name`, then click the name tag to close the [menu](containers.md). The console receives a message because it has no player inventory.

```lua
-- Load with /slua load menu_command. Try /mymenu or /mymenu name.
local server = require("server")
local windows = setmetatable({}, { __mode = "k" })

local function run(name, args, sender, ctx)
    if not ctx.player then
        ctx.reply("Only players can open this menu.")
        return false
    end

    local page = args[1] or "home"
    if #args > 1 or (page ~= "home" and page ~= "name") then
        ctx.reply("Usage: /" .. name .. " [home|name]")
        return false
    end

    local menu = server.openContainer(ctx.player, "chest", "Welcome, " .. sender, 1)
    if not menu then return false end
    windows[menu] = true
    menu:setItem(4, {
        id = "minecraft:name_tag",
        name = page == "name" and sender or "Hello, " .. sender,
        lore = { "Click to close" }
    })
end

local function suggest(info)
    if info.argIndex == 1 then
        return { "home", { text = "name", tooltip = "Show your player name" } }
    end
    return {}
end

assert(registerCommand("mymenu", run, suggest), "Could not register /mymenu")

registerSlotClick(function(event)
    if not event.container or not windows[event.container] then return end
    if event.slot == 4 and event.action == "PICKUP" then
        event.container:close()
    end
    return false
end)
```

## `print(...)`

Prints a message to the server log.

**Parameters:**

* `...` - Any values, separated by spaces.

**Example Usage:**

```lua
print("Hello from the server!", 42, true)
```

## `currentScriptName`

Name of the currently running script.

**Returns:**

* (string) Script name.

**Example Usage:**

```lua
print("My name is " .. currentScriptName)
```

## `modVersion`

Current version of the Neo Scripts mod, taken from the Fabric mod metadata.

**Returns:**

* (string) Mod version, for example `"1.2.2.0.4"`.

**Example Usage:**

```lua
print("Neo Scripts " .. modVersion)
```

## `require(module)`

Loads a module by name. System modules (`server`, `json`, `threads`, etc.) and local script modules from the scripts directory are supported.

**Parameters:**

* `module` (string) - Module name or path.
* `cache` (boolean) - Optional. Cache the module return value so subsequent requires return it instantly (default `false`).

**Example Usage:**

```lua
local server = require("server")
local mylib = require("mylibs/utils", true)
```
