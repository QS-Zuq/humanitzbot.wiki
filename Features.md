# Features

> **All features are modular.** Every major feature can be independently enabled or disabled via `ENABLE_*` toggles in your `.env` file. See the [Setup Guide](Setup-Guide) for the full toggle reference.

## Live Server Status

### Voice Channel Dashboard

A locked voice channel at the top of your Discord showing the live player count:

```
📊 HumanitZ Server Info
└── 👥 Players: 5
```

The channel is automatically created and updated. No one can join it — it's purely a visual indicator. Updated every 5 minutes (configurable).

### Server Status Embed

A persistent text embed in a dedicated channel that auto-updates every 30 seconds:

- Player count, time, season, weather
- List of online players
- Top 3 playtime leaderboard
- Server-wide activity totals (deaths, builds, looted)
- Today's peak, all-time peak, unique players

---

## Player Statistics

### Player Stats Channel

A dedicated channel with a persistent embed showing:

**Server-wide leaderboards:**
- Top killers (all-time, surviving death resets)
- Top playtime
- Longest survivors (days survived, all-time)
- Most afflicted (all-time)
- Top fishers (all-time)
- Most bitten (all-time)
- Aggregate kill stats, survival stats, and log activity

**Two interactive dropdowns:**

#### Player Select
View comprehensive per-player stats including:
- Character info (gender, starting perk, playtime, sessions)
- Kill breakdown — current life and all-time (zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle)
- Survival stats (days survived, bites, affliction, fish caught)
- Vitals bars (health, hunger, thirst, stamina, immunity, battery)
- Status effects and body conditions
- Damage taken breakdown (by source: Zombie, Wolf, Bear, Player, etc.)
- Building stats with item breakdown
- Raid stats (if PVP mode enabled)
- Inventory, equipment, and quick slots
- Unlocked recipes (crafting + building)
- Lore entries collected
- Connection history and admin access
- Anti-cheat flags (admin-only)
- Name change history

#### Clan Select
View aggregated clan stats from in-game clan groups (parsed from `Save_ClanData.sav`):
- Combined kills, survival, activity
- Member breakdown with individual stats
- Clan roles (Leader, Officer, Member, Recruit)

### Kill & Survival Tracker

Kill and survival stats persist across player deaths. HumanitZ resets a player's counters when they die — the bot detects this and banks the previous life's stats into a cumulative total, so leaderboards reflect all-time performance.

Tracked kill stats: zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle.
Tracked survival stats: days survived, bites, times bitten, afflictions, fish caught, pike caught.

### Kill & Survival Activity Feed

When the bot detects stat changes between save polls, it posts batched activity embeds to the daily activity thread:

- **Kill Activity** — per-player kill deltas (e.g. "Zuq — +15 kills, +8 headshots")
- **Survival Activity** — per-player survival deltas (e.g. "Zuq — +3 days survived, 2 afflictions")

Controlled by the `ENABLE_KILL_FEED` toggle.

---

## Bidirectional Chat Bridge

### Discord → Server
Messages posted in the chat channel (or admin channel if `CHAT_CHANNEL_ID` is not configured) are broadcast in-game as `[Admin]` messages via RCON.

### Server → Discord
In-game chat is polled via `fetchchat` RCON and relayed to a daily thread (`💬 Chat Log — 19 Feb 2026`).

Parsed message types:
- 💬 Player chat messages
- 📥 Player joined
- 📤 Player left
- 💀 Player died

### !admin Alerts
Players typing `!admin` in-game triggers an `@here` ping in the admin channel with player name and reason. An in-game acknowledgement is sent back automatically.

![Admin Alert Embed](images/admin-alert.png)

---

## Activity Logging

Server logs are parsed via SFTP and posted to daily threads (`Activity Log — 19 Feb 2026`):

![Daily Threads](images/daily-threads.png)

- 📥 Player connected / 📤 disconnected
- 💀 Player deaths
- 🔨 Build activity (batched per player, 60s window)
- 📦 Container looting (batched per looter/owner pair)
- ⚠️ Raid activity (batched, with destroyed count)
- 💥 Building destroyed
- 🔑 Admin access granted
- 🚨 Anti-cheat flags

![Log Events](images/log-events.png)

At day rollover, a **Daily Summary** embed is posted to the main channel with aggregate counts.

### Event Batching
Build, loot, and raid events are batched over 60-second windows to reduce Discord spam. Instead of individual messages per item, you get grouped summaries.

---

## Playtime Tracking

- Session-based tracking from `PlayerConnectedLog.txt` via SFTP
- Cumulative playtime persisted to `data/playtime.json`
- Active session time included in real-time queries
- Peak tracking (today's peak, all-time peak, unique players)
- Ghost entry cleanup (merges name-keyed entries into SteamID records)

---

## Auto-Messages

### Discord Link Broadcast
Periodically sends the Discord invite link in-game (every 30 min default). Skipped if a welcome message was sent recently.

### Promo Message
Longer promotional message broadcast (every 45 min default). Also skipped near recent welcomes.

### Welcome Messages
When a new player joins:
- **First-time players:** "Welcome to the server! Type !admin in chat if you need help from an admin. Join our Discord..."
- **Returning players:** "Welcome back! Your total playtime since [date] is [time]. Type !admin in chat if you need help. Discord..."

Both messages include a reminder about the `!admin` command so players know how to reach admins in-game.

---

## Save File Parser

Custom UE4 GVAS binary parser that reads the dedicated server save file and extracts per-player data:

- Kill stats (zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle)
- Survival (days survived, bites, affliction, fish caught)
- Vitals snapshot (health, hunger, thirst, stamina, immunity, battery)
- Character info (gender, starting perk)
- Float data (fatigue, infection buildup)
- Inventory, equipment, and quick slots
- Unlocked recipes (crafting + building)
- Lore entries collected
- Player states and body conditions
- Professions

Also parses `Save_ClanData.sav` for clan membership and roles.
