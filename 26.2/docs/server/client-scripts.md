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
| accepted | The client started the script. |
| declined | The player declined, closed the prompt, or denied scripts from this server. |
| unavailable | The client did not register the Neo Scripts channel. |
| timeout | The request or prompt expired. |
| busy | The client is already handling a request. |
| error | Sending or starting the script failed. |
| disconnected | The player disconnected before responding. |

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

Use basenames in client rendering calls. Directories are not accepted. The client downloads assets only after the player accepts the request or the saved policy allows it. The script starts after every asset has been checked and installed.

Allowed assets are PNG, JPEG (.jpg or .jpeg), TTF, and OTF. Filenames may have 1–64 ASCII letters, numbers, underscores, and hyphens before the extension. A request may contain 16 distinct assets, up to 8 MiB each and 16 MiB total. Images are limited to 4096 pixels per side and 8,388,608 pixels total. Font sizes can range from 1 through 256 pixels.

Downloads are stored in a temporary request directory under the client's config/neoscripts/server-modules. Disconnecting unloads server scripts and removes downloaded files. Client-installed files with matching names are preserved. A server may also use files already present in its own modules folder with modules.loadScript.

## Server script network modules

Server-provided client scripts can require gcd/gdc, json, http, tcp, and udp. HTTP, HTTPS, TCP, and UDP connections are limited to the currently connected game server. HTTP redirects, proxy methods, listeners, HTTP servers, and local address queries are unavailable to these scripts. Disconnecting closes their network sockets.

## Limitations

Client Lua execution has no time or memory limit. A status response reports the client's result and is not proof of honest behavior. Do not use it to grant permissions or determine whether a player is cheating.