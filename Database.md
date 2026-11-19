# Database

Admins stores everything in SwiftlyS2's `admins` connection, from `configs/database.jsonc`, and uses the default connection when there is none. MySQL, MariaDB, PostgreSQL and SQLite work. Servers on one database share their admins, groups and punishments, and each tells its own by its GUID.

---

## Tables

| Table | Holds |
|-------|-------|
| `admins` | Admin entries — [Admins and Groups](Admins-And-Groups) |
| `groups` | Groups |
| `servers` | One row per server, kept up to date by the server itself |
| `bans` | Bans — [Punishments](Punishments) |
| `sanctions` | Gags and mutes |
| `ip_ban_exclusions` | SteamIDs let past bans on their address |
| `player_sessions` | Connections — [Sessions](Sessions) |
| `VersionInfo` | The migrations applied |

---

## Server identity

`addons/swiftlys2/data/Admins/server_id.txt` holds the server's GUID. Admins, groups and punishments are tied to a server by it, so a new GUID detaches the server from all of them. Keep the file when you reinstall.

| Case | What happens |
|------|--------------|
| First start | A new GUID is written, unless `data/Admins.Core/server_id.txt` exists: that one is taken over |
| `server_id.txt` lost | The server takes over the record last seen at its address once that record has gone 10 minutes without a report; until then it runs as a new server. If another server keeps reporting from the address, this one stays new |
| `sw_serverid use <number>` | This server becomes that one at once, with its admins, groups and punishments |
| Two servers with the same `server_id.txt` | They share every admin and punishment; the console warns `Another server reports as this one` |

`sw_serverid` lists the servers on the database: number, hostname, address, when each last reported, and GUID.

---

## Several servers

| Goal | Setup |
|------|-------|
| One staff team everywhere | One database. List every server on each admin and group — [Admins and Groups](Admins-And-Groups#several-servers) |
| A staff team per server | One database. Give each entry its own server only |
| A ban on every server | `!globalban`, or **All servers** in the menu |
| Nothing shared | A different `admins` connection per server |

---

## Migrations

Admins creates and updates its tables when it loads, so the first start after an install or update needs a database user with `CREATE`, `ALTER` and `INDEX` rights. A failed migration stops Admins from loading.

### Without schema-change rights

On MySQL or MariaDB, have someone with the rights run this before upgrading from the beta plugins, then start Admins: it records the migrations as applied and changes nothing.

```sql
CREATE TABLE `player_sessions` (
  `Id` BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `SteamId64` BIGINT NOT NULL,
  `PlayerName` VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `PlayerIp` VARCHAR(64) CHARACTER SET utf8 NOT NULL,
  `Server` VARCHAR(64) CHARACTER SET utf8 NOT NULL,
  `ConnectedAt` BIGINT NOT NULL,
  `LastSeenAt` BIGINT NOT NULL,
  `DisconnectedAt` BIGINT NOT NULL DEFAULT 0
);
CREATE INDEX `IX_player_sessions_SteamId64` ON `player_sessions` (`SteamId64`);
CREATE INDEX `IX_player_sessions_PlayerIp` ON `player_sessions` (`PlayerIp`);
CREATE INDEX `IX_player_sessions_Server_ConnectedAt` ON `player_sessions` (`Server`, `ConnectedAt`);
CREATE INDEX `IX_player_sessions_Server_DisconnectedAt` ON `player_sessions` (`Server`, `DisconnectedAt`);

ALTER TABLE `bans` ADD COLUMN `Status` INT NOT NULL DEFAULT 0;
ALTER TABLE `sanctions` ADD COLUMN `Status` INT NOT NULL DEFAULT 0;
CREATE INDEX `IX_bans_Status_ExpiresAt` ON `bans` (`Status`, `ExpiresAt`);
CREATE INDEX `IX_sanctions_Status_ExpiresAt` ON `sanctions` (`Status`, `ExpiresAt`);

CREATE TABLE `ip_ban_exclusions` (
  `Id` BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `SteamId64` BIGINT NOT NULL,
  `PlayerName` VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `AdminSteamId64` BIGINT NOT NULL,
  `AdminName` VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `CreatedAt` BIGINT NOT NULL
);
CREATE UNIQUE INDEX `IX_ip_ban_exclusions_SteamId64` ON `ip_ban_exclusions` (`SteamId64`);

CREATE INDEX `IX_bans_SteamId64` ON `bans` (`SteamId64`);
CREATE INDEX `IX_bans_PlayerIp` ON `bans` (`PlayerIp`);
CREATE INDEX `IX_sanctions_SteamId64` ON `sanctions` (`SteamId64`);
CREATE INDEX `IX_sanctions_PlayerIp` ON `sanctions` (`PlayerIp`);

ALTER TABLE `servers` ADD COLUMN `LastSeenAt` BIGINT NOT NULL DEFAULT 0;

ALTER TABLE `bans`
  MODIFY COLUMN `PlayerName` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  MODIFY COLUMN `AdminName` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  MODIFY COLUMN `Reason` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;
ALTER TABLE `sanctions`
  MODIFY COLUMN `PlayerName` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  MODIFY COLUMN `AdminName` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  MODIFY COLUMN `Reason` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;
ALTER TABLE `servers` MODIFY COLUMN `Hostname` VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;
```

A new install without the rights needs them for its first start.
