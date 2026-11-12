# Admin Tools

What Admins gives staff besides commands: hiding, ESP, admin chat and record alerts, plus the join messages and `status` that keep a hidden admin hidden.

---

## Hiding

`!hide` takes you off your team and the scoreboard and tells everyone you left. While you are hidden:

| Where | While hidden |
|-------|--------------|
| `status` | You are left out. Other admins still see you, marked **(hidden)** |
| Chat and voice | Blocked, so they cannot give you away. Chat commands and admin chat still work |
| Spectating and ESP | Work as usual |
| Team menu | Stays closed, also after a map change |

`!unhide` brings you back as a spectator, with a "joined the game" message. Joining a team any other way also ends the hide.

Hiding covers the game's own lists only. The server browser and outside tools such as a website's server list still count you, messages about what you do still name you, and `mp_force_pick_time` putting you on a team ends the hide. With `Presence.ConnectMessages` off, hiding announces nothing.

---

## ESP

`!esp` (or `!wh`, `!xray`) outlines every living player through walls, T in red and CT in blue, while you are dead or spectating. No one else sees the outlines.

| To | Do |
|----|----|
| Let one admin use it while alive | Grant `admins.esp.alive` |
| Let every admin use it while alive | Set `Esp.AllowWhileAlive` to `true` |

---

## Admin chat

Team chat starting with `@` goes to every player with `admins.chat` instead of the team. Anyone can send it, gagged players included: it reads **(To Admins)** from a player and **(Admin Chat)** from an admin.

| Setting | Default | Description |
|---------|---------|-------------|
| `Comms.EnableAdminChat` | `true` | Admin chat on |
| `Comms.AdminChatStartCharacter` | `"@"` | What the message starts with |

---

## Record alerts

Players with `admins.notify` get a chat line when someone with punishments on record joins:

```
kestrel connected - Bans: 1, Gags: 0, Mutes: 2
```

It counts every ban, gag and mute of their SteamID or address, on every server, ended and lifted ones included. Needs the database.

---

## Join and leave messages

With `Presence.ConnectMessages` on, the default, Admins prints *name* joined the game once a player has loaded in, and *name* left the game (*reason*) — Disconnect, Kicked, Banned or Timed out — in place of the game's messages. These are what `!hide` and `!unhide` fake.

Another plugin printing its own join messages doubles them: turn one of the two off.

---

## Status

A player typing `status` gets the lines under `Status` in place of the game's output, so hidden admins stay hidden there too. The server console and RCON keep the game's `status`.

```jsonc
{
  "Main": {
    "Status": {
      "Header": [ "hostname : {hostname}", "# userid name                             ping" ],
      "Row": "# {userid,-6} {name,-32} {ping,4}"
    }
  }
}
```

This leaves out the map, the player counts, SteamIDs and times, and widens names to 32 columns. The placeholders are on [Configuration](Configuration#status).
