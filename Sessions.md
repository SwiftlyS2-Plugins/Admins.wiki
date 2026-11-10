# Sessions

Admins keeps every connection in the `player_sessions` table: the account, its name and IP address, the server, and when it started and ended. Nothing is kept while `Sessions.Enabled` or `UseDatabase` is off.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `Sessions.Enabled` | `true` | Record every connection |
| `Sessions.RetentionDays` | `90` | Days this server's finished sessions are kept. `0` = forever |

Each server deletes only its own old sessions, at start and every 6 hours.

---

## Looking up a player

| Typed | Shows |
|-------|-------|
| `!sessions` | The latest 10 connections to this server |
| `!sessions <player\|steamid64>` | Their newest connections on every server, how many and how long they played, and the other accounts that connected from their addresses |
| `!sessions <ip>` | Every account that connected from that address |
| `!sessions <name>` | The account with that name, from the newest 5000 connections. When several match, a list to pick a SteamID from |

It answers in chat, or in the console when typed as `sw_sessions` there. Permission: `admins.commands.sessions`.

---

## In the menu

A player's page in `!admin` has **Sessions**, for the same permission:

| Row | Shows |
|-----|-------|
| **Today**, **This week**, **This month**, **This year**, **Total** | Time played, by `TimeZone`. The week starts on Monday |
| An address | How many sessions came from it. Picking it prints the other accounts that used it |
| A connection | When and where, newest first, up to 100 |

It covers every server on the database, but only the sessions still kept: with `Sessions.RetentionDays` at `90`, **This year** and **Total** reach back 90 days.

---

## What else uses sessions

| Where | Uses |
|-------|------|
| The menu's **Recently left** | Players who left this server in the last 15 minutes, kept across a restart |
| Offline bans, gags and mutes | The name of the player's latest session |

`!sessions`, `!who` and the menu's **Sessions** show IP addresses: grant them only to staff who may see those.
