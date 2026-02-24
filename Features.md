# Features

> **All features are modular.** Every major feature can be independently enabled or disabled via `ENABLE_*` toggles in your `.env` file. See the [Configuration](Configuration) page for the full toggle reference.

---

## Feature Availability by Setup

Not all features need all credentials. This table shows exactly what each feature requires.

| Feature | Requires |
|---------|----------|
| **Admin Panel** — bot controls, env editor | Discord token only |
| **Voice Channel Dashboard** | Discord + RCON |
| **Server Status Embed** | Discord + RCON |
| **Chat Bridge** (Discord ↔ Game) | Discord + RCON |
| **Auto-Messages** (welcome, broadcasts) | Discord + RCON |
| `/server`, `/players` commands | Discord + RCON |
| **Multi-Server** | Discord + RCON per server |
| **Activity Logging** (daily threads) | Discord + RCON + SFTP |
| **Playtime Tracking** | Discord + RCON |
| **Player Statistics** (log-based) | Discord + SFTP |
| **Player Statistics** (full save data) | Discord + SFTP |
| **Clan Stats** | Discord + SFTP |
| **Kill & Survival Tracker** | Discord + SFTP |
| **PvP Kill Feed** | Discord + RCON + SFTP |
| **PvP Scheduler** | Discord + RCON + SFTP |
| **Welcome File** (server join popup) | Discord + SFTP |
| **Admin Panel** — game settings editor | Discord + SFTP |
| **Player Map** (position tracking + /map) | Discord + SFTP + @napi-rs/canvas |
| **Web Map** (interactive browser map) | SFTP + Express |
| `/playtime`, `/playerstats` commands | Discord + RCON |
| `/map` command | Discord + SFTP + @napi-rs/canvas |
| **Admin Panel** — power, backups, resources | Discord + Panel API |
| `/qspanel` command | Discord + Panel API |

> **Discord token is always required.** RCON gives live server queries and in-game messaging. SFTP gives log parsing, save file analysis, and file editing. Panel API gives Pterodactyl hosting control. Each additional multi-server instance needs its own RCON credentials; SFTP is optional per-server.

---

**Contents**
- [Feature Availability by Setup](#feature-availability-by-setup)
- [Live Server Status](#live-server-status)
- [Player Statistics](#player-statistics)
- [Bidirectional Chat Bridge](#bidirectional-chat-bridge)
- [Activity Logging](#activity-logging)
- [Playtime Tracking](#playtime-tracking)
- [Auto-Messages](#auto-messages)
- [Save File Parser](#save-file-parser)
- [Player Map Tracking](#player-map-tracking)
- [Game Data Integration](#game-data-integration)
- [PvP Scheduler](#pvp-scheduler)
- [Admin Panel Channel](#admin-panel-channel)
- [Multi-Server Support](#multi-server-support)
- [Bot Lifecycle Notifications](#bot-lifecycle-notifications)

---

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

- Server name, player count, time, season, weather (with emoji indicators)
- Direct-connect address (`host:GAME_PORT`) when `GAME_PORT` is set
- List of online players
- Top 3 playtime leaderboard
- Server-wide activity totals (deaths, builds, looted)
- Today's peak, all-time peak, unique players
- Parsed server settings grid (general, time, zombies, items, bandits, companions, building, vehicles, animals)
- Loot scarcity and weather odds breakdowns
- Host resource monitoring (CPU, RAM, disk with progress bars) from Pterodactyl API or SSH
- Server version, performance (FPS + AI), and season progress
- World stats (structures, vehicles, zombie kills) from save file — controlled by `SHOW_WORLD_STATS`

**Offline detection:** When RCON is unreachable, the embed switches to a red "offline" state showing the last-known data and time since offline. State is persisted across bot restarts.

**Content-hash dedup:** The embed only updates when content actually changes, reducing Discord API calls.

Sections can be individually toggled via `SHOW_SERVER_SETTINGS`, `SHOW_EXTENDED_SETTINGS`, `SHOW_HOST_RESOURCES`, `SHOW_LOOT_SCARCITY`, `SHOW_WEATHER_ODDS`, `SHOW_SERVER_VERSION`, `SHOW_SERVER_PERFORMANCE`, `SHOW_SERVER_DAY`, and `SHOW_SEASON_PROGRESS`. See [Configuration § Server Status Sections](Configuration#feature-toggles--server-status-sections).

---

## Player Statistics

### Player Stats Channel

A dedicated channel with a persistent embed showing:

**Server-wide leaderboards:**
- Top killers (all-time, surviving death resets)
- Top playtime
- Longest survivors (days survived, all-time)
- Most afflicted (all-time)
- Most bitten (toggleable via `SHOW_MOST_BITTEN`)
- Most fish caught (toggleable via `SHOW_MOST_FISH`)
- Weekly leaderboards alongside all-time stats (toggleable via `SHOW_WEEKLY_STATS`, resets on configurable day via `WEEKLY_RESET_DAY`)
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

> **Admin-only sections:** Individual sections (vitals, inventory, status effects, recipes, lore, connections, raid stats) can be restricted to users with `ADMIN_VIEW_PERMISSIONS` using `*_ADMIN_ONLY` toggles (e.g. `SHOW_VITALS_ADMIN_ONLY=true`). See [Configuration § Player Stats Sections](Configuration#feature-toggles--player-stats-sections).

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

- **Kill Activity** — per-player kill deltas (e.g. "PlayerOne — +15 kills, +8 headshots")
- **Survival Activity** — per-player survival deltas (e.g. "PlayerOne — +3 days survived, 2 afflictions")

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

Server logs are parsed via SFTP and posted to daily threads (`📋 Activity Log — 19 Feb 2026 [ServerName]`). When `SERVER_NAME` is set (or `name` in `servers.json` for multi-server instances), the server name appears in brackets in both thread titles and daily summaries to distinguish servers sharing a channel. Threads can be disabled with `USE_ACTIVITY_THREADS=false` to post directly in the log channel instead. When enabled, threads are created from a starter embed in the log channel, so they appear **inline in the channel feed** rather than hidden behind the threads panel. Admin users listed in `ADMIN_USER_IDS` (and members of `ADMIN_ROLE_IDS` roles) are automatically joined to new threads so they stay visible without manual interaction:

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

**Save-based activity feeds** (from save-file diffs, posted alongside log events):
- 🎣 Fish caught (species breakdown)
- 📖 New recipes learned (crafting + building)
- 🎯 New skills unlocked
- 🏷️ New professions unlocked
- 📜 New lore entries found
- ✨ Unique items found/crafted
- 🐾 Companions tamed (dogs, horses)
- 🌍 World events (season changes, day milestones, airdrops)
- 🏆 Challenge completions (e.g. "Player completed Bear Hunter") — controlled by `ENABLE_CHALLENGE_FEED`

Each feed has its own `ENABLE_*_FEED` toggle. See [Configuration § Log Watcher Sub-Features](Configuration#log-watcher-sub-features).

![Log Events](images/log-events.png)

At day rollover, a **Daily Summary** embed is posted to the main channel with aggregate counts (including PvP kills).

### Event Batching
Build, loot, and raid events are batched over 60-second windows to reduce Discord spam. Instead of individual messages per item, you get grouped summaries.

### Death Loop Detection
When a player dies repeatedly in rapid succession (default: 3+ deaths within 60 seconds), the bot collapses the individual death embeds into a single summary embed showing the total count. All deaths are still counted in stats — only Discord embed spam is reduced. Controlled by `ENABLE_DEATH_LOOP_DETECTION`, `DEATH_LOOP_THRESHOLD`, and `DEATH_LOOP_WINDOW`.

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

### SFTP Welcome File

When `ENABLE_WELCOME_FILE=true` and SFTP credentials are configured, the bot writes a rich-text `WelcomeMessage.txt` to the game server via SFTP. This is the colored popup players see when they join. The file is written at bot startup and refreshed after each save poll.

![Welcome Message Popup](images/admin-welcome-back.png)

The default layout uses compact inline rows with mixed per-line color tags to fit within the game's display limit (~17 lines):

- Server name (ember) and key settings summary (gray)
- Top 3 survivors with playtime — inline row: `1st Name - time | 2nd Name - time | 3rd Name - time`
- Top 3 zombie killers — inline row with kill counts
- Top 3 clans — one line each with member count, kills, and playtime
- Optional: top fishers, most bitten, PvP killers, weekly highlights (when data exists)
- Server activity totals, `!admin` reminder, and Discord link

Rank prefixes use ember color, stat values use green, metadata uses gray — with player names in default white. This inline multi-color styling prevents the "wall of green" effect while keeping lines compact.

For custom content, set `WELCOME_FILE_LINES` with pipe-separated lines and placeholders: `{server_name}`, `{day}`, `{season}`, `{weather}`, `{pvp_schedule}`, `{discord_link}`. Game rich text color tags (`<PN>`, `<PR>`, `<SP>`, `<FO>`, `<CL>`) are supported — multiple tags can be used on a single line.

---

## Save File Parser

### Legacy Parser (`save-parser.js`)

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

Also parses `Save_ClanData.sav` for clan membership and roles. Used by `player-stats-channel.js` for the existing player stats merge pipeline.

### New Parser Pipeline (`parsers/`)

A comprehensive replacement pipeline that extracts **all** game data from the save file and stores it in SQLite for structured queries:

- **`parsers/save-parser.js`** — Full UE4 GVAS parser covering every data domain: players, world state, structures, vehicles, companions, dead bodies, containers, loot actors, quests
- **`parsers/gvas-reader.js`** — Low-level binary reader for UE4 GVAS format
- **`parsers/save-service.js`** — Orchestrates the save → database pipeline with three modes:
  - **Direct** — Downloads the full ~60MB `.sav` via SFTP and parses locally (classic behavior)
  - **Agent** — Deploys a lightweight parser agent to the game server. The agent produces a compact ~200-500KB JSON cache. The bot downloads only the cache — **97% less bandwidth.**
  - **Auto** (default) — Tries agent first, falls back to direct if unavailable
- **`parsers/agent-builder.js`** — Auto-generates the standalone `humanitz-agent.js` script
- **`parsers/game-reference.js`** — Seeds static game data (perks, afflictions, items) into SQLite

### SQLite Database (`db/`)

Structured storage for parsed save data using `better-sqlite3`:

- **`db/database.js`** — Database wrapper with schema migration, WAL mode, cached prepared statements
- **`db/schema.js`** — Table definitions: `players`, `clans`, `clan_members`, `world_state`, `structures`, `vehicles`, `companions`, `dead_bodies`, `containers`

The database enables efficient queries across all game data without re-parsing the save file every time.

### Agent Mode

For servers where bandwidth is a concern (e.g. polling a remote ~60MB save file every 5 minutes), the bot supports running a lightweight parser agent directly on the game server:

1. **`humanitz-agent.js`** — A zero-dependency Node.js script auto-generated by `agent-builder.js`. Parses the save file locally and writes a compact `humanitz-cache.json`.
2. The bot downloads only the small cache file via SFTP instead of the full save.
3. Agent can be triggered via SSH exec, Pterodactyl panel command, or an external scheduler.

Configuration: `AGENT_MODE` (auto/agent/direct), `AGENT_TRIGGER` (auto/panel/ssh/none). See [Configuration § Agent Mode](Configuration#agent-mode).

---

## Player Map Tracking

Tracks player positions from the save file and generates map overlay images. Requires `ENABLE_PLAYER_MAP=true` and the `@napi-rs/canvas` package for image generation.

### Features

- **Live player positions** — shows all online (and optionally offline) players on the game's island map
- **Position history** — tracks movement over time per player, with timestamped trail data
- **Activity heatmap** — color-coded grid overlay showing where players spend the most time
- **Player trails** — movement path visualization for individual players
- **Statistics** — total tracked players, online count, data point totals

### `/map` Command

| Subcommand | Description |
|------------|-------------|
| `/map players` | Show current/last-known player positions on the map. Options: `offline` (include offline players), `names` (show names). |
| `/map heatmap` | Show player activity heatmap — aggregate position density across all players |
| `/map trail <player>` | Show movement trail for a specific player (by name or Steam ID) |
| `/map stats` | Show tracking statistics (player count, data points, last update) |

> **Note:** The `players`, `heatmap`, and `trail` subcommands are currently under development. Only `/map stats` is fully functional at this time.

### Auto-Post

When `MAP_CHANNEL_ID` is set, the bot can auto-post updated map images to a dedicated channel on each save poll cycle.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_PLAYER_MAP` | `false` | Enable player position tracking from save file |
| `MAP_CHANNEL_ID` | — | Auto-post map images to this channel (optional) |
| `MAP_POLL_INTERVAL` | `300000` (5min) | How often to poll save for positions |
| `MAP_WIDTH` | `1024` | Output image width in pixels |
| `MAP_SHOW_OFFLINE` | `true` | Include offline players on the map |
| `MAP_SHOW_NAMES` | `true` | Show player names next to markers |
| `SHOW_COORDINATES` | `false` | Show coordinate info on player stat embeds |
| `SHOW_COORDINATES_ADMIN_ONLY` | `true` | Restrict coordinates to admins |

### Web Map (Advanced)

A standalone Express HTTP server serving an interactive Leaflet-based map in a web browser. Features:

- 4K game map as a tile layer with zoom and pan
- Live player positions updated from save data
- Hover/click popups showing player stats, inventory, vitals
- Admin actions (kick/ban via RCON) from the map interface
- Calibration mode for mapping UE4 world coordinates to map pixels

The web map is **not auto-started** by the bot. Run it separately:

```bash
node src/web-map/server.js
```

Configuration is via environment variables (all optional — defaults work out of the box):

| Setting | Default | Description |
|---------|---------|-------------|
| `WEB_MAP_PORT` | `3000` | HTTP port for the web map server |
| `MAP_WORLD_X_MIN` | `-20000` | UE4 world X at bottom of map image |
| `MAP_WORLD_X_MAX` | `260000` | UE4 world X at top of map image |
| `MAP_WORLD_Y_MIN` | `-370000` | UE4 world Y at left of map image |
| `MAP_WORLD_Y_MAX` | `20000` | UE4 world Y at right of map image |
| `MAP_HEATMAP_GRID` | `50` | Heatmap grid resolution |
| `MAP_MAX_HISTORY` | `500` | Max position history entries per player |

---

## Game Data Integration

Static game data is extracted from the HumanitZ pak file DataTables and used to enrich embeds:

- **Professions** — 12 starting perks mapped to human-readable names (e.g. perk index 3 → "Mechanic")
- **Afflictions** — active affliction IDs resolved to display names (e.g. "Flu", "Infected Wound")
- **Challenges** — 17 challenge categories with progress tracking (buildings crafted, recipes unlocked, zombies killed, etc.)
- **Skill Effects** — profession abilities and passive bonuses
- **Loading Tips** — 64 curated gameplay tips (cleaned from raw data)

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

### Day-of-Week Filtering

Optionally restrict PvP to specific days of the week using `PVP_DAYS`. Accepts short names (`Mon`, `Tue`), full names, or numbers (0=Sun … 6=Sat). When empty, PvP runs every day.

### Server Name Update

Optionally appends the PvP schedule to your server name during the PvP window. When PvP turns ON, the server name changes to:

`[EU] Howyagarn Newbies - PVE - Low Zombies / Long Seasons - PVP Enabled 22:00-23:00 Europe/Tallinn`

When PvP turns OFF, the original server name is restored. Enable with `PVP_UPDATE_SERVER_NAME=true`.

### Per-Day Hour Overrides

Different days can have different PvP windows. Set `PVP_HOURS_MON` through `PVP_HOURS_SUN` using `HH:MM-HH:MM` format. Days without an override fall back to the global `PVP_START_TIME` / `PVP_END_TIME`.

| Setting | Format | Example |
|---------|--------|---------|
| `PVP_HOURS_MON` | `HH:MM-HH:MM` | `18:00-22:00` |
| `PVP_HOURS_TUE` | `HH:MM-HH:MM` | `18:00-22:00` |
| `PVP_HOURS_WED` | `HH:MM-HH:MM` | `18:00-22:00` |
| `PVP_HOURS_THU` | `HH:MM-HH:MM` | `18:00-22:00` |
| `PVP_HOURS_FRI` | `HH:MM-HH:MM` | `20:00-02:00` |
| `PVP_HOURS_SAT` | `HH:MM-HH:MM` | `14:00-02:00` |
| `PVP_HOURS_SUN` | `HH:MM-HH:MM` | `14:00-22:00` |

Overnight windows work — `20:00-02:00` means PvP from 8 PM Friday to 2 AM Saturday.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_PVP_SCHEDULER` | `false` | Disabled by default — must opt in |
| `PVP_START_TIME` | — | Default PvP start (HH:MM format, e.g. `22:00`, `18:30`). Also accepts just the hour: `18` |
| `PVP_END_TIME` | — | Default PvP end (HH:MM format, e.g. `23:00`, `06:00`). Also accepts just the hour: `22` |
| `PVP_HOURS_MON`–`SUN` | (empty) | Per-day override in `HH:MM-HH:MM` format. Overrides start/end for that day. |
| `PVP_RESTART_DELAY` | `10` | Minutes of countdown warnings before restart |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append PvP schedule to server name during PvP window |
| `PVP_DAYS` | (empty) | Comma-separated days PvP is active (e.g. `Mon,Wed,Fri`). Empty = every day. |
| `FTP_SETTINGS_PATH` | `/HumanitZServer/GameServerSettings.ini` | Path to the server settings file on SFTP |

The PvP scheduler uses `BOT_TIMEZONE` for all time calculations. DST is handled automatically.

### Examples

**Same hours every day (Mon/Wed/Fri only):**

```env
ENABLE_PVP_SCHEDULER=true
PVP_START_TIME=18:00
PVP_END_TIME=22:00
BOT_TIMEZONE=America/New_York
PVP_RESTART_DELAY=10
PVP_UPDATE_SERVER_NAME=true
PVP_DAYS=Mon,Wed,Fri
```

The server will restart on PvP days:
- **5:50 PM ET** — countdown starts, server restarts at 6:00 PM with PvP ON
- **9:50 PM ET** — countdown starts, server restarts at 10:00 PM with PvP OFF

On non-PvP days, the scheduler does nothing.

**Extended weekend hours with per-day overrides:**

```env
ENABLE_PVP_SCHEDULER=true
PVP_START_TIME=18:00
PVP_END_TIME=22:00
BOT_TIMEZONE=Europe/London
PVP_HOURS_FRI=20:00-02:00
PVP_HOURS_SAT=14:00-02:00
PVP_HOURS_SUN=14:00-22:00
```

- Mon–Thu: PvP 18:00–22:00 (global default)
- Fri: PvP 20:00–02:00 (overnight into Saturday)
- Sat: PvP 14:00–02:00 (overnight into Sunday)
- Sun: PvP 14:00–22:00

Players see in-game warnings: *"Server restart in 10 minutes — PvP turning ON"*, then *5 min*, *3 min*, *2 min*, *1 min*.

![PvP ON Countdown — 10 minutes](images/admin-pvp-on.png)

![PvP ON Countdown — 3 minutes](images/admin-pvp-in-3-mins.png)

![PvP ON Countdown Warnings](images/admin-pvp-on-alerts.png)

A state-change embed is posted to the daily activity thread:

![PvP Enabled Embed](images/pvp-enabled.png)

Welcome messages also include dynamic PvP info — returning players see how long PvP is active:

![Welcome Back with PvP Countdown](images/admin-pve-in-13-mins.png)

---

## Admin Panel Channel

A dedicated Discord channel providing a two-embed admin dashboard. Requires `PANEL_CHANNEL_ID`.

### Bot Controls Embed (top)

Always shown when `PANEL_CHANNEL_ID` is set:

- **Bot status** — uptime, active module count, Node.js version
- **Env config editor** — dropdown to select a config category (Server Status, Chat Relay, PvP Scheduler, etc.), opens a modal with the current values, writes changes to `.env` and live-applies them
- **Restart Bot** button — graceful restart with confirmation
- **Add Server** button — add additional game server instances (see [Multi-Server Support](#multi-server-support))

### Game Server Panel Embed (bottom)

Only shown when Pterodactyl panel API is configured (`PANEL_SERVER_URL` + `PANEL_API_KEY`):

- **Live server state** (Running / Starting / Stopping / Offline) with color-coded display
- **Resource monitoring** — CPU, RAM, disk usage with visual progress bars and uptime
- **Power buttons** — Start, Stop, Restart, Backup, Kill (with confirmation modals where destructive)
- **Backup management** — list recent backups, create new backups, delete/restore
- **Schedule display** — shows configured panel schedules (restarts, backups)
- **Welcome Message** button — edit the server join popup (`WelcomeMessage.txt`) directly from Discord
- **Broadcasts** button — compose and send one-off in-game messages via RCON
- **Game Settings** dropdown — edit `GameServerSettings.ini` values via modal (requires SFTP)

When no Pterodactyl panel is configured but SFTP is available, a **Primary Server** embed is shown instead with the Welcome Message, Broadcasts, and Game Settings controls.

### Per-Server Managed Embeds

Each additional server added via [Multi-Server Support](#multi-server-support) gets its own embed in the panel channel showing:

- Server name, RCON/SFTP status, module status
- Current channels assignment
- Auto-messages configuration (welcome, broadcasts, link/promo toggles)
- Edit, Remove, Channels, SFTP, Welcome, Broadcasts, Auto Messages, Game Settings buttons

All server-specific controls live on the server's own embed — not the bot-level controls.

### Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| `PANEL_CHANNEL_ID` | — | Discord channel ID for the admin panel |
| `PANEL_SERVER_URL` | — | Full Pterodactyl server URL (e.g. `https://games.bisecthosting.com/server/abc123`) |
| `PANEL_API_KEY` | — | Pterodactyl client API key |
| `ENABLE_GAME_SETTINGS_EDITOR` | `true` | Show game settings edit button (requires SFTP) |
| `RESOURCE_CACHE_TTL` | `30000` | How often to refresh resource stats (ms) |

The panel channel is admin-only — interactions require the `Administrator` Discord permission.

---

## Multi-Server Support

Manage multiple HumanitZ game servers from a single Discord bot instance.

### How It Works

The primary server is always configured via `.env`. Additional servers can be added through the panel channel using:

1. **Add Server** button — opens a modal for the server name, RCON host/port/password, and optionally SFTP credentials
2. Each additional server gets its own isolated instances of all modules (RCON, PlayerStats, PlaytimeTracker, LogWatcher, ChatRelay, etc.)
3. Server configs are stored in `data/servers.json`
4. Each server's runtime data is stored in `data/servers/<server-id>/`

### Server Management

From the panel channel, each server gets its own embed with buttons to:

- **Edit server** — modify name, RCON credentials
- **Channels** — assign Discord channels (status, stats, log, chat, admin)
- **SFTP** — configure SFTP credentials and auto-discover game file paths
- **Auto Messages** — per-server welcome message, link/promo broadcast toggles and custom text
- **Welcome / Broadcasts / Game Settings** — edit server-specific content via modals
- **Remove server** — delete a server configuration (with confirmation)

### Data Isolation

Each additional server maintains completely separate:
- Player stats (`data/servers/<id>/player-stats.json`)
- Playtime data (`data/servers/<id>/playtime.json`)
- Kill tracker data
- Log offsets and day counts
- Server settings cache
- Welcome stats cache
- RCON connections
- Discord channel assignments

### Interaction Routing

When multiple servers share a Discord channel, select menu interactions (player dropdown, clan dropdown) are routed to the correct server using server-scoped custom IDs. Each server's dropdown will always query that server's data regardless of channel sharing.

---

## Bot Lifecycle Notifications

The bot posts status embeds on startup/shutdown to the **admin channel**:

- **🟢 Bot Online** — posted on startup to the admin channel with a dependency-aware module status report:
  - 🟢 **Active** — module started successfully
  - ⚫ **Disabled** — explicitly set to `false` in `.env`
  - 🟡 **Skipped** — enabled but missing a required dependency (with the specific reason, e.g. "FTP credentials not set" or "LOG_CHANNEL_ID not set")
- **🔴 Bot Offline** — posted on graceful shutdown (SIGINT, SIGTERM), shows uptime, active module count, and reason
- **🔴 Unexpected Shutdown** — if the bot detects it was not cleanly shut down (via a running-flag file), it posts a crash notification on the next startup with the last-known uptime

This helps track bot restarts, crashes, planned maintenance, and quickly identify misconfiguration.
