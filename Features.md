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
- Aggregate kill stats, survival stats, and log activity

**Two interactive dropdowns:**

#### Player Select
View comprehensive per-player stats including:
- Character info (gender, starting perk, playtime, sessions, first seen date)
- Kill breakdown — current life and all-time (zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle)
- Survival stats (days survived, affliction, bites, fish caught)
- Extended stats — 17 challenge categories (buildings crafted, recipes unlocked, zombies killed, animals killed, players killed, etc.)
- Vitals bars (health, hunger, thirst, stamina, immunity, battery)
- Status effects and body conditions (including active affliction name from game data)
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
- Clan roles (Leader, Member)

### Kill & Survival Tracker

Kill and survival stats persist across player deaths. HumanitZ resets a player's counters when they die — the bot detects this and banks the previous life's stats into a cumulative total, so leaderboards reflect all-time performance.

Tracked kill stats: zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle.
Tracked survival stats: days survived, afflictions.

### Kill & Survival Activity Feed

When the bot detects stat changes between save polls, it posts batched activity embeds to the daily activity thread:

- **Kill Activity** — per-player kill deltas (e.g. "Zuq — +15 kills, +8 headshots")
- **Survival Activity** — per-player survival deltas (e.g. "Zuq — +3 days survived, 2 afflictions")

Controlled by the `ENABLE_KILL_FEED` toggle.

### PvP Kill Feed

When a player deals damage to another player and the victim dies within 60 seconds, the bot attributes the kill and posts a **⚔️ PvP Kill** embed to the daily activity thread showing the killer, victim, and total damage dealt.

Kill attribution works by correlating damage events with death events in the game log. Since HumanitZ doesn't log the cause of death directly, the bot tracks the last player who dealt damage to each victim and checks whether a death occurs within the configurable time window (`PVP_KILL_WINDOW`, default 60s).

PvP kills also:
- Increment per-player PvP kill/death counters on the player stats embed
- Display PvP K/D ratio on individual player views
- Optionally show a "Last 10 PvP Kills" section on the server stats overview (controlled by `SHOW_PVP_KILLS`, default off)
- Persist to `data/pvp-kills.json` so history survives bot restarts

Controlled by the `ENABLE_PVP_KILL_FEED` toggle.

---

## Bidirectional Chat Bridge

### Discord → Server
Messages posted in the chat channel (or admin channel if `CHAT_CHANNEL_ID` is not configured) are broadcast in-game as `[Admin]` messages via RCON, prefixed with `[Discord] DisplayName:` so in-game players see who sent the message.

### Server → Discord
In-game chat is polled via `fetchchat` RCON and relayed to a daily thread (`💬 Chat Log — 19 Feb 2026`). Threads can be disabled with `USE_CHAT_THREADS=false` to post directly in the channel instead.

Parsed message types:
- 💬 Player chat messages
- 📥 Player joined
- 📤 Player left
- 💀 Player died

### !admin Alerts
Players typing `!admin` in-game triggers an `@here` ping in the daily chat thread (falls back to the admin channel) with player name and reason. An in-game acknowledgement is sent back automatically.

![Admin Alert Embed](images/admin-alert.png)

The player receives an in-game confirmation that the alert was sent:

![Admin Alert Confirmation](images/admin-confirm.png)

---

## Activity Logging

Server logs are parsed via SFTP and posted to daily threads (`Activity Log — 19 Feb 2026`). Threads can be disabled with `USE_ACTIVITY_THREADS=false` to post directly in the log channel instead. When enabled, threads are created from a starter embed in the log channel, so they appear **inline in the channel feed** rather than hidden behind the threads panel. Admin users listed in `ADMIN_USER_IDS` are automatically joined to new threads so they stay visible without manual interaction:

![Daily Threads](images/daily-threads.png)

- 📥 Player connected / 📤 disconnected
- 💀 Player deaths
- ⚔️ PvP kills (damage → death attribution)
- 🔨 Build activity (batched per player, 60s window)
- 📦 Container looting (batched per looter/owner pair)
- ⚠️ Raid activity (batched, with destroyed count)
- 💥 Building destroyed
- 🔑 Admin access granted
- 🚨 Anti-cheat flags

![Log Events](images/log-events.png)

At day rollover, a **Daily Summary** embed is posted to the main channel with aggregate counts (including PvP kills).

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
- **First-time players:** "Welcome to the server! PvP starts in Xh Ym (22:00–23:00 Europe/Tallinn). Type !admin in chat if you need help from an admin. Join our Discord..."
- **Returning players:** "Welcome back! Your total playtime since [date] is [time]. PvP is enabled for Xh Ym (until 23:00 Europe/Tallinn). Type !admin in chat if you need help. Discord..."

When the PvP scheduler is enabled, welcome messages automatically include a dynamic PvP countdown showing either time until PvP starts or time remaining in the current PvP window.

Both messages include a reminder about the `!admin` command so players know how to reach admins in-game.

![Welcome Back Message](images/admin-welcome-back.png)

---

## Save File Parser

Custom UE4 GVAS binary parser that reads the dedicated server save file and extracts per-player data:

- Kill stats (zombie kills, headshots, melee, gun, blast, fist, takedown, vehicle)
- Survival (days survived, affliction)
- Extended stats (bites, fish caught, 17 challenge categories)
- Vitals snapshot (health, hunger, thirst, stamina, immunity, battery)
- Character info (gender, starting perk)
- Float data (fatigue, infection buildup)
- Inventory, equipment, and quick slots
- Unlocked recipes (crafting + building)
- Lore entries collected
- Player states and body conditions
- Professions (starting perk mapped to game data names)

Also parses `Save_ClanData.sav` for clan membership and roles.

---

## Game Data Integration

Static game data is extracted from the HumanitZ pak file DataTables and used to enrich embeds:

- **Professions** — 12 starting perks mapped to human-readable names (e.g. perk index 3 → "Mechanic")
- **Afflictions** — active affliction IDs resolved to display names (e.g. "Flu", "Infected Wound")
- **Challenges** — 17 challenge categories with progress tracking (buildings crafted, recipes unlocked, zombies killed, etc.)
- **Skill Effects** — profession abilities and passive bonuses
- **Loading Tips** — 63 curated gameplay tips (cleaned from raw data)

---

## PvP Scheduler

Automatically toggles PvP on and off at scheduled real-world hours — ideal for servers that want PvP during peak hours only.

### How It Works

1. **Every 60 seconds**, the scheduler checks the current time (in your configured IANA timezone) against the PvP window
2. When a state change is needed, it starts a **countdown sequence** with in-game and Discord warnings at configurable intervals (default: 10, 5, 3, 2, 1 minutes before)
3. At countdown zero:
   - Downloads `GameServerSettings.ini` via SFTP
   - Toggles the `PVP=0` ↔ `PVP=1` line
   - Uploads the modified file
   - Sends a final announcement in-game and Discord
   - Restarts the server (tries `RestartNow`, falls back to `QuickRestart`)
4. Posts a state-change embed to the daily activity thread (🔴 PvP ENABLED / 🟢 PvP DISABLED)

### State Safety

- The scheduler **only updates its internal state after a confirmed restart** — if the restart command fails, it will retry on the next tick
- On startup, reads the current `PVP=` value from the ini file via SFTP to sync state
- If state is unknown (e.g. SFTP failed), it retries reading instead of assuming

### Overnight Windows

Supports overnight PvP windows (e.g. `PVP_START_TIME=22:00`, `PVP_END_TIME=06:00`). The scheduler correctly handles wrap-around.

### Server Name Update

Optionally appends the PvP schedule to your server name during the PvP window. When PvP turns ON, the server name changes to:

`[EU] Howyagarn Newbies - PVE - Low Zombies / Long Seasons - PVP Enabled 22:00-23:00 Europe/Tallinn`

When PvP turns OFF, the original server name is restored. Enable with `PVP_UPDATE_SERVER_NAME=true`.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_PVP_SCHEDULER` | `false` | Disabled by default — must opt in |
| `PVP_START_TIME` | — | PvP turns ON (HH:MM format, e.g. `22:00`, `18:30`). Also accepts just the hour: `18` |
| `PVP_END_TIME` | — | PvP turns OFF (HH:MM format, e.g. `23:00`, `06:00`). Also accepts just the hour: `22` |
| `PVP_TIMEZONE` | `UTC` | IANA timezone (e.g. `America/New_York`, `Europe/Tallinn`) — DST handled automatically. See [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) on Wikipedia. |
| `PVP_RESTART_DELAY` | `10` | Minutes of countdown warnings before restart |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append PvP schedule to server name during PvP window |
| `FTP_SETTINGS_PATH` | `/HumanitZServer/GameServerSettings.ini` | Path to the server settings file on SFTP |

### Example

PvP from 6 PM to 10 PM US Eastern time:

```env
ENABLE_PVP_SCHEDULER=true
PVP_START_TIME=18:00
PVP_END_TIME=22:00
PVP_TIMEZONE=America/New_York
PVP_RESTART_DELAY=10
PVP_UPDATE_SERVER_NAME=true
```

The server will restart twice daily:
- **5:50 PM ET** — countdown starts, server restarts at 6:00 PM with PvP ON
- **9:50 PM ET** — countdown starts, server restarts at 10:00 PM with PvP OFF

Players see in-game warnings: *"Server restart in 10 minutes — PvP turning ON"*, then *5 min*, *3 min*, *2 min*, *1 min*.

![PvP ON Countdown — 10 minutes](images/admin-pvp-on.png)

![PvP ON Countdown — 3 minutes](images/admin-pvp-in-3-mins.png)

![PvP ON Countdown Warnings](images/admin-pvp-on-alerts.png)

A state-change embed is posted to the daily activity thread:

![PvP Enabled Embed](images/pvp-enabled.png)

Welcome messages also include dynamic PvP info — returning players see how long PvP is active:

![Welcome Back with PvP Countdown](images/admin-pve-in-13-mins.png)

---

## Bot Lifecycle Notifications

The bot posts status embeds on startup/shutdown to the **daily activity thread** (preferred, visible inline in the log channel) or falls back to the admin channel if Log Watcher is not active:

- **🟢 Bot Online** — posted on startup with a dependency-aware module status report:
  - 🟢 **Active** — module started successfully
  - ⚫ **Disabled** — explicitly set to `false` in `.env`
  - 🟡 **Skipped** — enabled but missing a required dependency (with the specific reason, e.g. "FTP credentials not set" or "LOG_CHANNEL_ID not set")
- **🔴 Bot Offline** — posted on shutdown (SIGINT, SIGTERM, or uncaught exception), shows uptime, active module count, and reason

This helps track bot restarts, crashes, planned maintenance, and quickly identify misconfiguration.

