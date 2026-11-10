# Configuration

`config.jsonc`, created on first start in `addons/swiftlys2/configs/plugins/Admins/`, holds every setting, under `"Main"`.

- Changes apply on save. **Restart needed** after turning `UseDatabase` on; `Beacon.SoundEventsFile` applies from the next map.
- A missing key is written back with its default at the next start.
- A list you write replaces the default list.

---

## Default file

```jsonc
{
  "Main": {
    "Prefix": "[[blue]SwiftlyS2[default]]",
    "UseDatabase": true,
    "TimeZone": "UTC",
    "ImmunityMode": 1,
    "Admins": {
      "DatabaseSyncIntervalSeconds": 60
    },
    "Bans": {
      "DatabaseSyncIntervalSeconds": 30,
      "Reasons": [ "Hacking", "Aimbot", "Wallhack", "SpeedHack", "Exploit", "Team Killing", "Team Flashing", "Spamming Mic/Chat", "Inappropriate Spray", "Inappropriate Language", "Inappropriate Name", "Ignoring Staff", "Team Stacking", "Other" ],
      "DurationsInSeconds": [ 1800, 3600, 21600, 86400, 604800, 2592000, 0 ],
      "KickOnSteamAuthorizationFailure": true,
      "GlobalBansMatchIp": true
    },
    "Comms": {
      "DatabaseSyncIntervalSeconds": 30,
      "Reasons": [ "Obscene language", "Insult players", "Admin disrespect", "Inappropriate language", "Spam", "Trading", "Other", "Advertisement", "Music in voice" ],
      "DurationsInSeconds": [ 1800, 3600, 21600, 86400, 604800, 2592000, 0 ],
      "EnableAdminChat": true,
      "AdminChatStartCharacter": "@"
    },
    "Sessions": {
      "Enabled": true,
      "RetentionDays": 90
    },
    "Kick": {
      "Reasons": [ "AFK", "Mic spam", "Toxic", "Bad name", "Other" ]
    },
    "Beacon": {
      "Sound": "admins.beacon_beep",
      "SoundEventsFile": ""
    },
    "Server": {
      "Maps": []
    },
    "Presence": {
      "ConnectMessages": true
    },
    "Status": {
      "Enabled": true,
      "Header": [
        "hostname : {hostname}",
        "map      : {map}",
        "players  : {humans} humans, {bots} bots ({maxplayers} max)",
        "---------players--------",
        "# userid name                     steamid             time     ping"
      ],
      "Row": "# {userid,-6} {name,-24} {steamid,-19} {duration,-8} {ping,4}",
      "Footer": [ "#end" ]
    },
    "Esp": {
      "AllowWhileAlive": false
    }
  }
}
```

The file Admins writes also carries a `//` comment above each setting.

---

## Main

| Setting | Default | Description |
|---------|---------|-------------|
| `Prefix` | `"[[blue]SwiftlyS2[default]]"` | Shown before every chat message. Colour tags work |
| `UseDatabase` | `true` | Store admins, groups and punishments in the database. With `false`, bans only kick, gags and mutes end when the player leaves, and admins come only from other plugins. **Restart** after turning it on |
| `TimeZone` | `"UTC"` | Time zone for dates, as an IANA or Windows id, e.g. `"Europe/Vilnius"`. An unknown id falls back to UTC |
| `ImmunityMode` | `1` | When an admin may target another admin: `0` always, `1` with higher or equal immunity, `2` with higher immunity, `3` with higher immunity, or both at `0` — [Admins and Groups](Admins-And-Groups#immunity) |

---

## Admins

| Setting | Default | Description |
|---------|---------|-------------|
| `DatabaseSyncIntervalSeconds` | `60` | Seconds between reloads of admins and groups, so changes from other servers apply. `0` = only on `!reloadadmins` |

---

## Bans

| Setting | Default | Description |
|---------|---------|-------------|
| `DatabaseSyncIntervalSeconds` | `30` | Seconds between checks of everyone on the server against the bans, so bans from other servers apply. `0` = only when a player joins |
| `Reasons` | 14 reasons | Offered by the ban menu. **Other reason** lets the admin type one |
| `DurationsInSeconds` | `[ 1800, 3600, 21600, 86400, 604800, 2592000, 0 ]` | Lengths offered by the ban menu, shortest first. `0` = permanent, listed last. **Other length** lets the admin type one |
| `KickOnSteamAuthorizationFailure` | `true` | Kick players Steam cannot authorise. `false` lets them in during Steam outages, with no ban or admin check until they authorise |
| `GlobalBansMatchIp` | `true` | A global SteamID ban also bans the address the player had when banned, on every server: anyone joining from it is kicked, admins included. Existing global bans too — [Punishments](Punishments#global-bans-and-addresses) |

---

## Comms

Gags, mutes and silences.

| Setting | Default | Description |
|---------|---------|-------------|
| `DatabaseSyncIntervalSeconds` | `30` | Seconds between reloads of everyone's gags and mutes, so those from other servers apply. `0` = only when a player joins |
| `Reasons` | 9 reasons | Offered by the gag and mute menu. **Other reason** lets the admin type one |
| `DurationsInSeconds` | `[ 1800, 3600, 21600, 86400, 604800, 2592000, 0 ]` | Lengths offered by the gag and mute menu, as for bans |
| `EnableAdminChat` | `true` | Team chat starting with `AdminChatStartCharacter` goes to the admins — [Admin Tools](Admin-Tools#admin-chat) |
| `AdminChatStartCharacter` | `"@"` | What a team-chat message starts with to reach the admins |

---

## Sessions

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Record every connection — [Sessions](Sessions) |
| `RetentionDays` | `90` | Days this server's finished sessions are kept. `0` = forever |

---

## Kick

| Setting | Default | Description |
|---------|---------|-------------|
| `Reasons` | `[ "AFK", "Mic spam", "Toxic", "Bad name", "Other" ]` | Offered by the kick menu, after **No reason**. **Other reason** lets the admin type one |

---

## Beacon

| Setting | Default | Description |
|---------|---------|-------------|
| `Sound` | `"admins.beacon_beep"` | Sound event a beacon plays on each pulse. `""` = silent — [Beacon sound](Commands#beacon-sound) |
| `SoundEventsFile` | `""` | Soundevents file to precache so players load `Sound`, e.g. `"soundevents/admins.vsndevts"`. Applies from the next map |

---

## Server

| Setting | Default | Description |
|---------|---------|-------------|
| `Maps` | `[]` | Maps on the menu's **Change map** page, e.g. `"de_dust2"` or `"ws:3070284539"`. **Other map** takes any installed map |

---

## Presence

| Setting | Default | Description |
|---------|---------|-------------|
| `ConnectMessages` | `true` | Admins' join and leave messages replace the game's. `false` also makes `!hide` silent — [Admin Tools](Admin-Tools#join-and-leave-messages) |

---

## Status

The `status` players see — [Admin Tools](Admin-Tools#status).

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Answer players' `status` with the lines below, leaving hidden admins out. The server console and RCON keep the game's |
| `Header` | 5 lines | Lines above the players. Placeholders: `{hostname}`, `{map}`, `{humans}`, `{bots}`, `{maxplayers}`, `{date}`, `{time}` |
| `Row` | `"# {userid,-6} {name,-24} {steamid,-19} {duration,-8} {ping,4}"` | One line per player. Placeholders: `{userid}`, `{name}`, `{steamid}`, `{duration}`, `{ping}`. `{name,-24}` pads or cuts to 24 columns, left aligned; `{ping,4}` to 4, right aligned |
| `Footer` | `[ "#end" ]` | Lines below the players. Same placeholders as `Header` |

---

## Esp

| Setting | Default | Description |
|---------|---------|-------------|
| `AllowWhileAlive` | `false` | Show ESP outlines while the admin is alive too. `false` = only while dead or spectating — [Admin Tools](Admin-Tools#esp) |
