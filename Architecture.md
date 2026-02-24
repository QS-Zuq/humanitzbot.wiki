# Architecture

## Project Structure

```
humanitzbot/
├── .env.example              # Template for environment variables
├── .gitignore
├── package.json
├── README.md
├── setup.js                  # First-run setup, import, and validation utility
├── data/                     # Runtime data (partially gitignored)
│   ├── player-stats.json     # Log-based player stats
│   ├── playtime.json         # Cumulative playtime records
│   ├── kill-tracker.json     # Persistent all-time kill accumulator
│   ├── pvp-kills.json        # PvP kill history (last 50 kills)
│   ├── server-settings.json  # Cached server INI (from SFTP)
│   ├── day-counts.json       # Daily event counters (summary persistence)
│   ├── humanitz.db           # SQLite database (structured save data)
│   ├── player-locations.json # Player position history (map tracker)
│   ├── map-calibration.json  # Web map coordinate calibration
│   ├── dt-*.txt              # Game reference data (git-tracked)
│   └── game-tables-raw.json  # Raw extracted game tables (git-tracked)
├── test/                     # Unit tests (node:test)
│   └── *.test.js             # Test files for all major modules
└── src/
    ├── index.js              # Entry point — starts bot, wires modules
    ├── config.js             # Loads and validates .env configuration
    ├── rcon.js               # Source RCON client with auto-reconnect
    ├── server-info.js        # RCON command wrappers & response parsers
    ├── chat-relay.js         # Bidirectional chat bridge with daily threads
    ├── status-channels.js    # Live voice channel dashboard
    ├── server-status.js      # Live server status text embed
    ├── player-stats-channel.js # Player stats embed with player + clan dropdowns
    ├── player-stats.js       # Log-based per-player stat tracker
    ├── playtime-tracker.js   # Cumulative playtime tracker
    ├── log-watcher.js        # SFTP log parser with daily threads
    ├── save-parser.js        # Backward-compatible shim re-exporting from parsers/save-parser.js
    ├── player-embed.js       # Player stat embed builder
    ├── player-map.js         # Player position tracker + map image generation
    ├── game-data.js          # Extracted game data (professions, afflictions, challenges)
    ├── auto-messages.js      # Periodic in-game broadcasts + join welcomes
    ├── pvp-scheduler.js      # Scheduled PvP toggling via SFTP + server restart
    ├── panel-channel.js      # Two-embed admin dashboard (bot controls + server panel)
    ├── panel-api.js          # Pterodactyl Panel API client (power, backups, resources)
    ├── server-resources.js   # CPU/RAM/disk monitoring (Pterodactyl or SSH backend)
    ├── multi-server.js       # Multi-server manager (additional server instances)
    ├── deploy-commands.js    # Manual slash command registration script
    ├── db/                   # SQLite database layer
    │   ├── database.js       # better-sqlite3 wrapper with upsert/query helpers
    │   └── schema.js         # Table definitions, migrations, and versioning
    ├── game-server/          # Game server agent scripts
    │   └── humanitz-agent.js  # Standalone save parser agent (auto-generated, deployed to game server)
    ├── parsers/              # Save file parsing pipeline
    │   ├── save-parser.js    # Comprehensive UE4 GVAS parser (players, world, structures, vehicles, etc.)
    │   ├── gvas-reader.js    # Low-level GVAS binary reader
    │   ├── save-service.js   # Save-to-DB orchestrator (direct / agent / auto modes)
    │   ├── agent-builder.js  # Generates standalone agent script for game server deployment
    │   └── game-reference.js # Seeds static game data into SQLite
    ├── web-map/              # Interactive web map server
    │   ├── server.js         # Express + Leaflet HTTP server
    │   ├── auth.js           # Discord OAuth2 authentication with HMAC-signed cookies and role-based access
    │   ├── dev-server.js     # Standalone development server for testing the web map UI without the full bot
    │   └── public/           # Static assets (HTML, CSS, JS)
    └── commands/
        ├── server.js         # /server
        ├── players.js        # /players
        ├── playtime.js       # /playtime
        ├── playerstats.js    # /playerstats
        ├── map.js            # /map (players, heatmap, trail, stats)
        ├── rcon.js           # /rcon (admin only)
        ├── panel.js          # /qspanel (admin only)
        └── threads.js        # /threads (admin only)
```

## Module Reference

### Entry Point (`index.js`)
Creates the Discord client, loads slash commands, handles interactions (slash commands + persistent select menus), starts all modules on ready, and manages graceful shutdown. Initialises the SQLite database (`HumanitZDB`) and `SaveService` pipeline at startup. Features a dependency-aware startup system that checks each module's requirements (FTP credentials, channel IDs, parent module status) before starting it, and records the result as 🟢 Active, ⚫ Disabled, or 🟡 Skipped with a specific reason. Posts **Bot Online** / **Bot Offline** notification embeds with the full module status report to the admin channel. Handles `uncaughtException` and `unhandledRejection` for crash resilience.

### Config (`config.js`)
Loads environment variables via `dotenv`. Validates required values (token, IDs, RCON). Provides typed config with defaults for all optional settings. Uses an `envBool(key, default)` helper for clean boolean toggle handling. Exports timezone-aware date helpers (`getToday()`, `getDateLabel()`, `formatTime()`) that all modules use for consistent daily thread boundaries and displayed times based on `BOT_TIMEZONE`.

### RCON (`rcon.js`)
Custom Source RCON client designed for HumanitZ's non-standard response behavior. Features:
- TCP connection with authentication
- Command serialization (one at a time)
- Response collection with 1s idle timeout (HumanitZ sends data in multiple packets)
- Response caching with configurable TTL
- Auto-reconnect on disconnect (15s delay)
- Non-standard packet handling (treats oversized packets as raw text)

### Server Info (`server-info.js`)
Wraps RCON commands (`info`, `Players`, `admin`, `fetchchat`) into parsed objects. Handles the various response formats HumanitZ returns.

### Chat Relay (`chat-relay.js`)
- **Inbound:** Polls `fetchchat` via RCON, diffs against previous snapshot, parses HumanitZ markup (`<PN>Name</>`), relays to daily thread
- **Outbound:** Listens for Discord messages in the chat channel (falls back to admin channel if `CHAT_CHANNEL_ID` is not set), sends as `admin` RCON with `[Discord] DisplayName:` prefix so in-game players see who sent the message
- **!admin:** Detects in-game `!admin` calls, pings @here in the daily chat thread (falls back to admin channel), replies in-game
- **Thread creation:** Uses starter-message + `startThread()` for inline visibility. Admin users from `ADMIN_USER_IDS` are auto-joined. Falls back to the main channel if thread creation fails, so messages are never silently dropped.

### Status Channels (`status-channels.js`)
Creates/manages a locked voice channel showing player count. Handles category creation, permission overrides, and rate-limit-safe renaming.

### Server Status (`server-status.js`)
Posts and continuously edits a single embed in a dedicated text channel. Combines server info, player list, playtime leaderboard, activity stats, and peak statistics. Uses saved message IDs (`data/message-ids.json`) to reuse the existing embed on restart.

### Player Stats Channel (`player-stats-channel.js`)
Main data hub. Downloads save files via SFTP, parses them, and merges with log-based stats. Manages:
- **Cross-validated player resolver** (`_resolvePlayer()`) — fetches a player from all three data sources (playtime, log stats, save data) and reconciles overlapping fields: name (most-recent-event timestamp wins), lastActive (max of playtime.lastSeen and stats.lastEvent), and firstSeen (playtime only)
- Kill and survival tracker (cumulative across player deaths — kills, headshots, days survived, afflictions, etc.)
- Kill and survival activity feed (posts batched deltas to daily activity thread)
- Overview embed with leaderboards (top killers, playtime, survivors, afflicted)
- Player select menu (full per-player stats including First Seen date)
- Clan select menu (aggregated clan stats)
- **Message persistence** — saves its message ID to `data/message-ids.json` so it can edit the same embed across restarts

### Player Stats (`player-stats.js`)
Tracks every log event per-player: deaths, builds (with item breakdown), raids, loot, damage (classified by source), connects, admin access, cheat flags, name changes. Resolves name-only events to SteamIDs via ID map and playtime tracker.

### Playtime Tracker (`playtime-tracker.js`)
Session-based playtime tracking. Periodic auto-save with rollback on failure. Peak tracking (today's peak, all-time peak, unique players today) using timezone-aware date boundaries via `config.getToday()`. Ghost entry cleanup, duration formatting. `getPlaytime()` returns `{ name, totalMs, totalFormatted, sessions, isReturning, firstSeen, lastSeen, lastLogin }` so that downstream modules (e.g. `_resolvePlayer()`) can cross-validate timestamps.

### Log Watcher (`log-watcher.js`)
Connects to SFTP, polls `HMZLog.log` and `PlayerConnectedLog.txt` using partial downloads (byte offset). Parses all events, records stats, and posts to daily Discord threads. Daily threads are created by sending a starter embed message in the log channel and then calling `startThread()` on that message — this makes threads appear inline in the channel feed rather than only in the threads panel. Admin users listed in `ADMIN_USER_IDS` are automatically added to new threads so they stay visible. Falls back to the main log channel if thread creation fails. Timestamp regexes handle both standard years (`2026`) and comma-separated years (`2,026`) that some HumanitZ server builds produce. Batches build/loot/raid events to reduce spam. Tracks PvP damage→death correlation for kill attribution. Persists PvP kill history to `data/pvp-kills.json`. Runs a proactive midnight rollover check every 60 seconds to ensure daily summaries post promptly at midnight in the configured timezone.

### Save Parser (`save-parser.js` — shim)
Backward-compatible shim that re-exports from `parsers/save-parser.js`. Maintained so that existing `require('./save-parser')` calls continue to work. Used by `player-stats-channel.js` for the existing merge pipeline.

### Player Map (`player-map.js`)
Tracks player positions from save file data and generates map overlay images. Used on-demand by the `/map` command and optional auto-post to `MAP_CHANNEL_ID` — it is **not** an auto-started module. Features:
- Position history per player (last X/Y/Z, yaw, online status, timestamped trail)
- Heatmap grid: aggregate position frequency across all players
- Map overlay generation via `@napi-rs/canvas` — renders player markers, names, trails onto the game's island map image
- Heatmap image generation — color-coded grid overlay showing activity density
- Persists to `data/player-locations.json`
- Summary stats (total tracked, online count, total data points)

Powers the `/map` command and optional auto-post to `MAP_CHANNEL_ID`.

### Player Embed (`player-embed.js`)
Builds detailed Discord embeds for individual player stats. Shared between `/playerstats` command and the persistent dropdown.

### Game Data (`game-data.js`)
Static game data extracted from the HumanitZ pak file DataTables. Provides human-readable names for professions (12 starting perks), afflictions, skill effects, challenges, and loading tips. Used by save-parser and embed builders to enrich raw save data with proper display names.

### Auto Messages (`auto-messages.js`)
Periodic broadcasts (Discord link, promo) and join detection. Compares current player list against previous snapshot. Anti-spam cooldown prevents stacking welcome + broadcast messages. Exports `buildWelcomeContent()` which generates the rich-text `WelcomeMessage.txt` layout — server info, inline leaderboards (top survivors, killers, clans), PvP schedule, Discord link. Uploads via SFTP at startup and after each save poll. Uses per-line game color tags (`<PR>`, `<SP>`, `<FO>`, `<CL>`) with inline multi-color for rank + stat separation.

### PvP Scheduler (`pvp-scheduler.js`)
Toggles PvP on/off at configured real-world hours. Every 60 seconds, checks whether the current time (in the configured IANA timezone) falls inside the PvP window. Supports per-day hour overrides (`PVP_HOURS_MON`–`SUN`) so different days can have different PvP windows, with global `PVP_START_TIME`/`PVP_END_TIME` as fallback. Overnight windows are handled correctly across day boundaries. When a state change is needed, runs a countdown with in-game + Discord warnings (10, 5, 3, 2, 1 min), then downloads `GameServerSettings.ini` via SFTP, toggles the `PVP=` line, uploads the file, and restarts the server. Posts state-change embeds to the daily activity thread. Only updates internal state after a confirmed restart.

### Panel Channel (`panel-channel.js`)
Two-embed admin dashboard in a dedicated Discord channel. The top embed (Bot Controls) shows bot status, uptime, and module report, with buttons for environment config editing (select category → modal → write `.env` + live apply), game settings editing (SFTP-based `GameServerSettings.ini`, toggleable via `ENABLE_GAME_SETTINGS_EDITOR`), welcome message editing, broadcast messages, and bot restart. The bottom embed (Game Server Panel) is shown when Pterodactyl panel API is configured, displaying live server state, resource usage (CPU/RAM/disk with progress bars), power control buttons (start/stop/restart/backup/kill), backup management, and panel schedules. All interactions are admin-only (require `Administrator` Discord permission). Env writes use a mutex lock and sanitize values to prevent injection.

### Panel API (`panel-api.js`)
Pterodactyl Panel API client singleton. Parses `PANEL_SERVER_URL` to extract the API base URL and server identifier. Provides methods for server resources (CPU, RAM, disk, uptime, state), power management (start, stop, restart, kill), console commands, backup management (list, create, delete, download URL), file access (read, write, list), and server details. All methods return null or throw when panel is not configured. Works with any Pterodactyl-based host (BisectHosting, Bloom.host, etc.).

### Server Resources (`server-resources.js`)
CPU, RAM, and disk monitoring singleton with two backends: Pterodactyl API (via `panel-api.js`) and SSH shell (reuses FTP credentials). `getResources()` returns `{ cpu, memUsed, memTotal, memPercent, diskUsed, diskTotal, diskPercent, uptime, source }`. Values are cached for `RESOURCE_CACHE_TTL` ms (default 30s). Exports `formatBytes()` and `formatUptime()` helpers used by the panel channel.

### Multi-Server Manager (`multi-server.js`)
Manages additional game server instances beyond the primary `.env`-configured server. Each extra server gets its own isolated RconManager, PlayerStats, PlaytimeTracker, and all other module instances. Server configs are stored in `data/servers.json`. Per-server data lives in `data/servers/<server-id>/`. Provides `loadServers()`, `saveServers()`, and a `MultiServerManager` class that handles lifecycle (start/stop) and interaction routing for all additional servers.

### Deploy Commands (`deploy-commands.js`)
Standalone script for registering slash commands. Not needed in normal operation (commands auto-register on startup), but available for manual use.

### Database (`db/database.js`)
SQLite database wrapper using `better-sqlite3`. Features:
- Auto-initialisation with table creation on first run
- Schema versioning and migration support
- WAL mode for concurrent reads during bot operation
- Cached prepared statements for performance
- Convenience upsert/query helpers for every data domain: players, clans, clan members, world state, structures, vehicles, companions, dead bodies, containers, loot actors, quests, server settings, and game reference tables

### Database Schema (`db/schema.js`)
Full SQLite schema definitions for structured save data. Tables: `players`, `clans`, `clan_members`, `world_state`, `structures`, `vehicles`, `companions`, `dead_bodies`, `containers`, `loot_actors`, `quests`, `server_settings`, `game_items`, `game_professions`, `game_afflictions`, `game_skills`, `game_challenges`, `game_recipes`, `game_quests`, `game_lore`, `game_loading_tips`. Includes schema versioning to handle migrations across bot updates.

### Save Service (`parsers/save-service.js`)
Orchestrates the save-file → database pipeline. Three operating modes:
- **Direct**: SFTP download of the full ~60MB `.sav`, parsed locally (classic behavior)
- **Agent**: Deploys a lightweight parser onto the game server — parses locally, writes a compact ~200-500KB JSON cache. Bot downloads only the cache. 97% less bandwidth.
- **Auto** (default): Tries agent first, falls back to direct if the game server doesn't have Node.js or SSH exec.

Agent execution strategies: SSH upload+exec, Pterodactyl panel command, external scheduler (none), or auto-cascade.

### Save Parser — New (`parsers/save-parser.js`)
Comprehensive UE4 GVAS parser that extracts all game data domains: players (stats, vitals, inventory, perks, recipes, challenges), world state, structures, vehicles, companions, dead bodies, containers, loot actors, quests. Writes structured output consumed by the database layer.

### GVAS Reader (`parsers/gvas-reader.js`)
Low-level binary reader for UE4 GVAS save format. Position-tracking Buffer wrapper with methods for all UE4 property types (Bool, Int, Float, String, Enum, Struct, Array, Map, Set, Guid, etc.).

### Agent Builder (`parsers/agent-builder.js`)
Generates the standalone `humanitz-agent.js` script by bundling the GVAS reader and save parser into a single zero-dependency Node.js file. The agent can be deployed to the game server via SSH/SFTP and run independently to produce the JSON cache.

### Game Reference (`parsers/game-reference.js`)
Seeds static game data (from `data/dt-*.txt` and `data/game-tables-raw.json`) into the SQLite database. Maps perk indices to profession names, affliction IDs to display names, item IDs to categories, etc.

### Web Map Server (`web-map/server.js`)
Standalone Express HTTP server serving an interactive Leaflet-based map. Features:
- 4K game map as a tile layer
- Live player positions from save data
- Hover/click for player stats, inventory, vitals
- Admin actions (kick/ban via RCON)
- Calibration mode for coordinate mapping
- API endpoints for player data, heatmaps, stats

Not auto-started by the bot — run separately: `node src/web-map/server.js`.

## Data Flow

```
Game Server
    │
    ├── RCON ──────────> rcon.js ──> server-info.js ──> chat-relay.js
    │   (commands)                                      status-channels.js
    │                                                   server-status.js
    │                                                   auto-messages.js
    │
    ├── SFTP ──────────> log-watcher.js ──────────────> player-stats.js
    │   (HMZLog.log)                                    playtime-tracker.js
    │   (ConnectedLog)
    │   (IDMapped.txt)
    │
    ├── SFTP ──────────> player-stats-channel.js ─────> save-parser.js (legacy)
    │   (Save file)      (kill-tracker.json)
    │   (ClanData.sav)
    │
    ├── SFTP ──────────> save-service.js ─────────────> parsers/save-parser.js
    │   (Save file)      (direct mode)                  db/database.js → humanitz.db
    │    or
    ├── Agent ─────────> humanitz-agent.js ───────────> humanitz-cache.json
    │   (on game server) (agent mode)                   ↓ (SFTP download)
    │                                                   save-service.js → database.js
    │
    ├── SFTP ──────────> pvp-scheduler.js
    │   (Settings.ini)   (PvP toggle + restart)
    │
    ├── SFTP <─────────── auto-messages.js
    │   (WelcomeMessage)  (writes rich-text join popup)
    │
    ├── Save data ─────> player-map.js ───────────────> /map command
    │   (positions)       (position history + heatmap)   MAP_CHANNEL_ID auto-post
    │                                                    web-map/server.js (HTTP)
    │
    ├── Panel API ─────> panel-api.js ────────────────> panel-channel.js
    │   (Pterodactyl)     (power, backups, resources)   (admin dashboard)
    │                                                   server-resources.js
    │
    └── Multi-Server ──> multi-server.js ─────────────> Isolated per-server
        (servers.json)    (additional instances)          module instances
```

## Data Files

| File | Description |
|------|-------------|
| `data/player-stats.json` | All log-derived per-player stats (deaths, builds, raids, damage, etc.) |
| `data/playtime.json` | Cumulative playtime, session counts, peak stats |
| `data/kill-tracker.json` | All-time kill and survival accumulator (survives in-game death resets) |
| `data/pvp-kills.json` | PvP kill history (last 50 kills), created by Log Watcher |
| `data/server-settings.json` | Cached server INI settings, downloaded from SFTP by Player Stats Channel |
| `data/day-counts.json` | Daily event counters for daily summary persistence across restarts |
| `data/welcome-stats.json` | Cached leaderboard data used to build `WelcomeMessage.txt` |
| `data/message-ids.json` | Persisted Discord message IDs for server-status and player-stats embeds (survives restarts) |
| `data/servers.json` | Multi-server configurations (additional server RCON/SFTP/channel settings) |
| `data/servers/<id>/` | Per-server isolated data (player-stats, playtime, kill-tracker, etc.) |
| `data/humanitz.db` | SQLite database — structured save data (players, clans, structures, vehicles, etc.) |
| `data/player-locations.json` | Player position history for map tracker and heatmaps |
| `data/map-calibration.json` | Web map coordinate calibration (world bounds → pixel mapping) |
