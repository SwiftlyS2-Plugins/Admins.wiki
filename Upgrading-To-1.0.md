# Upgrading to 1.0

Admins 1.0 is one plugin in place of the five beta ones — `Admins.Core`, `Admins.Bans`, `Admins.Comms`, `Admins.Menu` and `Admins.SuperCommands` — and runs on their database as it is. It is a drop-in replacement once you delete the old plugins and check the few changes below.

---

## At a glance

| Area | Carries over | Needs you |
|------|--------------|-----------|
| Admins, groups, bans, gags and mutes | Everything, in the same tables | Nothing |
| Database | Every table and column | Schema-change rights on the first start — [Database](#database) |
| Server GUID | Taken over from `data/Admins.Core/server_id.txt` | Nothing |
| Config | Built from the `Admins.Core`, `Admins.Bans` and `Admins.Comms` configs | A look at the new settings — [Configuration](#configuration) |
| Commands and permissions | Every name, but 12 commands | Grant the global lift permissions; replace the removed commands — [Commands](#commands) |
| Immunity | Modes `0`–`2` | Mode `3` changed — [Immunity](#immunity) |
| Translations | — | Redo customised ones — [Translations](#translations) |
| Plugins that use the beta API | — | An update from their author — [Plugins using the Admins API](#plugins-using-the-admins-api) |

---

## Steps

1. Back up the database, `addons/swiftlys2/data/Admins.Core/server_id.txt` and any translations you customised.
2. Stop the server.
3. Delete `Admins.Core`, `Admins.Bans`, `Admins.Comms`, `Admins.Menu` and `Admins.SuperCommands` from `addons/swiftlys2/plugins/`. Left in place, they register every command a second time.
4. Unzip Admins into `addons/swiftlys2/plugins/`.
5. Start the server and check the console for the lines below.
6. Check that `sw_admins list` shows your admins and `!admin` → **Bans** your bans.
7. Once everything looks right, delete the old config folders, `configs/plugins/Admins.Core/` and the others, and `data/Admins.Core/`.

| Console line | Means |
|--------------|-------|
| `Imported server GUID <guid> from …/Admins.Core/server_id.txt.` | The server kept its admins and punishments |
| `Imported settings from the Admins.Core, Admins.Bans and Admins.Comms configs into …/config.jsonc.` | The beta plugins' settings were carried over |
| `Generated a new server GUID: <guid>.` | `data/Admins.Core/server_id.txt` was missing. Run `sw_serverid`, then `sw_serverid use <number>` for the record this server had under the beta plugins |

Servers sharing a database can be upgraded one at a time; beta and 1.0 servers run side by side on it.

---

## Configuration

`addons/swiftlys2/configs/plugins/Admins/config.jsonc` is built from the beta plugins' configs the first time Admins starts, only while it doesn't exist. Those files are left as they are.

| Beta file | Beta key | 1.0 key |
|-----------|----------|---------|
| `Admins.Core` | `Prefix`, `UseDatabase`, `TimeZone`, `ImmunityMode` | The same |
| `Admins.Core` | `AdminsDatabaseSyncIntervalSeconds` | `Admins.DatabaseSyncIntervalSeconds` |
| `Admins.Core` | `BansDatabaseSyncIntervalSeconds` | `Bans.DatabaseSyncIntervalSeconds` |
| `Admins.Core` | `SanctionsDatabaseSyncIntervalSeconds` | `Comms.DatabaseSyncIntervalSeconds` |
| `Admins.Bans` | `BansReasons`, `BansDurationsInSeconds` | `Bans.Reasons`, `Bans.DurationsInSeconds` |
| `Admins.Comms` | `CommsReasons`, `CommsDurationsInSeconds`, `EnableAdminChat`, `AdminChatStartCharacter` | `Comms.Reasons`, `Comms.DurationsInSeconds`, `Comms.EnableAdminChat`, `Comms.AdminChatStartCharacter` |
| `Admins.Menu` | `MenuColor` | Removed |

Settings new in 1.0 start at their defaults. These change what players and staff see:

| Setting | Default | Description |
|---------|---------|-------------|
| `Bans.GlobalBansMatchIp` | `true` | Global bans already in the database also ban the address recorded with them, on every server: anyone joining from it is kicked, admins included. Set `false`, or let players past with `!excludeipban` — [Punishments](Punishments#global-bans-and-addresses) |
| `Bans.KickOnSteamAuthorizationFailure` | `true` | As in the beta plugins, which always kicked. `false` lets players in during Steam outages |
| `Presence.ConnectMessages` | `true` | Admins' join and leave messages replace the game's. Another plugin printing its own doubles them |
| `Status.Enabled` | `true` | Players' `status` shows Admins' list, without hidden admins |
| `Sessions.Enabled` | `true` | Every connection is stored in `player_sessions` — [Sessions](Sessions) |

---

## Commands

Every command from the beta plugins keeps its name and permission, except:

| Beta | 1.0 |
|------|-----|
| `!gago`, `!muteo`, `!silenceo` and their `global` forms, `<steamid64> <time> <reason>` | Removed. `!gag`, `!mute`, `!silence` and their `global` forms take the SteamID64 |
| `!gagipo`, `!muteipo`, `!silenceipo` and their `global` forms, `<ip>` | Removed. `!gagip`, `!muteip`, `!silenceip` and their `global` forms take the address |
| `!banip`, `!gagip`, `!muteip`, `!silenceip` and their `global` forms took a player | They take an address only. For a player's, pick **Match by: IP address** in the menu, or look it up with `!who` |
| `!unban` lifted a SteamID's bans on every server, global ones included; `!ungag`, `!unmute`, `!unsilence` also lifted global ones | They lift this server's own. Global ones need `!globalunban`, `!globalungag`, `!globalunmute`, `!globalunsilence`, each with its own permission, such as `admins.commands.globalunban` |
| `!vote` always needed `admins.commands.vote` | A bare `!vote`, reopening your ballot, needs none |

Anything that sends a removed command through RCON needs the new form.

New commands: `!globalunban`, `!globalunbanip`, `!globalungag`, `!globalunmute`, `!globalunsilence`, `!excludeipban`, `!unexcludeipban`, `!sessions`, `!who`, `!drug`, `!esp`, `!hide`, `!unhide` and `!serverid` — [Commands](Commands). A group holding `admins.commands.*` gets all but `!serverid` at once, `!sessions` and `!who` included, which show IP addresses.

---

## Immunity

`ImmunityMode` `3` changed. In the beta plugins it let an admin with immunity `0` target every admin; in 1.0 they can target only admins who also have `0`. Modes `0`, `1` and `2` are unchanged — [Admins and Groups](Admins-And-Groups#immunity).

---

## Database

Nothing is renamed, retyped or deleted. The first start adds:

| Added | For |
|-------|-----|
| `player_sessions` table | [Sessions](Sessions) |
| `ip_ban_exclusions` table | `!excludeipban` |
| `Status` column in `bans` and `sanctions` | Telling lifted punishments from expired ones |
| Indexes on `bans` and `sanctions` | Finding a player's punishments quickly |
| `LastSeenAt` column in `servers` | When each server last reported |

- Punishments lifted by the beta plugins show as **Expired**, not **Unbanned**.
- On MySQL and MariaDB, player and admin names on punishments, sessions and IP ban exclusions are widened to utf8mb4, as are reasons and server hostnames, so they also store emoji and decorative letters. Admin usernames and group names are not. Large `bans` and `sanctions` tables make the first start take longer.
- The first start needs a database user with `CREATE`, `ALTER` and `INDEX` rights. Without them Admins does not load: have the SQL run by hand first — [Database](Database#without-schema-change-rights).

---

## Translations

One file per language, in `addons/swiftlys2/plugins/Admins/resources/translations/`, replaces the five plugins' files. Most keys changed, so redo customised translations against the new `en.jsonc`. 1.0 ships English and Brazilian Portuguese.

---

## Plugins using the Admins API

The beta contracts, `Admins.Core.Contract` and the others, are gone, with their `…V1` keys. A plugin built against them finds nothing until it is rebuilt against `Admins.Contract` — [API Integration](API-Integration#upgrading-from-v1).

---

## Going back

Remove Admins and reinstall the five beta plugins: they run on the upgraded database, whose additions have defaults they never touch. They use their own configs and `data/Admins.Core/server_id.txt` again, so restore those from step 1 if you deleted them. Sessions, IP ban exclusions and the IP matching of global bans stop.
