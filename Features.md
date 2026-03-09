# Features

Every feature is independently toggleable via `.env` or the panel channel settings editor. Modules that depend on SFTP are automatically skipped if credentials aren't configured.

## Server Status

**Channel:** `SERVER_STATUS_CHANNEL_ID` | **Toggle:** `ENABLE_SERVER_STATUS`

Posts and maintains an auto-updating embed in a dedicated channel showing:

- Server name, IP, connect info
- Player count and online player names
- In-game day, season, season progress
- Current weather
- Server FPS and AI count
- Game version
- Full server settings grid (from GameServerSettings.ini):
  - General: PvP, max players, death penalty, vital drain
  - Time: day/night/season length, start season
  - Zombies: health, speed, damage, spawns, respawn
  - Items: weapon break, food decay, loot respawn, airdrops
  - Bandits, companions, building, vehicles, animals
  - Loot scarcity breakdown
- Host resources (CPU, RAM, disk) when panel API or SSH monitoring is configured
- Difficulty schedule (when server scheduler is enabled)

The embed refreshes every 30 seconds by default (`SERVER_STATUS_INTERVAL`).

## Voice Channel Status

**Toggle:** `ENABLE_STATUS_CHANNELS`

Updates voice channel names with live data (player count, in-game time). Requires the bot to have Manage Channels permission.

## Chat Relay

**Channel:** `CHAT_CHANNEL_ID` | **Toggle:** `ENABLE_CHAT_RELAY`

Bidirectional bridge between Discord and in-game chat:

- In-game messages appear in Discord (with player name)
- Discord and web panel messages are sent to the game via RCON `admin` command
- Admin broadcast messages (welcome, difficulty announcements) are logged
- Player joins and leaves are shown
- Deaths are announced with cause attribution
- Messages go into daily threads by default (`USE_CHAT_THREADS`)
- All messages are logged to the `chat_log` database table with direction, player info, and timestamps
- Rich text tags from the game (`<SP>`, `<FO>`, `<PR>`, `<CL>`) are stripped for clean Discord display

Chat is polled via RCON `fetchchat` every 10 seconds (`CHAT_POLL_INTERVAL`). The parser handles both legacy and timestamp-prefixed output formats.

## Log Watcher

**Channel:** `LOG_CHANNEL_ID` | **Toggle:** `ENABLE_LOG_WATCHER`

Polls the game server's log files via SFTP. Supports both legacy monolithic logs (`HMZLog.log`) and the newer `HZLogs/` directory with per-restart rotated files (auto-detected). Parses events and posts them to Discord:

- **Kill feed** — Zombie kill batches ("PlayerA killed 5 zombies"). Configurable via `ENABLE_KILL_FEED`.
- **PvP kills** — Attributed kills with weapon ("PlayerA killed PlayerB with Hunting Rifle"). Uses a damage tracking window to correlate damage events with deaths. Configurable via `ENABLE_PVP_KILL_FEED`.
- **Player deaths** — Cause-classified deaths (zombie, animal, PvP, fall, infection, etc.)
- **Death loop detection** — Collapses rapid repeated deaths into a single message to reduce spam. Configurable threshold and window.
- **Player connections** — Join and leave events with SteamID tracking

Events go into daily threads by default (`USE_ACTIVITY_THREADS`). All events are written to the `activity_log` database table.

Requires SFTP.

## Player Stats

**Channel:** `PLAYER_STATS_CHANNEL_ID` | **Toggle:** `ENABLE_PLAYER_STATS`

Posts a persistent embed with:

- **Overview** — Total players, top killers, most deaths, most bitten, most fish, weekly stats
- **Player select menu** — Drop-down to view any player's full profile
- **Clan select menu** — Drop-down to view clan info

Per-player profiles include:

- Kill breakdown (zombies, animals, bandits, PvP)
- Death count and survival streak
- Vitals (HP, hunger, thirst, stamina, immunity, battery)
- Status effects (infections, body conditions, fatigue)
- Full inventory (equipment, quickslots, pockets, backpack)
- Skills and skill levels with XP progress
- Profession and perks
- Crafting and building recipes unlocked
- Challenge progress (49 challenges)
- Lore entries found
- Playtime and session count
- Connection history
- Coordinates (admin-only by default)

Data comes from the save file (parsed via SFTP) merged with log-based stats and playtime tracking.

Requires SFTP.

## Playtime Tracking

**Toggle:** `ENABLE_PLAYTIME`

Tracks per-player session durations from connection/disconnection events in the logs. Maintains:

- Total playtime per player
- Session count
- Current session duration (for online players)
- Peak concurrent players and timestamp
- Weekly stats with configurable reset day

Available via the `/playtime` slash command and shown in player profiles.

## Activity Log

**Channel:** `ACTIVITY_LOG_CHANNEL_ID` | **Toggle:** `ENABLE_ACTIVITY_LOG`

Tracks changes between save file snapshots and posts them to Discord:

- **Container changes** — Items added/removed from containers
- **Horse events** — Horses appearing, disappearing, health changes
- **Vehicle changes** — Trunk item changes
- **Fishing** — Fish caught
- **Recipes** — New recipes learned
- **Skills** — Skills unlocked or leveled
- **Professions** — Professions unlocked
- **Lore** — Lore entries found
- **Unique items** — Unique items found
- **Companions** — Companions tamed
- **Challenges** — Challenges completed
- **World events** — Season changes, day changes, airdrops

Each sub-feed has its own toggle (see [Configuration](Configuration#save-based-activity-feeds)).

Requires SFTP.

## Auto Messages

**Toggle:** `ENABLE_AUTO_MESSAGES`

Sends periodic messages to the game server via RCON:

- **Discord link** — Broadcasts your Discord invite link in-game at a configurable interval
- **Promo message** — Custom promotional message broadcast
- **Welcome message** — Personalized greeting when a player joins (via RCON)
- **Welcome file** — Manages the server's `WelcomeMessage.txt` via SFTP (shown to players on connect)

All text is customizable. Welcome file requires SFTP.

## PvP Scheduler

**Toggle:** `ENABLE_PVP_SCHEDULER`

Automated PvP time windows. At the configured start time, the bot:

1. Edits `GameServerSettings.ini` via SFTP to enable PvP
2. Optionally applies additional setting overrides (`PVP_SETTINGS_OVERRIDES`)
3. Announces a countdown in the chat channel
4. Restarts the server after the delay

At the end time, it reverses everything and restarts again.

Features:
- Global start/end time
- Per-day hour overrides (`PVP_HOURS_MON` through `PVP_HOURS_SUN`)
- Limit PvP to specific days of the week (`PVP_DAYS`)
- Optional server name update with PvP status
- Settings overrides during PvP (change difficulty, death penalty, etc.)

Requires SFTP.

## Server Scheduler

**Toggle:** `ENABLE_SERVER_SCHEDULER`

Timed server restarts with optional difficulty profile rotation. See [Server Scheduler](Server-Scheduler) for detailed documentation.

Requires SFTP or Docker access.

## Milestones

**Toggle:** `ENABLE_MILESTONES` (default: off)

Automatic announcements when players reach milestones:

- Kill milestones (100, 500, 1K, 5K, 10K, etc.)
- Playtime milestones (1h, 6h, 12h, 24h, 100h, etc.)
- Survival milestones (days without dying)
- First-ever achievements (first player to reach a profession, challenge, etc.)

Posted to the activity thread.

## Daily/Weekly Recaps

**Toggle:** `ENABLE_RECAPS` (default: off)

Automated summary embeds:

- **Daily recap** — Unique players, kills, deaths, top performers, new players
- **Weekly digest** — Aggregated stats with week-over-week comparisons

## Panel Channel

**Channel:** `PANEL_CHANNEL_ID` (required)

The bot's admin dashboard in Discord. Two persistent embeds:

### Bot Controls
- Settings editor with toggleable display options
- Module status overview
- Diagnostics (uptime, memory, DB size, RCON/SFTP status)

### Game Server Panel
- Server power controls (start, stop, restart) via panel API or Docker
- Quick commands (info, players, save)
- Backup creation
- Game settings editor (GameServerSettings.ini via SFTP)
- Environment settings editor

All panel interactions require Discord Administrator permission.

## Setup Wizard

When RCON isn't configured, the panel channel shows an interactive setup wizard with three hosting profiles:

**🖥️ VPS / Self-hosted** — Bot and game server on the same machine. Pre-fills RCON as `127.0.0.1:8888` and SFTP as `127.0.0.1:22`.

**🌐 BisectHosting / Remote host** — Game server on a remote host. Pre-fills common BisectHosting defaults (RCON port 27015, SFTP port 8821).

**📡 RCON Only** — Minimal setup with just RCON credentials for basic features (server status, chat relay, commands).

The wizard walks through:
1. **RCON connection** — Enter credentials (pre-filled from profile), bot tests the connection live
2. **SFTP connection** — Enter credentials, bot tests and auto-discovers all game file paths
3. **Channel assignment** — Set channel IDs for each feature
4. **Apply** — Writes to `.env` and restarts

No manual file editing required for initial setup.

## Multi-Server

Manage multiple game servers from one bot instance. Each server gets its own:

- RCON connection
- SFTP connection
- Log watcher
- Save service
- Server status embed
- Player stats embed
- Chat relay

Configured via `data/servers.json`. Each server entry has its own credentials, channel IDs, and module toggles.

## Stdin Console

**Toggle:** `ENABLE_STDIN_CONSOLE`

Interactive console for headless hosts (like Pterodactyl). Accepts typed commands through stdin:

- RCON commands sent directly to the game server
- Bot status and diagnostics
- Player list and server info

Useful when you don't have a persistent terminal. Set `STDIN_CONSOLE_WRITABLE=true` to allow write operations.

## Web Panel

**Toggle:** Set `WEB_MAP_PORT` to enable

Browser-based admin dashboard with Discord OAuth authentication and four access tiers (public, survivor, mod, admin). See [Web Panel](Web-Panel) for full documentation.

Tabs: Dashboard, Live Map, Timeline, Players, Clans, Activity, Chat, Items, Console, Settings, Controls, Database.

## Database

All data is stored in a local SQLite database (`data/humanitzbot.db`). The database is the source of truth for all features. Schema includes:

- `activity_log` — All game events (connect, disconnect, kill, death, build, loot, raid, etc.)
- `chat_log` — All chat messages with direction and player info
- `players` — Player registry with cumulative stats
- `player_snapshots` — Periodic stat snapshots
- `structures`, `vehicles`, `world_horses`, `containers` — World entities
- `clans`, `clan_members` — Clan data
- `item_instances`, `item_groups`, `item_movements` — Item fingerprint tracking
- 23 game reference tables (718 items, 122 buildings, 154 recipes, 68 loot tables, etc.)
- 9 timeline tables for historical playback

The database auto-migrates through schema versions. No manual migration needed.

## Game Data

The bot includes a comprehensive game data extract with:

| Category | Count |
|---|---|
| Items | 718 |
| Buildings | 122 |
| Recipes | 154 |
| Loot pools | 68 |
| Loot pool items | 1,875 |
| Vehicles | 27 |
| Car upgrades | 23 |
| Repair data | 57 |
| Furniture | 21 |
| Ammo types | 8 |
| Crops | 6 |
| Animals | 6 |
| Traps | 6 |
| Sprays | 8 |
| Professions | 12 |
| Afflictions | 20 |
| Skills | 21 |
| Challenges | 49 |
| Loading tips | 26 |
| Quests | 18 |
| Lore entries | 12 |
| Spawn locations | 10 |
| Server settings | 24 |

All data is seeded into the SQLite database at startup and available for queries, the web panel, and embed generation.
