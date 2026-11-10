# Menus

Everything is in one menu: `!admin`. `!admin <player>` opens a player's page, and `!ban`, `!gag`, `!mute`, `!silence` and `!kick` without arguments open the steps for that punishment. Each admin sees only what their permissions allow.

---

## Tree

```
Admin Menu              !admin
├─ Players              everyone on the server               Show: All, CT, T or Spectators
│  └─ <player>          their page                           !admin <player>
│     ├─ Punish         kick, ban, gag, mute, silence, slay
│     ├─ Control        freeze, slap, respawn, team, beacon, drug, god mode, noclip, teleport, rename, health, money
│     ├─ History (n)    their bans, gags and mutes, every server
│     └─ Sessions       time played, addresses, connections  admins.commands.sessions
├─ Bans                 bans that apply here                 database only
│  ├─ Give ban          the steps below
│  └─ <ban>             summary, unban, change length
├─ Comms                gags and mutes that apply here       database only
├─ My tools             ESP, hidden, noclip, god mode, respawn me
├─ Server               restart round, remove dropped weapons, change map
└─ <other plugins' entries>
```

---

## Players

| Row | Shows |
|-----|-------|
| **Show: All (n)** | Cycles All, CT, T and Spectators |
| A player | Their name, tagged **(you)**, **(bot)**, **(hidden)**, **(joining)**, **(immune)** or **(left)** |

---

## A player's page

| Row | Shows |
|-----|-------|
| **Punish** | **Kick**, **Ban**, **Gag (text chat)**, **Mute (voice)**, **Silence (text and voice)**, **Slay**. While they are gagged or muted, **Ungag** or **Unmute** with the time left |
| **Control** | **Freeze**, **Slap**, **Respawn**, **Respawn where they died**, **Change team**, **Swap team**, **Beacon**, **Drug**, **God mode**, **Noclip**, **Go to them**, **Bring them to you**, **Rename**, **Set health**, **Money** |
| **Set health** | **100 HP, armour and helmet**, **100 HP, no armour**, **1 HP, no armour**, **Other amount** |
| **Money** | **Give $1000**, **Give $5000**, **Set to $16000**, **Set to $0**, **Other amount** |
| **History (n)** | Their bans, gags and mutes on every server, newest first |
| **Sessions** | Time played, addresses and connections — [Sessions](Sessions#in-the-menu) |

A page offers only what applies right now, such as **Respawn** while they are dead. Once they leave it keeps ban, gag, mute and silence, which then act on their SteamID. A bot has no SteamID, so on its page those four open the punishment's player list instead.

---

## Bans and Comms

| Row | Shows |
|-----|-------|
| **Show: Active (n)** | Cycles Active, Expired, Unbanned and All. Comms reads **Lifted** for Unbanned |
| **Type: All** | Comms only: All, Gags or Mutes |
| **Give ban**, **Give gag or mute** | The steps below |
| A punishment | `#id`, name and time left; in Comms also the type. Newest first, up to 100 |

Picking a punishment opens it:

| Row | Shows |
|-----|-------|
| **Summary in chat** | Everything about it, in chat |
| **Unban**, **Ungag** or **Unmute** | Lift it |
| **Change length** | A new length, counted from now |
| **Open their player page** | Their page, while they are on the server |

Both list the punishments that apply to this server, ended and lifted ones included, and need the database. **Unban** and **Change length** show on active punishments that apply here; on a global one, only with the global form of the permission.

---

## My tools and Server

| Row | Shows |
|-----|-------|
| **ESP**, **Hidden**, **Noclip**, **God mode** | Toggle each for you — [Admin Tools](Admin-Tools) |
| **Respawn me** | While you are dead |
| **Restart round** | **In 1 s**, **In 5 s**, **In 10 s** |
| **Remove dropped weapons** | As `!clean` |
| **Change map** | The maps in `Server.Maps`, then **Other map**, with a confirmation |

---

## Giving a punishment

A page per step. Steps that do not apply are skipped.

| Step | Offers |
|------|--------|
| Player | The players on the server, **Recently left (n)** with everyone who left in the last 15 minutes, and **Someone else, by SteamID or IP** |
| Type | Gag, mute or silence, from **Give gag or mute** |
| Reason | The configured reasons and **Other reason**. A kick is issued here |
| Length | The configured lengths and **Other length** |
| Scope | **This server** or **All servers**, when you may do both |
| Confirm | **Confirm**, **Summary in chat**, and **Match by** SteamID or IP |

- `!ban` starts on this server and `!globalban` on every server; the `ip` forms start matched by IP.
- Nothing is typed into the menu. **Other reason**, **Other length** and **Someone else** go on to the next step, and the last one offers **Print the command in chat**, with every pick filled in and `<reason>`, `<time>`, `<steamid64>` or `<ip>` left to type. A kick prints it at **Other reason**; **Other amount** and **Other map** print theirs at once.
- The printed command names the player by SteamID64, or by IP when matched by IP, so it works after they leave.
- Reason and length start on what you picked last.

---

## Keys

| Key | Action |
|-----|--------|
| **Shift** / **F** | Up / down |
| **E** | Pick |
| **Tab** | Back one page |
| **A** / **D** | Five rows up / down |

Change them in SwiftlyS2's `configs/menus/menus.jsonc` (template: `menus.example.jsonc`), not in any Admins file:

| Block | Applies to |
|-------|------------|
| `"core.menu"` | Every menu |
| A menu id, such as `"admins.main"` | That menu |

Keys work with the `Buttons` input method. With `Chat`, players type `!1`, `!2`, …

---

## For plugin authors

Add an entry to the root with `RegisterSubmenu` — [API Integration](API-Integration#5-add-an-entry-to-admin).
