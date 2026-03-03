# Architecture

Technical reference for the project structure, data flow, and module system.

## Project Structure

```
humanitzbot/
├── src/
│   ├── index.js                  # Entry point — Discord client, module init
│   ├── config.js                 # All settings from .env with helpers
│   ├── deploy-commands.js        # Slash command registration
│   ├── env-sync.js               # .env ↔ .env.example sync utility
│   ├── stdin-console.js          # Interactive console for headless hosts
│   ├── commands/                 # Slash command files
│   │   ├── panel.js              # /qspanel — server power, backups
│   │   ├── players.js            # /players — online player list
│   │   ├── playerstats.js        # /playerstats — player activity stats
│   │   ├── playtime.js           # /playtime — leaderboard and lookup
│   │   ├── rcon.js               # /rcon — raw RCON commands
│   │   ├── server.js             # /server — server info
│   │   └── threads.js            # /threads — rebuild activity threads
│   ├── db/                       # Database layer
│   │   ├── database.js           # HumanitZDB class — all CRUD operations
│   │   ├── schema.js             # Table definitions, SCHEMA_VERSION
│   │   ├── diff-engine.js        # Save state comparison → change events
│   │   ├── item-fingerprint.js   # Item fingerprint hashing
│   │   ├── item-tracker.js       # Item instance/group reconciliation
│   │   └── build-template-db.js  # Pre-built template DB generator
│   ├── modules/                  # Discord-facing modules
│   │   ├── activity-log.js       # Save-diff activity feed
│   │   ├── anticheat-integration.js # Optional anticheat engine shim
│   │   ├── auto-messages.js      # Welcome + periodic broadcasts
│   │   ├── auto-messages-content.js # Message templates
│   │   ├── chat-relay.js         # Discord ↔ in-game chat bridge
│   │   ├── chat-relay-parser.js  # Chat message parsing
│   │   ├── discord-utils.js      # Shared Discord helpers
│   │   ├── log-watcher.js        # SFTP log polling, kill feed, deaths
│   │   ├── log-watcher-events.js # Event type definitions
│   │   ├── log-watcher-threads.js # Thread management
│   │   ├── milestone-tracker.js  # Automatic milestone announcements
│   │   ├── panel-channel.js      # Admin dashboard in Discord
│   │   ├── panel-constants.js    # Panel embed constants
│   │   ├── panel-diagnostics.js  # Bot diagnostics
│   │   ├── panel-env.js          # .env editor in panel
│   │   ├── panel-multi-server.js # Multi-server panel interactions
│   │   ├── panel-setup-wizard.js # Interactive setup wizard
│   │   ├── player-embed.js       # Player stat embed builder
│   │   ├── player-stats-channel.js # Player leaderboard + profiles
│   │   ├── player-stats-embeds.js  # Embed templates
│   │   ├── pvp-scheduler.js      # Automated PvP windows
│   │   ├── recap-service.js      # Daily/weekly recap embeds
│   │   ├── schedule-utils.js     # Shared scheduling helpers
│   │   ├── server-scheduler.js   # Timed restarts + difficulty profiles
│   │   ├── server-status.js      # Server status embed
│   │   ├── server-status-embeds.js # Status embed templates
│   │   └── status-channels.js    # Voice channel dashboard
│   ├── parsers/                  # Data parsing
│   │   ├── save-parser.js        # UE4 GVAS binary parser
│   │   ├── gvas-reader.js        # Low-level GVAS binary reader
│   │   ├── ue4-names.js          # UE4 blueprint/actor name cleaning
│   │   ├── save-service.js       # SFTP download + parse + DB sync
│   │   ├── game-data.js          # Game data re-exports + curated maps
│   │   ├── game-data-extract.js  # Dynamic extraction from raw tables
│   │   ├── game-reference.js     # Seeds reference data into SQLite
│   │   └── agent-builder.js      # Generates the save agent script
│   ├── rcon/                     # RCON communication
│   │   ├── rcon.js               # TCP connection, command queue, caching
│   │   ├── panel-rcon.js         # WebSocket RCON via Pterodactyl panel
│   │   ├── rcon-colors.js        # In-game color tag helpers
│   │   └── server-info.js        # RCON response parsers
│   ├── server/                   # Server management
│   │   ├── multi-server.js       # Multi-server manager
│   │   ├── panel-api.js          # Pterodactyl panel API client
│   │   ├── server-display.js     # Server display formatting helpers
│   │   └── server-resources.js   # CPU/RAM/disk monitoring
│   ├── tracking/                 # Stat tracking
│   │   ├── player-stats.js       # In-memory player stats (singleton)
│   │   ├── playtime-tracker.js   # Session tracking (singleton)
│   │   ├── kill-tracker.js       # Kill delta tracking
│   │   ├── damage-classifier.js  # Death cause classification
│   │   └── snapshot-service.js   # Periodic world state snapshots
│   ├── web-map/                  # Web panel
│   │   ├── server.js             # Express server, API endpoints
│   │   ├── dev-server.js         # Development server
│   │   ├── auth.js               # Discord OAuth, session, RBAC
│   │   └── public/               # Frontend (HTML, CSS, JS, Leaflet)
│   │       ├── app.js            # Landing page
│   │       ├── panel.js          # Main panel app
│   │       └── timeline.js       # Timeline playback engine
│   └── game-server/
│       └── humanitz-agent.js     # Save parser agent (deployed to game server)
├── data/                         # Runtime data (gitignored except reference data)
├── test/                         # Test suite (node:test)
├── setup.js                      # First-run import utility
├── .env.example                  # Configuration template (160 lines)
└── package.json
```

## Data Sources

| Source | Protocol | What It Provides |
|---|---|---|
| **RCON** | TCP | Live server queries: info, player list, chat, admin commands. Single connection with auto-reconnect. Sequential command queue to avoid overlap. Response caching to prevent flooding. |
| **SFTP** | SSH | Log files (`HMZLog.log`, `PlayerConnectedLog.txt`, `PlayerIDMapped.txt`), save file (`Save_DedicatedSaveMP.sav`), server settings (`GameServerSettings.ini`), welcome file. Supports both legacy monolithic logs and the new `HZLogs/` per-restart rotation (auto-detected). Transient connections: each poll cycle opens and closes a new connection. |
| **Save File** | Binary | UE4 GVAS format. Custom binary parser reads per-player kills, vitals, inventory, perks, recipes, clan data, world entities (structures, vehicles, horses, containers). ~60MB file parsed in seconds. |
| **SQLite** | Local | `better-sqlite3` database. All activity, chat, player data, snapshots, game reference data. Source of truth for all features. Auto-migrating schema. |

## Data Flow

```
                    ┌─────── RCON ──────── Chat, Server Info, Commands
                    │
Game Server ────────┤
                    │
                    └─────── SFTP ──────── Logs ──► LogWatcher ──► activity_log DB
                                │                                      │
                                ├── Save ──► SaveService ──► DiffEngine ──► activity_log DB
                                │                │                              │
                                │                └──► players DB ───────────────┤
                                │                                               │
                                └── Settings ──► ServerStatus                   │
                                                                                ▼
                                                              Discord Embeds + Web Panel
```

1. **DB-first**: All events are inserted into SQLite **before** being posted to Discord or served to the web panel.
2. **Log-based stats**: LogWatcher polls SFTP → parses log lines → inserts into `activity_log` → also updates in-memory PlayerStats and PlaytimeTracker.
3. **Save-based stats**: SaveService downloads save via SFTP → `parseSave()` returns per-player data → DiffEngine compares snapshots to detect changes → changes written to DB → rendered to Discord.
4. **Chat**: ChatRelay polls RCON `fetchchat` → strips timestamp prefixes and rich text tags → inserts into `chat_log` → posts to Discord. Discord and web panel messages are sent to game via RCON `admin` command.
5. **Player identity**: `PlayerIDMapped.txt` maps SteamID64 ↔ name. Multiple modules maintain name lookups. Player resolution cross-validates and uses the most recent name.

## Module Lifecycle

`src/index.js` creates the Discord client, loads slash commands from `src/commands/`, then initializes modules conditionally:

1. **Database** — Always initialized. Schema auto-migrates. Game reference data seeded.
2. **RCON** — Connects if credentials are configured. If not, enters setup wizard mode.
3. **SaveService** — Starts if SFTP is configured. Handles agent mode negotiation.
4. **SnapshotService** — Starts if SaveService is active.
5. **Discord modules** — Each module checks its own toggle and required channels before starting.
6. **Web panel** — Starts if `WEB_MAP_PORT` is set.
7. **Multi-server** — Loads additional server configs from `data/servers.json`.

Each module is a class that receives the Discord client, database, and any dependencies in its constructor. Modules clean up their own Discord messages on startup (delete old bot messages, post fresh embeds).

## Singletons

Three modules are singletons exported as `module.exports = new ClassName()`:

- `src/rcon/rcon.js` — Single RCON connection shared by all modules
- `src/tracking/player-stats.js` — In-memory stat accumulator
- `src/tracking/playtime-tracker.js` — Session tracker

Importing these via `require()` always returns the same instance.

## Database Schema

Current schema version: **14**. Auto-migration handles all upgrades transparently.

### Core Tables

| Table | Purpose |
|---|---|
| `activity_log` | All game events (11 types): connect, disconnect, death, PvP death, build, loot, raid, damage, building destroyed, admin, anticheat |
| `chat_log` | All chat messages with direction, player info, timestamps |
| `players` | Player registry with 133 columns of cumulative stats |
| `player_snapshots` | Periodic stat snapshots |
| `server_snapshots` | Server state snapshots |
| `bot_state` | Key-value store for bot state (display settings, milestones, etc.) |

### World Entity Tables

| Table | Purpose |
|---|---|
| `structures` | All buildings (type, position, health, owner) |
| `vehicles` | All vehicles (type, position, fuel, trunk) |
| `world_horses` | Tamed horses |
| `companions` | Player companions |
| `dead_bodies` | Backpack/body locations |
| `containers` | All containers (position, contents) |
| `loot_actors` | World loot spawns |
| `world_state` | Current world state (day, season, weather) |
| `clans` | Clan registry |
| `clan_members` | Clan membership |
| `server_settings` | GameServerSettings.ini cache |

### Item Tracking Tables

| Table | Purpose |
|---|---|
| `item_instances` | Unique items tracked by fingerprint |
| `item_groups` | Fungible items (identical fingerprints) as counted groups |
| `item_movements` | Provenance chain for item tracking |

### Anticheat Tables

| Table | Purpose |
|---|---|
| `anticheat_flags` | Anomaly detection flags (detector, severity, score, evidence, review status) |
| `player_risk_scores` | Per-player rolling risk assessment |
| `entity_fingerprints` | Universal entity provenance (type, fingerprint, creator, tamper score) |
| `fingerprint_events` | Entity state change log with attribution and confidence |

### Timeline Tables (9)

`timeline_snapshots`, `timeline_players`, `timeline_ai`, `timeline_structures`, `timeline_vehicles`, `timeline_horses`, `timeline_containers`, `timeline_loot_actors`, `death_causes`

### Game Reference Tables (23)

All seeded from game data at startup:

| Table | Rows |
|---|---|
| `game_items` | 718 |
| `game_buildings` | 122 |
| `game_recipes` | 154 |
| `game_loot_pools` | 68 |
| `game_loot_pool_items` | 1,875 |
| `game_vehicles_ref` | 27 |
| `game_car_upgrades` | 23 |
| `game_repair_data` | 57 |
| `game_furniture` | 21 |
| `game_ammo_types` | 8 |
| `game_crops` | 6 |
| `game_animals` | 6 |
| `game_traps` | 6 |
| `game_sprays` | 8 |
| `game_professions` | 12 |
| `game_afflictions` | 20 |
| `game_skills` | 21 |
| `game_challenges` | 49 |
| `game_loading_tips` | 26 |
| `game_quests` | 18 |
| `game_lore` | 12 |
| `game_spawn_locations` | 10 |
| `game_server_setting_defs` | 24 |

## Save Parser

Custom UE4 GVAS binary parser (`src/parsers/save-parser.js` + `src/parsers/gvas-reader.js`).

The save file (`Save_DedicatedSaveMP.sav`) is a binary file in Unreal Engine 4's GVAS (Game Version Archive Save) format. The parser handles:

- GVAS header (magic, version, engine version, custom versions)
- All UE4 property types: `IntProperty`, `FloatProperty`, `BoolProperty`, `StrProperty`, `NameProperty`, `ArrayProperty`, `MapProperty`, `StructProperty`, `EnumProperty`, `TextProperty`
- GUID-tagged properties
- Nested structures of arbitrary depth
- Per-player data extraction (kills, vitals, inventory, skills, perks, recipes, challenges, afflictions, position)
- Clan data extraction

Exports:
- `parseSave(buffer)` — Returns a Map of SteamID → player data
- `parseClanData(buffer)` — Returns clan information
- `PERK_MAP` — Profession perk mappings

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `discord.js` | ^14.14.1 | Discord API client |
| `better-sqlite3` | ^12.6.2 | SQLite database |
| `express` | ^5.2.1 | Web panel HTTP server |
| `ssh2-sftp-client` | ^11.0.0 | SFTP file access |
| `dotenv` | ^16.3.1 | Environment configuration |
| `tailwindcss` | ^3.4.19 | CSS framework (dev only) |

No other runtime dependencies. The project intentionally keeps a minimal dependency tree.

## Testing

Uses Node.js built-in test runner (`node:test`). 791 tests across 26 test files.

```bash
npm test    # node --test test/*.test.js
```

Test files:
- `agent.test.js` — Agent builder and save agent generation
- `anticheat.test.js` — Anticheat integration shim
- `config.test.js` — Configuration parsing (envBool, envTime, timezone helpers)
- `diff-engine.test.js` — Save state comparison and change detection
- `game-data.test.js` — Game data integrity (all reference maps and extractors)
- `howyagarn.test.js` — Howyagarn module integration
- `interactions.test.js` — Discord interaction handling
- `item-fingerprint.test.js` — Item fingerprint hashing
- `item-tracker.test.js` — Item instance/group reconciliation
- `kill-tracking.test.js` — Kill delta tracking and activity feed
- `log-watcher.test.js` — Log line parsing, event batching, PvP kill attribution
- `milestone-tracker.test.js` — Milestone detection and announcements
- `new-parser.test.js` — DB schema, game-reference seeding, save-service, snapshot-service
- `player-stats-channel.test.js` — Player resolution, snapshot merging, embed building
- `player-stats.test.js` — Stat recording, ID resolution, serialization
- `playtime-tracker.test.js` — Session tracking, peak stats, ghost cleanup
- `pvp-scheduler.test.js` — Per-day PvP hours, window detection
- `recap-service.test.js` — Daily/weekly recap generation
- `save-parser.test.js` — UE4 GVAS binary parsing, property types, perk mapping
- `schedule-utils.test.js` — Shared scheduling utilities
- `server-info.test.js` — RCON response parsing
- `stdin-console.test.js` — Interactive console commands
- `threads.test.js` — Thread rebuild from log history
- `timeline.test.js` — Timeline snapshot recording and queries
- `ue4-names.test.js` — Blueprint/actor name cleaning
- `web-map-auth.test.js` — Web panel auth tier resolution and sessions

All tests use mocked I/O — no real RCON, SFTP, Discord, or database connections.
