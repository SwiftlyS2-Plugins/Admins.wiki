# Admins and Groups

Admins and groups are rows in the `admins` and `groups` tables, which every server on the database shares. An entry applies on the servers it lists: there, the player gets its permissions and immunity when Steam authorises them.

---

## How permissions add up

- An admin gets their own permissions plus those of each of their groups that applies on this server.
- Their immunity is the highest of their own and those groups'.
- Changes made on another server apply within `Admins.DatabaseSyncIntervalSeconds`, `60` by default, or at once with `!reloadadmins`.

---

## Permissions

Each command's permission is on [Commands](Commands). Besides those:

| Permission | Grants |
|------------|--------|
| `admins.chat` | Receive admin chat — [Admin Tools](Admin-Tools#admin-chat) |
| `admins.notify` | A message when a player with punishments on record joins — [Admin Tools](Admin-Tools#record-alerts) |
| `admins.esp.alive` | ESP while alive — [Admin Tools](Admin-Tools#esp) |
| `admins.menu.bans`, `admins.menu.comms` | Banning, and gagging and muting, on this server from the menu |

A permission ending in `.*` grants every permission that starts with the part before it. `admins.*` covers the whole plugin. `admins.commands.*` covers every `admins.commands.` permission, so not `admins.command.admins`, `admins.command.groups`, `admins.command.reloadadmins`, `admins.command.serverid`, `admins.chat`, `admins.notify`, `admins.esp.alive` or the `admins.menu.` ones.

---

## Immunity

`ImmunityMode` decides when an admin may target another admin:

| `ImmunityMode` | An admin can target another admin when their immunity is |
|----------------|----------------------------------------------------------|
| `0` `IgnoreImmunity` | Anything |
| `1` `ProtectFromLowerAccess`, the default | **Higher than or equal to** the target's |
| `2` `ProtectFromEqualOrLowerAccess` | **Higher** than the target's |
| `3` `ProtectWithNoImmunityBypass` | **Higher** than the target's, or both are `0` |

Players with no admin entry on this server can always be targeted, and anyone can target themselves. The server console ignores immunity. Any other value stops admins targeting each other.

---

## Managing admins from the console

`sw_admins` and `sw_groups` in the server console, or `!admins` and `!groups` in chat. Lists are comma-separated; quote a value that contains spaces.

| Command | Does |
|---------|------|
| `sw_admins give <steamid64> <username> <immunity> [permissions] [groups] [servers]` | Make someone an admin on this server. An existing entry is overwritten, keeping its other servers |
| `sw_admins edit <steamid64> <field> <value>` | Change one field: `username`, `immunity`, `permissions`, `groups` or `servers`. `servers` replaces the whole list |
| `sw_admins remove <steamid64>` | Take the admin off this server. The entry is deleted once no server is left |
| `sw_admins list` | The admins of this server |
| `sw_groups give <name> <immunity> [permissions] [servers]` | Create a group on this server. An existing group is overwritten, keeping its other servers |
| `sw_groups edit <name> <immunity> [permissions] [servers]` | Change a group. Its permissions are replaced, so list all it keeps; the servers listed are added |
| `sw_groups remove <name>` | Take the group off this server. It is deleted once no server is left |
| `sw_groups list` | The groups of this server |

- `[servers]` are other servers, each by its number from `sw_serverid` or its GUID. `give` always adds this server.
- Create a group before putting admins in it.
- Usernames are unique. Group names match regardless of case.

### A first setup

Groups for the staff, and yourself as the owner:

```
sw_groups give owner 100 "admins.*"
sw_groups give admin 90 "admins.commands.*,admins.chat,admins.notify"
sw_groups give moderator 50 "admins.commands.admin,admins.commands.kick,admins.commands.ban,admins.commands.gag,admins.commands.mute,admins.chat"
sw_admins give 76561198000000000 "YourName" 100 "" "owner"
```

| Group | Can |
|-------|-----|
| `owner` | Everything, managing admins and groups included |
| `admin` | Every command and the menu, admin chat and record alerts. Not managing admins and groups |
| `moderator` | The menu; kick, ban, gag and mute on this server; admin chat |

---

## Several servers

An entry applies only on the servers it lists, and an admin gets nothing from a group that doesn't apply where they are. List the other servers on both:

```
sw_groups give owner 100 "admins.*" "2,3"
sw_admins give 76561198000000000 "YourName" 100 "" "owner" "2,3"
```

Run on server #1, this makes both apply on #1, #2 and #3. `sw_serverid` lists the numbers — [Database](Database#server-identity).
