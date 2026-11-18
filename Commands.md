# Commands

Chat: `!ban` (or `/ban`). Console: `sw_ban`. Command names are fixed; who may use one is set by granting its permission — [Admins and Groups](Admins-And-Groups).

---

## Targets

| Target | Example |
|--------|---------|
| Name, or part of one | `!slay kestrel` |
| `status` userid, with or without `#` | `!slay #3` |
| SteamID64, `STEAM_X:Y:Z` or `[U:1:N]` | `!ban 76561198000000000 7d Cheating` |
| An address, where the command takes `ip` | `!ban 203.0.113.7 1d Ban evasion` |
| `@me`, `@aim`, `@all`, `@t`, `@ct`, `@spec`, `@alive`, `@dead`, `@human`, `@bots` | `!freeze @t` |

- `@spec` includes players on no team; `@dead` only those on a team.
- A full name or a userid wins over part of a name. When more than one player matches, nobody is targeted.
- `!kick`, `!bring` and `!votekick` leave you out of a group.
- Bans, gags and mutes take one player, never a group, and also the SteamID of a player who is not on the server. A bot, or a player Steam has not authorised yet, has no SteamID to punish.

Lengths: `15s`, `30m`, `12h`, `7d`. `0` = permanent.

---

## Admin management

| Command | Permission | Description |
|---------|------------|-------------|
| `!admin [player]` | `admins.commands.admin` | Open the admin menu, or a player's page — [Menus](Menus). Players only |
| `!admins` | `admins.command.admins` | Manage admins — [Admins and Groups](Admins-And-Groups#managing-admins-from-the-console) |
| `!groups` | `admins.command.groups` | Manage groups |
| `!reloadadmins` | `admins.command.reloadadmins` | Reload admins and groups from the database now |
| `!serverid [list\|use <number>]` | `admins.command.serverid` | List the servers on the database, or make this server one of them — [Database](Database#server-identity) |

The last four use `admins.command.`, so `admins.commands.*` does not grant them.

---

## Bans

| Command | Permission | Description |
|---------|------------|-------------|
| `!ban <player\|steamid64\|ip> <time> <reason>` | `admins.commands.ban` | Ban on this server |
| `!globalban <player\|steamid64\|ip> <time> <reason>` | `admins.commands.globalban` | Ban on every server |
| `!banip <ip> <time> <reason>` | `admins.commands.ban` | Ban an address on this server. Kicks everyone on it |
| `!globalbanip <ip> <time> <reason>` | `admins.commands.globalban` | Ban an address on every server |
| `!unban <player\|steamid64\|ip>` | `admins.commands.unban` | Lift this server's bans |
| `!globalunban <player\|steamid64\|ip>` | `admins.commands.globalunban` | Lift global bans |
| `!unbanip <ip>` | `admins.commands.unban` | Lift this server's bans of an address |
| `!globalunbanip <ip>` | `admins.commands.globalunban` | Lift global bans of an address |
| `!excludeipban [player\|steamid64]` | `admins.commands.excludeipban` | Let a SteamID past bans on its address. Without a player, lists the 20 newest — [Punishments](Punishments#global-bans-and-addresses) |
| `!unexcludeipban <player\|steamid64>` | `admins.commands.excludeipban` | Remove that exclusion |

- In chat, a ban command without arguments opens the menu's steps for it — [Menus](Menus#giving-a-punishment).
- The unban commands also take the name a ban was recorded under.

---

## Gags and mutes

A gag blocks text chat, a mute voice, a silence both.

| Command | Permission | Description |
|---------|------------|-------------|
| `!gag <player\|steamid64\|ip> <time> <reason>` | `admins.commands.gag` | Gag on this server |
| `!mute <player\|steamid64\|ip> <time> <reason>` | `admins.commands.mute` | Mute on this server |
| `!silence <player\|steamid64\|ip> <time> <reason>` | `admins.commands.silence` | Gag and mute on this server |
| `!gagip`, `!muteip`, `!silenceip <ip> <time> <reason>` | as above | The same, for everyone on an address |
| `!ungag`, `!unmute`, `!unsilence <player\|steamid64\|ip>` | `admins.commands.ungag`, `.unmute`, `.unsilence` | Lift this server's |
| `!globalgag`, `!globalmute`, `!globalsilence`, and the `ip` forms `!globalgagip` … | `admins.commands.globalgag`, `.globalmute`, `.globalsilence` | On every server |
| `!globalungag`, `!globalunmute`, `!globalunsilence` | `admins.commands.globalungag`, `.globalunmute`, `.globalunsilence` | Lift global ones |

- In chat, a gag, mute or silence command without arguments opens the menu's steps for it.
- Lifting by a player on the server also lifts what was given to their address; by a name, what was recorded under it.

---

## Sessions

| Command | Permission | Description |
|---------|------------|-------------|
| `!sessions [player\|steamid64\|ip\|name]` | `admins.commands.sessions` | Connections of a player, a SteamID, an address or a name. Without one, the latest 10 on this server — [Sessions](Sessions) |
| `!who <player>` | `admins.commands.who` | Their userid, SteamID, address and time connected |

Both show IP addresses: grant them only to staff who may see those.

---

## Player commands

Every player command respects [immunity](Admins-And-Groups#immunity), except `!goto`.

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!kick <player> [reason]` | — | `admins.commands.kick` | Kick. In chat without arguments, opens the kick steps |
| `!slay <player>` | — | `admins.commands.slay` | Kill |
| `!slap <player> [damage]` | — | `admins.commands.slap` | Slap, with `0`–`100` damage |
| `!freeze <player>` | — | `admins.commands.freeze` | Stop their movement |
| `!unfreeze <player>` | — | `admins.commands.unfreeze` | Restore their movement |
| `!bury <player> [depth]` | — | `admins.commands.bury` | Move down, `10` units by default, up to `1000` |
| `!unbury <player> [depth]` | — | `admins.commands.unbury` | Move up, `15` units by default |
| `!blind <player> <hold_seconds>` | — | `admins.commands.blind` | Fade their screen to black for `0.1`–`60` seconds |
| `!unblind <player>` | — | `admins.commands.unblind` | Clear it |
| `!color <player> <r> <g> <b> [a]` | — | `admins.commands.color` | Tint, `0`–`255` per channel |
| `!glow <player> <r> <g> <b> [a]` | — | `admins.commands.glow` | A coloured glow, `0`–`255` per channel |
| `!shake <player>` | — | `admins.commands.shake` | Shake their view |
| `!beacon [player]` | — | `admins.commands.beacon` | Toggle a ring in their team colour, growing from them every 1.5 seconds, with a [sound](#beacon-sound). Without a player, on you |
| `!drug <player>` | — | `admins.commands.drug` | Toggle a shifting colour tint and a shake, until toggled off or they die |
| `!noclip [player]` | — | `admins.commands.noclip` | Toggle noclip. Without a player, for you |
| `!god <player>` | — | `admins.commands.god` | Toggle god mode |
| `!setspeed <player> [multiplier]` | `!speed` | `admins.commands.setspeed` | Speed, `0.1`–`10`. `1` = normal, the default |
| `!setgravity <player> [multiplier]` | `!gravity` | `admins.commands.setgravity` | Gravity, `0.1`–`10`. `1` = normal, the default |
| `!hp <player> <health> [armor] [helmet 0\|1]` | `!health` | `admins.commands.hp` | Health and armour, `0`–`100`. Armour `0` unless given |
| `!rename <player> <new_name>` | — | `admins.commands.rename` | Rename one player |
| `!givemoney <player> <amount>` | `!money` | `admins.commands.givemoney` | Add `1`–`16000` money |
| `!setmoney <player> <amount>` | — | `admins.commands.setmoney` | Set money, `0`–`16000` |
| `!respawn <player>` | — | `admins.commands.respawn` | Respawn a player on a team |
| `!hrespawn <player>` | `!1up` | `admins.commands.hrespawn` | Respawn where they last died |
| `!team <player> <ct\|t\|spec\|none>` | — | `admins.commands.team` | Move to a team. `3`, `2`, `1`, `0` work too |
| `!swap <player>` | — | `admins.commands.swap` | Move to the other team |
| `!goto <player>` | — | `admins.commands.goto` | Teleport behind one player. Players only |
| `!bring <player>` | — | `admins.commands.bring` | Teleport to you. Players only |
| `!giveitem <player> <item_name>` | `!give` | `admins.commands.giveitem` | Give an item, e.g. `weapon_ak47` |
| `!melee <player>` | — | `admins.commands.melee` | Take their weapons and give a knife |
| `!disarm <player>` | — | `admins.commands.disarm` | Take all their weapons |

---

## Server commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!restartround [delay]` | `!rr` | `admins.commands.restartround` | Restart the round after `0`–`300` seconds, `1` by default |
| `!map <map_name\|ws:workshop_id>` | `!changemap` | `admins.commands.map` | Change the map in 3 seconds. Refused while another change is on its way |
| `!say <message>` | — | `admins.commands.say` | Message in chat |
| `!csay <message>` | — | `admins.commands.csay` | Message in the centre of the screen |
| `!rcon <command>` | — | `admins.commands.rcon` | Run a server console command |
| `!clean` | — | `admins.commands.clean` | Remove dropped weapons |

---

## Admin tools

Players only — [Admin Tools](Admin-Tools).

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!esp` | `!wh`, `!xray` | `admins.commands.esp` | Toggle ESP |
| `!hide` | — | `admins.commands.hide` | Leave your team and the scoreboard |
| `!unhide` | — | `admins.commands.hide` | Come back, as a spectator |

---

## Votes

| Command | Permission | Description |
|---------|------------|-------------|
| `!vote <question> <option1> <option2> [option3...]` | `admins.commands.vote` | Ask everyone. Without arguments, reopens your ballot, for anyone |
| `!votekick <player>` | `admins.commands.votekick` | Vote on kicking a player. Yes needs more votes than No |
| `!votemap <map1> <map2> [map3...]` | `admins.commands.votemap` | Vote on the next map |

A vote lasts 30 seconds, in a menu shown to everyone on the server. The option with the most votes wins; a tie or no votes ends without a result.

---

## Beacon sound

A beacon is silent until your server's addon ships `Beacon.Sound`. Put this in a sound events file of the addon, e.g. `soundevents/admins.vsndevts`, then compile and publish the addon:

```
<!-- kv3 encoding:text:version{e21c7f3c-8a33-41c5-9977-a76d3a32aa0d} format:generic:version{7412167c-06e9-4698-aff2-e63eb59037e7} -->
{
    "admins.beacon_beep" = {
        "type" = "csgo_mega"
        "vsnd_files_track_01" = "sounds/tools/sfm/beep.vsnd"
        "volume" = 0.8
        "pitch" = 1.0
        "mixgroup" = "Default"
        "reverb_wet" = 0.0

        "instance_limit" = 0.0
        "block_matching_events" = false
        "block_match_entity" = false
        "block_duration" = 0.0
        "block_distance" = 0.0

        // Directional / 3D positioning
        "use_world_position" = true
        "use_entity_position_if_local_player" = true
        "set_child_position" = true
        "display_broadcast" = true

        // Occlusion
        "use_baked_occlusion" = true
        "occlusion_intensity" = 0.375
        "occlusion_frequency_scale" = 0.998

        // Distance-based volume falloff
        "use_distance_volume_mapping_curve" = true
        "distance_effect_mix" = 1.0
        "distance_volume_mapping_curve" =
        [
            [ 0.0,        1.0, 0.0, 0.0, 2.0, 3.0 ],
            [ 99999999.0, 1.0, 0.0, 0.0, 2.0, 3.0 ],
        ]

        // Stereo-to-mono blending with distance (key for directionality of stereo source files)
        "use_distance_unfiltered_stereo_mapping_curve" = true
        "distance_unfiltered_stereo_mapping_curve" =
        [
            [ 50.0, 1.0, 0.0, 0.0, 2.0, 3.0 ],
            [ 80.0, 0.0, 0.0, 0.0, 2.0, 3.0 ],
        ]

        "position_offset" =
        [
            0.0,
            0.0,
            20.0,
        ]
    }
}
```

Then set `Beacon.SoundEventsFile` to `"soundevents/admins.vsndevts"`; players hear it from the next map. Keep the `block_*` and `instance_limit` keys: without them the game drops repeats of the event, which `!beacon @all` makes many of. Another event name works, as long as `Beacon.Sound` matches it.
