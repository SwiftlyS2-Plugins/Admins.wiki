# Troubleshooting

Admins writes its warnings and errors to the server console. Check there first: most rows below quote what it prints.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| Admins does not load, with a missing method or type in the log | SwiftlyS2 older than the one Admins was built for | Update SwiftlyS2 |
| `Database driver '<name>' is not supported for the 'admins' connection` | The connection is not MySQL, PostgreSQL or SQLite | Fix it in `configs/database.jsonc` |
| Admins does not load, with a database error | The database cannot be reached, or the user may not change the schema | Check the connection. For the rights, see [Database](Database#without-schema-change-rights) |
| Commands answer twice, or as in the beta plugins | The beta plugins are still installed | Delete them — [Upgrading to 1.0](Upgrading-To-1.0#steps) |
| Config edits ignored | Edited another copy | `addons/swiftlys2/configs/plugins/Admins/config.jsonc` |
| Turned `UseDatabase` on, nothing is stored | It applies when Admins loads | Restart |
| The beta plugins' settings were not carried over | `config.jsonc` already existed | Copy them by hand — [Upgrading to 1.0](Upgrading-To-1.0#configuration) |

---

## Server identity

| Problem | Cause | Solution |
|---------|-------|----------|
| Every admin and ban gone after a reinstall | `server_id.txt` was lost, and the server runs under a new GUID | `sw_serverid`, then `sw_serverid use <number>` for its old record. Without it, the record is taken over once it has been silent for 10 minutes |
| `Generated a new server GUID` at every start | `addons/swiftlys2/data/Admins/` is wiped or not writable | Keep it on persistent storage |
| `Another server reports as this one` | Two servers have the same `server_id.txt`, one copied from the other | Delete the file on the copy and restart it |
| `No server_id.txt: server #<n> '<name>' reported from this address <time> ago` | A server without its file waits before taking over the record at its address | Expected. `sw_serverid use <n>` skips the wait |
| `Server #<n> '<name>' at this address is still running, so this server registers as a new one` | Another server reports from the same address | Expected. If this server is that record, stop the other one, then `sw_serverid use <n>` |

---

## Admins and permissions

| Problem | Cause | Solution |
|---------|-------|----------|
| An admin has no permissions here | Their entry, or their group, does not list this server | `sw_admins give` on this server, or list it — [Admins and Groups](Admins-And-Groups#several-servers) |
| A change made on another server takes up to a minute | `Admins.DatabaseSyncIntervalSeconds` is `60` | `!reloadadmins`, or lower it |
| `admins.commands.*` does not grant `!admins` | The management commands use `admins.command.` | Grant them by name |
| `Target player '<name>' has immunity level <n>.` | [Immunity](Admins-And-Groups#immunity) | Expected. An admin with higher immunity can |
| `'<x>' is not a server.` | A server number or GUID not in `sw_serverid` | Use a number it lists |
| `Failed to load admins and groups; keeping the previous list.` | The database could not be read | Check the database. The admins already loaded keep their permissions |

---

## Punishments

| Problem | Cause | Solution |
|---------|-------|----------|
| A ban from another server takes up to 30 seconds | `Bans.DatabaseSyncIntervalSeconds` is `30` | Expected; lower it for quicker kicks |
| Players who share an address with a globally banned one are kicked | `Bans.GlobalBansMatchIp` is `true` | `!excludeipban` them, or set it `false` — [Punishments](Punishments#global-bans-and-addresses) |
| `Only global bans apply to <name>. Use !globalunban.` | The ban is global | `!globalunban`, with `admins.commands.globalunban` |
| `Invalid IP address: <x>` from `!banip` | The `ip` forms take an address only | Pick **Match by: IP address** in the menu, or find the address with `!who` |
| `'<name>' has no SteamID: a bot, or a player still connecting.` | Steam has not authorised them yet | Wait, or punish their address |
| Players kicked with `Steam authorization failed.` | Steam could not authorise them, and `Bans.KickOnSteamAuthorizationFailure` is `true` | Expected during Steam outages. Set it `false` to let them in |
| `This needs the database, but UseDatabase is disabled.` | Lifting and the lists need the database | Turn `UseDatabase` on and restart |
| Punishments lifted by the beta plugins show as Expired | The beta plugins only ended them | Expected |
| No **Bans** or **Comms** in `!admin` | `UseDatabase` is `false`, or the admin may not ban, gag or mute | Expected |

---

## Sessions

| Problem | Cause | Solution |
|---------|-------|----------|
| No sessions recorded | `Sessions.Enabled` or `UseDatabase` is `false` | Set it `true` |
| **This year** shows less than a year | `Sessions.RetentionDays` deletes older sessions | Raise it, or set `0` |
| `Writing player sessions failed (…)` | The database could not be written | Check the database; sessions resume when it is back |

---

## Admin tools

| Problem | Cause | Solution |
|---------|-------|----------|
| Join and leave messages show twice | Another plugin prints them too | Set `Presence.ConnectMessages` to `false`, or turn the other off |
| `!hide` announces nothing | `Presence.ConnectMessages` is `false` | Expected |
| `Could not hide you: the game did not move you off your team.` | The game kept you on your team | Try `!hide` again |
| ESP shows nothing while alive | ESP is for the dead and spectators | Grant `admins.esp.alive`, or set `Esp.AllowWhileAlive` to `true` |
| Beacons are silent | Players don't have the sound | [Beacon sound](Commands#beacon-sound) |
| Team chat starting with `@` goes to the team | `Comms.EnableAdminChat` is `false` | Set it `true` |

---

## Menus and other plugins

| Problem | Cause | Solution |
|---------|-------|----------|
| Menu keys differ from [Menus](Menus#keys) | They are SwiftlyS2's | Change them in SwiftlyS2's `configs/menus/menus.jsonc` |
| `This menu could not be opened.` | Another plugin's entry failed: `Admin menu entry <id> failed to build its menu.` | Report it to that plugin |
| Another plugin's entry is missing | `Admin menu entry <id> failed to provide a title.` | Report it to that plugin |
| A plugin built for the beta plugins finds nothing | It asks for the beta interfaces | It needs an update — [API Integration](API-Integration#upgrading-from-v1) |
