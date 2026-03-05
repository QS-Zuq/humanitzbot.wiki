# Configuration

Complete reference for every `.env` setting. The bot creates `.env` from `.env.example` on first run. All settings have sensible defaults — only the Discord and RCON sections are required to start.

Display settings (anything starting with `SHOW_`) can also be changed at runtime through the panel channel in Discord. Runtime changes are stored in the database and persist across restarts without editing `.env`.

## Discord (required)

| Key | Default | Description |
|---|---|---|
| `DISCORD_TOKEN` | — | Bot token from the Developer Portal |
| `DISCORD_CLIENT_ID` | — | Application/Client ID from the Developer Portal |
| `DISCORD_GUILD_ID` | — | Your Discord server ID |

## RCON

| Key | Default | Description |
|---|---|---|
| `RCON_HOST` | — | Game server IP address (or `127.0.0.1` for localhost) |
| `RCON_PORT` | `8888` | RCON TCP port |
| `RCON_PASSWORD` | — | RCON password from GameServerSettings.ini |
| `GAME_PORT` | — | Game port shown in the server status embed (display only) |
| `PUBLIC_HOST` | `RCON_HOST` | Public IP shown in the server status embed (useful when RCON is on localhost) |
| `SERVER_NAME` | — | Short display name for this server instance |

## SFTP

| Key | Default | Description |
|---|---|---|
| `FTP_HOST` | — | SFTP server address |
| `FTP_PORT` | `2022` | SFTP port |
| `FTP_USER` | — | SFTP username |
| `FTP_PASSWORD` | — | SFTP password |
| `FTP_PRIVATE_KEY_PATH` | — | Path to SSH private key file (alternative to password) |
| `FTP_BASE_PATH` | — | Prefix prepended to all file paths (for hosts with non-standard roots) |

### SFTP File Paths

These are auto-discovered by the setup wizard and `npm run setup`. You only need to set them manually if auto-discovery fails.

| Key | Default |
|---|---|
| `FTP_LOG_PATH` | `/HumanitZServer/HMZLog.log` | Also supports `HZLogs/` per-restart logs (auto-detected) |
| `FTP_CONNECT_LOG_PATH` | `/HumanitZServer/PlayerConnectedLog.txt` |
| `FTP_ID_MAP_PATH` | `/HumanitZServer/PlayerIDMapped.txt` |
| `FTP_SAVE_PATH` | `/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav` |
| `FTP_SETTINGS_PATH` | `/HumanitZServer/GameServerSettings.ini` |
| `FTP_WELCOME_PATH` | `/HumanitZServer/WelcomeMessage.txt` |

## Channels

| Key | Default | Description |
|---|---|---|
| `PANEL_CHANNEL_ID` | — | **Required.** Admin dashboard channel. All bot controls flow through here. |
| `ADMIN_CHANNEL_ID` | — | Fallback channel for admin notifications |
| `CHAT_CHANNEL_ID` | — | Discord ↔ in-game chat relay channel |
| `LOG_CHANNEL_ID` | — | Log watcher output (kills, deaths, connections) |
| `SERVER_STATUS_CHANNEL_ID` | — | Auto-updating server status embed |
| `PLAYER_STATS_CHANNEL_ID` | — | Player leaderboard and stat profiles |
| `ACTIVITY_LOG_CHANNEL_ID` | — | Activity feed from save file diffs (containers, horses, vehicles) |

## Admin Access

| Key | Default | Description |
|---|---|---|
| `ADMIN_USER_IDS` | — | Comma-separated Discord user IDs with admin access |
| `ADMIN_ROLE_IDS` | — | Comma-separated Discord role IDs with admin access. Requires Server Members Intent. |
| `ADMIN_ALERT_CHANNEL_IDS` | — | Comma-separated channel IDs for high-priority alerts |
| `ADMIN_VIEW_PERMISSIONS` | `Administrator` | Discord permissions that grant admin-view access to sensitive embed sections. Comma-separated permission names (e.g., `Administrator,ManageGuild`). |
| `DISCORD_INVITE_LINK` | — | Server invite link used in auto-messages |

## Timezone

| Key | Default | Description |
|---|---|---|
| `BOT_TIMEZONE` | `UTC` | IANA timezone for daily threads, summaries, and displayed times (e.g., `America/New_York`, `Europe/London`) |
| `LOG_TIMEZONE` | `UTC` | Timezone the game server writes log timestamps in. Most hosts use UTC. |

## Module Toggles

All modules default to enabled (except where noted). Set to `false` to disable.

| Key | Default | Description |
|---|---|---|
| `ENABLE_STATUS_CHANNELS` | `true` | Voice channel dashboard (player count, time) |
| `ENABLE_SERVER_STATUS` | `true` | Auto-updating server status embed |
| `ENABLE_CHAT_RELAY` | `true` | Discord ↔ in-game chat bridge |
| `ENABLE_AUTO_MESSAGES` | `true` | Welcome messages and periodic broadcasts |
| `ENABLE_PLAYTIME` | `true` | Playtime tracking and leaderboards |
| `ENABLE_LOG_WATCHER` | `true` | Log file polling, kill feed, death tracking |
| `ENABLE_PLAYER_STATS` | `true` | Player stat tracking from logs |
| `ENABLE_MILESTONES` | `false` | Automatic milestone announcements (kill, survival, playtime) |
| `ENABLE_RECAPS` | `false` | Daily/weekly recap embeds |

## Thread Mode

| Key | Default | Description |
|---|---|---|
| `USE_CHAT_THREADS` | `true` | Chat messages go into daily threads. When `false`, posts directly to the channel. |
| `USE_ACTIVITY_THREADS` | `true` | Activity events go into daily threads. When `false`, posts directly to the channel. |

## Log Watcher

| Key | Default | Description |
|---|---|---|
| `ENABLE_KILL_FEED` | `true` | Post zombie kill batches to activity thread |
| `ENABLE_PVP_KILL_FEED` | `true` | Post PvP kills to activity thread |
| `PVP_KILL_WINDOW` | `60000` | Milliseconds after a damage event to attribute a subsequent death as a PvP kill |
| `ENABLE_DEATH_LOOP_DETECTION` | `true` | Collapse rapid repeated deaths into a single message |
| `DEATH_LOOP_THRESHOLD` | `3` | Number of deaths within the window to trigger collapse |
| `DEATH_LOOP_WINDOW` | `60000` | Time window in milliseconds for death loop detection |

## Save-Based Activity Feeds

These control which save-diff events get posted to the activity thread. All default to `true`.

| Key | Description |
|---|---|
| `ENABLE_FISHING_FEED` | "Player caught 3 fish" |
| `ENABLE_RECIPE_FEED` | "Player learned Firearm, Furnace" |
| `ENABLE_SKILL_FEED` | "Player unlocked Mechanic skill" |
| `ENABLE_PROFESSION_FEED` | "Player unlocked Mechanic" |
| `ENABLE_LORE_FEED` | "Player found 2 lore entries" |
| `ENABLE_UNIQUE_FEED` | "Player found unique item" |
| `ENABLE_COMPANION_FEED` | "Player tamed a companion" |
| `ENABLE_CHALLENGE_FEED` | "Player completed Bear Hunter" |
| `ENABLE_WORLD_EVENT_FEED` | Season/day changes, airdrops |

## Activity Log

| Key | Default | Description |
|---|---|---|
| `ENABLE_ACTIVITY_LOG` | `true` | Track item movements, horse changes, world events from save diffs |
| `ENABLE_CONTAINER_LOG` | `true` | Container item add/remove events |
| `ENABLE_HORSE_LOG` | `true` | Horse appeared/disappeared/health events |
| `ENABLE_VEHICLE_LOG` | `true` | Vehicle trunk changes |
| `SHOW_INVENTORY_LOG` | `false` | Player inventory changes (sensitive, off by default) |
| `SHOW_INVENTORY_LOG_ADMIN_ONLY` | `true` | Restrict inventory log to admin-view users |

## Auto Messages

| Key | Default | Description |
|---|---|---|
| `ENABLE_AUTO_MSG_LINK` | `true` | Periodic Discord invite link broadcast in-game |
| `ENABLE_AUTO_MSG_PROMO` | `true` | Periodic promo message broadcast in-game |
| `ENABLE_WELCOME_MSG` | `true` | RCON welcome message when a player joins |
| `ENABLE_WELCOME_FILE` | `true` | SFTP-managed WelcomeMessage.txt on the server |
| `AUTO_MSG_LINK_TEXT` | — | Custom text for the Discord link broadcast (blank = default) |
| `AUTO_MSG_PROMO_TEXT` | — | Custom text for the promo broadcast (blank = default) |
| `WELCOME_FILE_LINES` | — | Custom welcome file lines, pipe-separated (`Line 1|Line 2|Line 3`) |

## PvP Scheduler

Automated PvP windows. Requires SFTP to edit GameServerSettings.ini and restart the server.

| Key | Default | Description |
|---|---|---|
| `ENABLE_PVP_SCHEDULER` | `false` | Enable PvP time windows |
| `PVP_START_TIME` | `18:00` | PvP enable time (HH:MM in BOT_TIMEZONE) |
| `PVP_END_TIME` | `22:00` | PvP disable time |
| `PVP_RESTART_DELAY` | `10` | Countdown minutes before PvP restart |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append PvP status to the server name |
| `PVP_DAYS` | — | Limit PvP to specific days. Comma-separated: `mon,wed,fri` or `1,3,5` (0=Sun). Blank = every day. |
| `PVP_SETTINGS_OVERRIDES` | — | JSON object of GameServerSettings.ini keys to apply during PvP. Example: `{"OnDeath":"0","VitalDrain":"1"}` |

### Per-Day PvP Hours

Override the global PvP window for specific days:

| Key | Example | Description |
|---|---|---|
| `PVP_HOURS_MON` | `18:00-22:00` | Monday override |
| `PVP_HOURS_TUE` | `18:00-22:00` | Tuesday override |
| `PVP_HOURS_WED` | `18:00-22:00` | Wednesday override |
| `PVP_HOURS_THU` | `18:00-22:00` | Thursday override |
| `PVP_HOURS_FRI` | `18:00-22:00` | Friday override |
| `PVP_HOURS_SAT` | `14:00-23:00` | Saturday override |
| `PVP_HOURS_SUN` | `14:00-20:00` | Sunday override |

If a per-day override is set, it takes priority over `PVP_START_TIME` / `PVP_END_TIME` for that day.

## Server Scheduler

Timed server restarts with optional difficulty profiles. Requires SFTP or Docker access. See [Server Scheduler](Server-Scheduler) for detailed usage.

| Key | Default | Description |
|---|---|---|
| `ENABLE_SERVER_SCHEDULER` | `false` | Enable scheduled restarts |
| `RESTART_TIMES` | — | Comma-separated restart times in BOT_TIMEZONE (e.g., `06:00,14:00,22:00`) |
| `RESTART_DELAY` | `10` | Countdown minutes before restart |
| `RESTART_PROFILES` | — | Comma-separated profile names to cycle through on each restart |
| `RESTART_ROTATE_DAILY` | `true` | Shift the profile rotation each day so the same time slot gets different profiles |
| `DOCKER_CONTAINER` | — | Docker container name for restart commands |

## Poll Intervals

All values in milliseconds.

| Key | Default | Min | Description |
|---|---|---|---|
| `SAVE_POLL_INTERVAL` | `300000` (5 min) | `60000` | How often to download and parse the save file |
| `LOG_POLL_INTERVAL` | `30000` (30s) | `10000` | How often to poll log files via SFTP |
| `CHAT_POLL_INTERVAL` | `10000` (10s) | `5000` | How often to poll RCON for chat messages |
| `SERVER_STATUS_INTERVAL` | `30000` (30s) | `15000` | How often to refresh the server status embed |

## Save Agent

Reduces bandwidth by having the game server write a pre-parsed JSON cache instead of downloading the full save file. See [Save Agent](Save-Agent) for full details.

| Key | Default | Description |
|---|---|---|
| `AGENT_MODE` | `auto` | `auto` = try agent, fall back to direct. `agent` = agent only. `direct` = always download full save. |
| `AGENT_TRIGGER` | `auto` | How to trigger cache generation. `auto` = RCON → SSH → none. `rcon`, `panel`, `ssh`, `none`. |
| `AGENT_PANEL_COMMAND` | `createHZSocket` | RCON/console command that tells the server to write `humanitz-cache.json` |
| `AGENT_PANEL_DELAY` | `3000` | Milliseconds to wait after trigger before downloading cache |
| `AGENT_NODE_PATH` | `node` | Path to Node.js on the game server (SSH trigger only) |
| `AGENT_REMOTE_DIR` | — | Where to upload the agent (default: same dir as save) |
| `AGENT_CACHE_PATH` | — | Explicit path to humanitz-cache.json (for host-managed agents) |
| `AGENT_TIMEOUT` | `120000` | Max wait for agent execution (ms) |
| `AGENT_POLL_INTERVAL` | `90000` (90s) | Poll interval when agent mode is active (smaller cache = faster polling) |

## Pterodactyl Panel API

For server power controls, resource monitoring, and backups through hosting panels that use Pterodactyl.

| Key | Default | Description |
|---|---|---|
| `PANEL_SERVER_URL` | — | Full URL to your server in the panel (e.g., `https://games.host.com/server/abc123`) |
| `PANEL_API_KEY` | — | API key from your panel account |
| `ENABLE_PANEL` | `true` | Enable the `/qspanel` command and panel API features |
| `ENABLE_GAME_SETTINGS_EDITOR` | `true` | Enable the in-panel GameServerSettings.ini editor |
| `ENABLE_SSH_RESOURCES` | `false` | Use SSH for CPU/RAM monitoring instead of the panel API |
| `SSH_PORT` | `FTP_PORT` | SSH port if different from SFTP port |
| `RESOURCE_CACHE_TTL` | `30000` | Cache duration for resource metrics (ms) |

## Web Panel

| Key | Default | Description |
|---|---|---|
| `WEB_MAP_PORT` | — | Port for the web panel (empty = disabled) |
| `DISCORD_OAUTH_SECRET` | — | OAuth2 client secret from Discord Developer Portal |
| `WEB_MAP_CALLBACK_URL` | — | OAuth2 redirect URI (must match Developer Portal config) |
| `WEB_MAP_TRUST_PROXY` | `loopback` | Express trust proxy setting. Set to `1` for Pterodactyl/Docker hosts. See [Express docs](https://expressjs.com/en/guide/behind-proxies.html). |
| `WEB_MAP_SESSION_SECRET` | — | Session signing secret (auto-generated if not set; sessions won't survive restarts) |
| `WEB_PANEL_SURVIVOR_ROLES` | — | Discord role IDs for survivor access (comma-separated). Empty = any guild member. |
| `WEB_PANEL_MOD_ROLES` | — | Discord role IDs for mod access |
| `WEB_PANEL_ADMIN_ROLES` | — | Discord role IDs for admin access. Empty = Discord Administrator permission. |

See [Web Panel](Web-Panel) for full documentation.

## Display Settings — Server Status Embed

These control what appears in the server status embed. All default to `true` unless noted.

| Key | Default | Description |
|---|---|---|
| `SHOW_SERVER_SETTINGS` | `true` | Server settings grid from GameServerSettings.ini |
| `SHOW_EXTENDED_SETTINGS` | `true` | Bandits, companions, territory, vehicles in settings grid |
| `SHOW_SETTINGS_GENERAL` | `true` | PvP, Max Players, On Death, etc. |
| `SHOW_SETTINGS_TIME` | `true` | Day/Night/Season Length, Start Season |
| `SHOW_SETTINGS_ZOMBIES` | `true` | Zombie Health/Speed/Damage/Spawns/Respawn |
| `SHOW_SETTINGS_ITEMS` | `true` | Weapon Break, Food Decay, Loot Respawn, Air Drops |
| `SHOW_SETTINGS_BANDITS` | `true` | Bandit stats + AI Events |
| `SHOW_SETTINGS_COMPANIONS` | `true` | Dog Companion, Companion HP/Dmg |
| `SHOW_SETTINGS_BUILDING` | `true` | Building HP/Decay, Gen Fuel, Territory, Dismantle |
| `SHOW_SETTINGS_VEHICLES` | `true` | Max Cars |
| `SHOW_SETTINGS_ANIMALS` | `true` | Animal Spawns/Respawn |
| `SHOW_LOOT_SCARCITY` | `true` | Loot rarity breakdown |
| `SHOW_WEATHER_ODDS` | `false` | Weather multiplier breakdown |
| `SHOW_SERVER_VERSION` | `true` | Game version from RCON |
| `SHOW_SERVER_PERFORMANCE` | `true` | FPS + AI count from RCON |
| `SHOW_HOST_RESOURCES` | `true` | CPU/RAM/disk from panel API or SSH |
| `SHOW_SERVER_DAY` | `true` | In-game day number |
| `SHOW_SEASON_PROGRESS` | `true` | Current day within the season |
| `SHOW_WORLD_STATS` | `true` | Structures, vehicles, zombie kills from save |

## Display Settings — Player Stats Embed

| Key | Default | Admin-Only Key | Description |
|---|---|---|---|
| `SHOW_VITALS` | `true` | `SHOW_VITALS_ADMIN_ONLY` | Health, hunger, thirst, stamina, immunity |
| `SHOW_STATUS_EFFECTS` | `true` | `SHOW_STATUS_EFFECTS_ADMIN_ONLY` | Player states, body conditions, infections |
| `SHOW_INVENTORY` | `true` | `SHOW_INVENTORY_ADMIN_ONLY` | Equipment, quickslots, pockets, backpack |
| `SHOW_RECIPES` | `true` | `SHOW_RECIPES_ADMIN_ONLY` | Crafting and building recipes |
| `SHOW_LORE` | `true` | `SHOW_LORE_ADMIN_ONLY` | Lore entries found |
| `SHOW_SKILLS` | `true` | `SHOW_SKILLS_ADMIN_ONLY` | Skill tree and levels |
| `SHOW_CONNECTIONS` | `true` | `SHOW_CONNECTIONS_ADMIN_ONLY` | Join count and admin access |
| `SHOW_RAID_STATS` | `false` | `SHOW_RAID_STATS_ADMIN_ONLY` | Raids initiated and received |
| `SHOW_PVP_KILLS` | `false` | — | Last 10 PvP kills on overview embed |
| `SHOW_COORDINATES` | `false` | `SHOW_COORDINATES_ADMIN_ONLY` | Player position (default: off, admin-only) |
| `SHOW_CHALLENGE_DESCRIPTIONS` | `true` | `SHOW_CHALLENGE_DESCRIPTIONS_ADMIN_ONLY` | Challenge descriptions alongside progress |

### Vitals Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_HEALTH` | `true` |
| `SHOW_HUNGER` | `true` |
| `SHOW_THIRST` | `true` |
| `SHOW_STAMINA` | `true` |
| `SHOW_IMMUNITY` | `true` |
| `SHOW_BATTERY` | `true` |

### Status Effects Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_PLAYER_STATES` | `true` |
| `SHOW_BODY_CONDITIONS` | `true` |
| `SHOW_INFECTION_BUILDUP` | `true` |
| `SHOW_FATIGUE` | `true` |

### Inventory Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_EQUIPMENT` | `true` |
| `SHOW_QUICK_SLOTS` | `true` |
| `SHOW_POCKETS` | `true` |
| `SHOW_BACKPACK` | `true` |

### Recipes Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_CRAFTING_RECIPES` | `true` |
| `SHOW_BUILDING_RECIPES` | `true` |

### Connections Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_CONNECT_COUNT` | `true` |
| `SHOW_ADMIN_ACCESS` | `true` |

### Raid Sub-Toggles

| Key | Default |
|---|---|
| `SHOW_RAIDS_OUT` | `true` |
| `SHOW_RAIDS_IN` | `true` |

### Container / Horse Display

| Key | Default | Admin-Only Key |
|---|---|---|
| `SHOW_CONTAINERS` | `true` | `SHOW_CONTAINERS_ADMIN_ONLY` (`true`) |
| `SHOW_HORSES` | `true` | `SHOW_HORSES_ADMIN_ONLY` (`false`) |

### Leaderboard Toggles

| Key | Default | Description |
|---|---|---|
| `SHOW_MOST_BITTEN` | `true` | Most bitten leaderboard on the overview embed |
| `SHOW_MOST_FISH` | `true` | Most fish caught leaderboard |
| `SHOW_WEEKLY_STATS` | `true` | Weekly leaderboards alongside all-time |
| `WEEKLY_RESET_DAY` | `1` | Day to reset weekly baseline (0=Sun, 1=Mon, ..., 6=Sat) |

## Other

| Key | Default | Description |
|---|---|---|
| `FIRST_RUN` | `false` | Set to `true` to trigger first-run import on startup |
| `NUKE_BOT` | `false` | Factory reset: wipes all bot messages, deletes local data, re-imports everything. Resets itself to `false` after running. |
| `ENABLE_STDIN_CONSOLE` | `false` | Interactive console via stdin (for headless hosts) |
| `STDIN_CONSOLE_WRITABLE` | `false` | Allow the stdin console to write/modify data |
| `ENV_SCHEMA_VERSION` | `2` | Internal schema version for env-sync. Do not change. |
