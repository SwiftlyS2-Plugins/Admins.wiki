# Installation

Admins replaces the five beta plugins; upgrading from them has its own steps — [Upgrading to 1.0](Upgrading-To-1.0).

---

## Requirements

- SwiftlyS2 1.5.3 or newer
- A database connection named `admins` in SwiftlyS2's `configs/database.jsonc` — MySQL, MariaDB, PostgreSQL or SQLite. Without one, Admins uses the default connection. To run without a database, set `UseDatabase` to `false`

---

## Steps

1. Unzip the release into `addons/swiftlys2/plugins/`.
2. Add the `admins` connection to `configs/database.jsonc`, or leave Admins on the default one.
3. Restart the server. The first start creates the tables, `config.jsonc` and the server's GUID.
4. Make yourself an admin from the server console — [Admins and Groups](Admins-And-Groups#a-first-setup).

A database Admins cannot reach, or one that is not MySQL, MariaDB, PostgreSQL or SQLite, stops Admins from loading.

---

## Where things are

| What | Path |
|------|------|
| Plugin | `addons/swiftlys2/plugins/Admins/` |
| Config | `addons/swiftlys2/configs/plugins/Admins/config.jsonc`, created on first start |
| Server GUID | `addons/swiftlys2/data/Admins/server_id.txt` — keep it when you reinstall: [Database](Database#server-identity) |
| Translations | `addons/swiftlys2/plugins/Admins/resources/translations/` — `en.jsonc`, `pt-BR.jsonc` |
| API contract | `addons/swiftlys2/plugins/Admins/resources/exports/Admins.Contract.dll` — [API Integration](API-Integration) |
| Tables | `admins`, `groups`, `servers`, `bans`, `sanctions`, `ip_ban_exclusions`, `player_sessions`, created on first start |

---

## Verify

| Check | Expect |
|-------|--------|
| Console, first start | `Registered server '<hostname>' (<ip>:<port>) as #1, <guid>.` |
| `sw_serverid` in the server console | This server, marked **this server** |
| `sw_admins list` | Your admin entry |
| `!admin` | The admin menu |
