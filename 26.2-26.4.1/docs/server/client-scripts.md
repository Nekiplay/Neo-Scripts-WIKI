---
icon: laptop-code
---

# Client scripts

A server can ask an online Neo Scripts client to run Lua source with server.requestClientScript. The client follows its saved Ask, Deny, or Allow policy for the server address. The request returns an ID, or nil if that player already has a pending request.

~~~
local server = require("server")

onPlayerJoin(function(event)
    local id = server.requestClientScript(event.player, "welcome", [[
        local player = require("player")
        register2DRenderer(function(renderer)
            renderer.renderText(10, 10, "Welcome, " .. (player.getName() or "player"))
        end)
    ]])
    if not id then print("The client already has a pending request") end
end)

onClientScriptStatus(function(event)
    print(event.player.name, event.id, event.status)
end)
~~~

The player entity can be passed directly from onPlayerJoin. The server waits up to five seconds for the client to finish joining and negotiate the channel. onClientScriptStatus fires once in the script that created the request.

| Status | Meaning |
|---|---|
| accepted | The client started all requested scripts. |
| declined | The player declined, closed the prompt, or denied scripts from this server. |
| unavailable | The client did not register the Neo Scripts channel. |
| timeout | The request or prompt expired. |
| busy | The client is already handling a request. |
| error | Sending or starting the script failed. |
| disconnected | The player disconnected before responding. |

## Multiple scripts in one request

Use `server.requestClientScripts(player, name, scripts, files?)` to queue a batch.
The existing `server.requestClientScript` also accepts an array as its third argument.
One ID, one policy decision and one final status cover the entire batch.
Both peers need a version with batch support.

~~~lua
local server = require("server")
local pending = {}

local scripts = {
    {
        file = "hud/main.lua",
        lines = {
            'local theme = require("theme", true)',
            'local shared = require("shared", true)',
            'print(shared.title, theme.color)',
        }
    },
    {
        file = "menu/main.lua",
        lines = [[
            local theme = require("theme", true)
            local shared = require("shared", true)
            print(shared.title, theme.color)
        ]]
    }
}

local files = {
    {file = "hud/theme.lua", lines = 'return {color = "blue"}'},
    {file = "menu/theme.lua", lines = 'return {color = "green"}'},
    {file = "shared.lua", lines = 'return {title = "Neo Scripts"}'},
}

onPlayerJoin(function(event)
    local id = server.requestClientScripts(event.player, "welcome", scripts, files)
    if id then pending[id] = true end
end)

onClientScriptStatus(function(event)
    if not pending[event.id] then return end
    pending[event.id] = nil
    print("welcome", event.id, event.status)
end)
~~~

This example prints `Neo Scripts blue` and `Neo Scripts green`. Both entries use
the same module name, and each finds its own copy next to its main file.

| Entry in the scripts array | How it runs |
|---|---|
| `"print('hello')"` | One script containing this code |
| `{lines = {"local x = 1", "print(x)"}}` | One script formed by joining lines with a newline |
| `{file = "hud/main.lua", lines = source}` | Inline code with a virtual filename. The server does not read the file |
| `{file = "hud/main.lua"}` | Read a Lua file under the server's `config/neoscripts/server-modules/` |

The optional files array accepts disk filenames such as `"hud/theme.lua"`,
`"logo.png"` and `"sky.fsh"`, or inline modules with both `file` and `lines`.
A file in this array runs only when required. List each path once. String entries
in the scripts array are always code. Unnamed entries use `entry_1.lua`,
`entry_2.lua` and so on, based on their position.

The client starts entries in order in separate script environments after all
files arrive. A failure stops startup and unloads entries already started for
the request. Side effects such as printed messages can remain.
`accepted` indicates that every entry started. The player can still have only
one pending request at a time.

### Module lookup

For `require("theme")` inside `hud/main.lua`, the client checks `hud/theme.lua`,
then `theme.lua` at the request root, then the allowed built-ins.
Nested modules use their own folder, including in callbacks. Both
`require("ui.colors")` and `require("ui/colors.lua")` work.
Use `require("theme", true)` to cache the result by resolved path for that entry.
Downloaded Lua stays in request memory. The resolver cannot read local client scripts.

Each batch accepts 1–32 entries and up to 512 files including those entries.
Each Lua file must contain 1–30000 UTF-8 bytes of nonblank source. Bytecode is rejected.
Lua paths use forward slashes and up to 240 characters including the extension.
Each folder and filename stem uses 1–64 ASCII letters, digits, underscores or hyphens.
Paths must be unique ignoring case. Absolute paths, parent segments and reserved
device names are rejected.


## Common item scripts without a restart

Mark a batch entry with `common = true`. The server evaluates these entries when
queueing the request. After approval, the client evaluates the same Lua files
before starting the ordinary client entries. File paths and relative `require`
follow the same rules as other batch scripts.

~~~lua
-- Server script. Clients need a version with common item support.
local server = require("server")
local pending = {}

local scripts = {
    {
        file = "common/items.lua",
        common = true,
        lines = [[
            local content = require("content")
            local settings = content.createSettings({
                name = "Minigame Token",
                maxStackSize = 16,
                model = "minecraft:emerald"
            })
            assert(content.registerItem("minigame:token", settings))
        ]]
    }
}

onPlayerJoin(function(event)
    local id = server.requestClientScripts(event.player, "minigame", scripts)
    if id then pending[id] = true end
end)

onClientScriptStatus(function(event)
    if not pending[event.id] then return end
    pending[event.id] = nil
    if event.status == "accepted" then
        event.player.giveItem("minigame:token", 2)
        -- Operators can also use /give @s minigame:token 2
    end
end)
~~~

Use `/give @s minigame:token 2` as an operator after the request is queued.
The server console can use `give PlayerName minigame:token 2`. Vanilla selector,
permission and count checks still apply. The item argument accepts the plain
custom ID without a component suffix. Lua can also use
`require("items").getFromIdentifier("minigame:token")` and `stack.identifier`.

The common environment offers `require("content")`, modules in this request,
basic assertions and iteration. It supports `content.createSettings(table)`
and `content.registerItem(id, settings)` with these fields.

| Field | Meaning |
|---|---|
| `name` | Display name, defaults to the custom ID |
| `base` | Vanilla item whose gameplay behavior is used, defaults to `minecraft:paper` |
| `maxStackSize` | Integer from 1 to the base item's stack limit |
| `model` | Item model ID, defaults to the base ID |
| `texture` | PNG or JPEG filename in the files array, mutually exclusive with model |

For a custom sprite, replace `model = "minecraft:emerald"` with
`texture = "token.png"` and pass `{"token.png"}` as the fourth argument.
The client reloads resources in the same game session. Use a square sprite.
The client checks the item models after loading resources. A missing model
causes an `error` response. Wait for `accepted` before giving the player the item.

A batch can declare up to 256 items. Use unique IDs such as `minigame:token`.
These stacks store the Lua ID in custom data alongside vanilla item components.
Their numeric registry ID and gameplay behavior belong to the base item.
Vanilla recipes and predicates may therefore match the base item. This is
separate from startup registration of native items, blocks and recipes.
Client definitions and models expire on disconnect. The server removes the
definitions when the owning script unloads. Send the package to each joining
client so saved stacks display their custom models again.


## Client Lua API

Scripts sent by the server can use client events, including input, chat, game, 2D rendering, and ImGui events. They can require player, world, imgui, gcd (gdc alias), json, http, tcp, and udp.

modules.loadScriptFromCode(source) runs code in the calling script environment. modules.loadScript(filename) loads a helper Lua file from the server modules directory. Both keep the server script restrictions. Client events and loaded scripts are unloaded on disconnect.

## Server modules and assets

The server reads requested assets from its config/neoscripts/server-modules directory. Neo Scripts creates this directory automatically. Pass an optional fourth argument containing a list of filenames.

~~~
local id = server.requestClientScript(player, "welcome", [[
    local imgui = require("imgui")
    registerImGuiInitEvent(function()
        imgui.createFontObject("heading.ttf", false, true, 18)
    end)
    register2DRenderer(function(renderer)
        renderer.renderImage("logo.png", 10, 10, 64, 64)
    end)
]], { "logo.png", "heading.ttf" })
~~~

Use basenames in client rendering calls. Only Lua files support subdirectories. The client downloads assets only after the player accepts the request or the saved policy allows it. The script starts after every asset has been checked and installed.

Allowed files include Lua source, PNG, JPEG, GIF (up to 32 MiB), GLSL shaders (up to 1 MiB), TTF and OTF. Filenames may have 1–64 ASCII letters, numbers, underscores, and hyphens before the extension. A request may contain up to 512 distinct assets, subject to per-type limits. Images are limited to 4096 pixels per side and 8,388,608 pixels total. Font sizes can range from 1 through 256 pixels.

Downloaded media and shaders are stored in a temporary request directory under the client's config/neoscripts/server-modules. Disconnecting unloads server scripts and removes downloaded files. Client-installed files with matching names are preserved. The separate modules.loadScript helper uses files installed by the client in its server-modules folder.

## Server script network modules

Server-provided client scripts can require gcd/gdc, json, http, tcp, and udp. HTTP, HTTPS, TCP, and UDP connections are limited to the currently connected game server. HTTP redirects, proxy methods, listeners, HTTP servers, and local address queries are unavailable to these scripts. Disconnecting closes their network sockets.

## Limitations

Client Lua execution has no time or memory limit. A status response reports the client's result and is not proof of honest behavior. Do not use it to grant permissions or determine whether a player is cheating.

## Common block scripts

Send this entry in the same scripts array as the items. Include `logo.png` in
the files array. Wait for `accepted` before giving the blocks to that player.

~~~lua
local entry = {
    file = "common/blocks.lua", common = true,
    lines = [[
        local content = require("content")
        assert(content.registerBlock("minigame:logo", {
            slot = 7, name = "Logo Block", texture = "logo.png",
            hardness = 1.5, resistance = 6, sound = "stone"
        }))
        assert(content.registerBlock("minigame:ice", content.blockSettings({
            slot = 8, model = "minecraft:block/diamond_block", friction = 0.98
        })))
    ]]
}
~~~

`registerBlock` returns the ID and creates the matching placeable item.
A batch accepts up to 256 combined declarations. Each block needs a unique
**permanent slot** from 0 to 255. Both loaders reserve separate Minecraft blocks
and block items at startup. F3 and chunk palettes use `neoscripts:runtime_block_7`
for slot 7. Never reuse a slot in an existing world. Resend the same declarations
on every join, including after server restarts. Before they load, saved blocks
use vanilla fallback models. Players without Neo Scripts see the corresponding vanilla blocks and cannot receive scripts.

| Setting | Meaning |
|---|---|
| `name`, `maxStackSize` | Item display name and stack limit (1..64) |
| `texture` or `model` | Bundled square PNG/JPEG on all cube faces or an existing vanilla block model (default `minecraft:block/stone`) |
| `hardness`, `instabreak` | Mining hardness (default 1.5, -1 prevents normal mining). Instant break overrides it with 0 |
| `resistance`, `friction` | Blast resistance (default 1.5) and friction (0..1, default 0.6) |
| `speedFactor`, `jumpFactor` | Movement and jump multipliers (0..4, default 1) |
| `sound` | SoundType name such as `stone`, `glass`, `wood` |
| `collision` or `noCollision` | Solid by default. Choose one flag |
| `facing` | `"fixed"` (default), `"player"` toward the player, `"look"` along horizontal look, or `"face"` outward from the clicked face, including up and down |
| `stairs` | `true` is equivalent to using `content.registerStairs` |
| `shape` | Shared outline and collision, independent of the model. Defaults to a full cube |
| `hitbox` | Overrides the targeting outline |
| `collisionShape` | Overrides physical collision. Set `collision=false` or `noCollision=true` to walk through the block |

Each shape accepts one box or a list of 1–16 boxes. Use `{x1,y1,z1,x2,y2,z2}` or `{from={x1,y1,z1},to={x2,y2,z2}}` with increasing coordinates on each axis in 0..16. A single shape field supplies both shapes. For example, this block has a stepped outline and a flat collision surface.

```lua
local content = require("content")
content.registerBlock("demo:step", {
    slot = 9,
    hitbox = {{0,0,0,16,8,16}, {0,8,8,16,16,16}},
    collisionShape = {0,0,0,16,8,16}
})
```

Design the model, hitbox and collision facing north. All three rotate together on placement. For stairs, Minecraft selects the direction and top/bottom half and updates inner and outer corners as neighbors change. Stairs connect to vanilla and custom stairs in the same half. Omit `facing`, `shape`, `hitbox` and `collisionShape` for stairs. You can still disable collision.

```lua
local content = require("content")
content.registerBlock("demo:display", {
    slot = 10, facing = "player", model = "minecraft:block/furnace"
})
content.registerStairs("demo:oak_steps", {
    slot = 11, model = "minecraft:block/oak_stairs", sound = "wood"
})
```

Stairs default to stone stairs. Use an existing vanilla stair model with matching `_inner` and `_outer` variants or supply a bundled `texture` for all three models. Slot 11 uses `neoscripts:runtime_stairs_11`. Keep both the slot and the block kind permanent. All block types share the same 256-slot limit.

### Additional common block types

Use these calls inside a common script. Include `logo.png` in the request or omit `texture` for the default vanilla appearance.

~~~lua
content.registerSlab("minigame:slab", {slot = 12, texture = "logo.png"})
content.registerFence("minigame:fence", {slot = 13, texture = "logo.png"})
content.registerDoor("minigame:door", {slot = 14, texture = "logo.png"})
content.registerTrapdoor("minigame:trapdoor", {slot = 15, texture = "logo.png"})
content.registerContainer("minigame:container", {slot = 16, texture = "logo.png"})
content.registerWorkstation("minigame:workstation", {slot = 17, texture = "logo.png"})
~~~

The defaults are stone slabs, oak fences, oak doors, oak trapdoors, barrels (27 slots) and crafting tables (3×3). Use a matching vanilla model such as `model = "minecraft:block/spruce_fence"` instead of a texture to reuse its variants. Omit facing and shape settings. Minecraft selects the placement and connections. Server packages use a settings table as the second argument. Local startup scripts have separate signatures and can define custom menus.

Other startup settings are rejected. The common environment accepts plain tables,
`content.createSettings` and `content.blockSettings`. Keep interaction callbacks in
the server script. Use `registerUseBlockCallback` or `registerBreakBlockBeforeCallback`
and check `event.blockstate.identifier`. Each placed state has a numeric
`blockstate.id` that can vary with orientation and corners. Compare `blockstate.identifier` for the logical ID. Resolve the state with `require("blocks").getFromIdentifier("minigame:logo")`.

Operators can use `/give @s minigame:logo 4`, `/setblock ~ ~ ~2 minigame:logo`
and `/fill ~1 ~ ~2 ~3 ~ ~2 minigame:ice`. Use plain IDs as the block to place.
The mod repository contains `examples/server/common_blocks.lua` and
`examples/server/common_two_items.lua` with assets in `examples/server/server-modules/`.
