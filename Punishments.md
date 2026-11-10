# Punishments

Bans are rows in the `bans` table; gags and mutes in `sanctions`. Each one holds by SteamID or by IP address, on this server or on every server, until it runs out or is lifted.

---

## Kinds

| Kind | Blocks |
|------|--------|
| Ban | Joining. A banned player on the server is kicked |
| Gag | Text chat |
| Mute | Voice |
| Silence | Both: a gag and a mute, listed as two |

---

## Who a punishment holds

| Given to | Holds |
|----------|-------|
| A player on the server | Their SteamID |
| A SteamID that is not on the server | That SteamID, under the name of their latest session when one is kept |
| An address, or **Match by: IP address** in the menu | Everyone joining from it |

- An address punishment is refused while someone immune to you is connected from it.
- A player who leaves during the menu steps is still punished, by SteamID.
- Gagging or muting someone who already is replaces theirs.

---

## This server or every server

| Scope | Give | Lift | In the menu |
|-------|------|------|-------------|
| This server | `!ban`, `!gag`, `!mute`, `!silence` | `!unban`, `!ungag`, `!unmute`, `!unsilence` | **This server** |
| Every server | `!globalban`, `!globalgag`, `!globalmute`, `!globalsilence` | `!globalunban`, `!globalungag`, `!globalunmute`, `!globalunsilence` | **All servers** |

Each lift command lifts its own scope only: `!unban` leaves a global ban in place, and its reply names the command that lifts it. Another server's own punishments are not this server's to lift.

---

## Global bans and addresses

With `Bans.GlobalBansMatchIp` on, the default, a global ban of a player on the server also bans the address they had, on every server: anyone joining from it is kicked, admins included. A SteamID banned while not on the server has no address.

Players who share an address with a banned one, such as family or a LAN, get past with `!excludeipban <player|steamid64>`:

- An excluded SteamID is held only by bans on its own SteamID, on every server.
- `!banip` neither kicks it nor checks its immunity.
- Gags and mutes are not affected.

`!excludeipban` alone lists the 20 newest exclusions; `!unexcludeipban` removes one.

---

## Lifting

- Lift commands take a player on the server, a SteamID, an address, or the name a punishment was recorded under. A name more than one punished player had asks for their SteamID.
- An address lifts every punishment recorded with it, those given by SteamID included.
- A player on the server is ungagged or unmuted by SteamID and by the address they are on.
- In the menu: open the punishment in **Bans** or **Comms**, then **Unban**, **Ungag** or **Unmute**.

---

## Statuses

| Status | Means |
|--------|-------|
| **Active** | In force |
| **Expired** | Ran out |
| **Unbanned** — for gags and mutes, **Lifted** | Lifted, ending it at that moment |

Nothing is deleted. Whether a punishment holds is decided by its end time; the stored status catches up within a minute.

---

## Lengths

Commands take `15s`, `30m`, `12h` or `7d`, and `0` for permanent. The menu offers `Bans.DurationsInSeconds` or `Comms.DurationsInSeconds`, shortest first and permanent last, and **Other length**.

**Change length** on an active punishment counts the new length from now.

---

## Other servers

A punishment given on another server applies here:

| Kind | Within |
|------|--------|
| Bans | `Bans.DatabaseSyncIntervalSeconds`, `30` by default. A banned player who is on is kicked |
| Gags and mutes | `Comms.DatabaseSyncIntervalSeconds`, `30` by default |

Every player is also checked when they join.

---

## Without a database

With `UseDatabase` set to `false`, a ban only kicks, and a gag or mute ends when the player leaves. Lifting, the **Bans** and **Comms** lists and a player's history need the database.
