---
icon: users
---

# Team race with a scoreboard

This server script runs a red versus blue match. Players choose sides and a referee awards points. The first team to reach five wins. The example uses [server commands](general.md#server-commands) and the [scoreboard API](/common/datatypes/scoreboard.md#teams).

## Run a round

1. Save the script as `<world>/neoscripts/scripts/team_race.lua`. Run `/slua load team_race`.
2. Join with `/raceside red` or `/raceside blue`. Use `/raceside leave` to leave. Existing members of unrelated teams keep their membership.
3. As an administrator, use `/racepoint red` or `/racepoint blue` to award a point. The console can also run these commands.
4. After five points the title shows the winner. Use `/racepoint reset` to reset both scores and keep the teams.
5. Run `/slua unload team_race` to remove the demo teams and objective. If the demo still controls the sidebar, it restores the previous objective.

Minecraft saves scoreboard data with the world. The script reserves `race_red`, `race_blue` and `race_points` and stops on a name conflict. This example uses the global sidebar. A color-specific sidebar can take precedence for players on that color.

```lua
-- Load with /slua load team_race. A referee awards points with /racepoint.
local server = require("server")
local board = require("scoreboard")
local previous = board.getDisplay("sidebar")
local teams, scores, winner = {}, nil, nil

-- Never take ownership of an existing team or objective.
assert(not board.getTeam("race_red") and not board.getTeam("race_blue")
    and not board.getObjective("race_points"), "Team race names are already in use")

registerUnloadCallback(function()
    if scores then
        local current = board.getDisplay("sidebar")
        if current and current.name == scores.name then
            board.setDisplay("sidebar", previous)
        end
        board.removeObjective(scores)
    end
    for _, team in pairs(teams) do team:remove() end
end)

for _, color in ipairs({ "red", "blue" }) do
    local team = assert(board.createTeam("race_" .. color, color:upper()))
    teams[color] = team
    team.color = color
    team.prefix = "[" .. color:upper() .. "] "
    team.friendlyFire = false
    team.collisionRule = "never"
end

scores = assert(board.createObjective("race_points", "dummy", "First to 5"))
local function reset()
    winner = nil
    scores.displayName = "First to 5"
    scores:setLine("red", "Red", 0)
    scores:setLine("blue", "Blue", 0)
end
reset()
board.setDisplay("sidebar", scores)

assert(registerCommand("raceside", function(name, args, sender, ctx)
    if not ctx.player then ctx.reply("Players only.") return false end
    local current = board.getPlayerTeam(ctx.player)
    if current and current.name ~= "race_red" and current.name ~= "race_blue" then
        ctx.reply("Leave your existing team first.")
        return false
    end
    if args[1] == "leave" then
        return board.removePlayerFromTeam(ctx.player)
    end
    local team = teams[args[1]]
    if not team then ctx.reply("Usage: /raceside red|blue|leave") return false end
    team:addPlayer(ctx.player)
    ctx.reply("Joined " .. team.displayName)
end, function(info)
    if info.argIndex == 1 then return { "red", "blue", "leave" } end
end))

assert(registerCommand("racepoint", function(name, args, sender, ctx)
    if args[1] == "reset" then reset() return end
    if winner then ctx.reply("Start another round with /racepoint reset.") return false end
    local color = args[1]
    if not teams[color] then ctx.reply("Usage: /racepoint red|blue|reset") return false end
    local points = scores:incrementScore(color)
    if points >= 5 then
        winner = color
        scores.displayName = teams[color].displayName .. " wins!"
        server.broadcast(scores.displayName)
    end
end, function(info)
    if info.argIndex == 1 then return { "red", "blue", "reset" } end
end, true))
```
