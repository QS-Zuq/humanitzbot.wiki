# Configuration

All configuration is managed through a single `.env` file. Copy `.env.example` to `.env` and fill in your values. Every key is shown with its default — you only need to change what applies to your setup.

```bash
cp .env.example .env
```

---

**Contents**
- [Required Settings](#required-settings)
- [Connection Settings](#connection-settings)
  - [Discord Bot](#discord-bot)
  - [RCON](#rcon)
  - [SFTP](#sftp)
  - [Pterodactyl Panel API](#pterodactyl-panel-api)
  - [SSH Resource Monitoring](#ssh-resource-monitoring)
- [Channel IDs](#channel-ids)
- [Admin Settings](#admin-settings)
- [Timezone](#timezone)
- [Feature Toggles](#feature-toggles)
  - [Core Modules](#core-modules-rcon-only)
  - [SFTP-Dependent Modules](#sftp-dependent-modules)
  - [Player Map Tracking](#player-map-tracking)
  - [Thread Mode](#thread-mode)
- [Module Settings](#module-settings)
  - [Log Watcher Sub-Features](#log-watcher-sub-features)
  - [Auto-Message Sub-Features](#auto-message-sub-features)
  - [PvP Scheduler](#pvp-scheduler)
  - [Poll Intervals](#poll-intervals)
  - [Agent Mode](#agent-mode)
  - [Web Map](#web-map)
  - [SFTP File Paths](#sftp-file-paths)
- [Display Toggles](#display-toggles)
  - [Player Stats Embed](#player-stats-embed)
  - [Server Status Embed](#server-status-embed)
  - [Overview Leaderboards](#overview-leaderboards)
  - [Admin-Only Sections](#admin-only-sections)
- [Maintenance](#maintenance)

---

## Required Settings

These **must** be set for the bot to start. Everything else is optional.

| Key | Description |
|-----|-------------|
| `DISCORD_TOKEN` | Bot token from the [Discord Developer Portal](https://discord.com/developers/applications) |
| `DISCORD_CLIENT_ID` | Application ID from the same page |
| `DISCORD_GUILD_ID` | Your Discord server ID ([how to find it](https://support.discord.com/hc/en-us/articles/206346498)) |
| `RCON_HOST` | Game server IP address |
| `RCON_PASSWORD` | RCON password from your hosting panel |

With just these five values, the bot will start and provide RCON-based features (server status, chat relay, player list). Add SFTP credentials to unlock log parsing, save file stats, and the full player dashboard.

---

## Connection Settings

### Discord Bot

| Key | Default | Description |
|-----|---------|-------------|
| `DISCORD_TOKEN` | *(required)* | Bot token |
| `DISCORD_CLIENT_ID` | *(required)* | Application / Client ID |
| `DISCORD_GUILD_ID` | *(required)* | Server (guild) ID |

### RCON

| Key | Default | Description |
|-----|---------|-------------|
| `RCON_HOST` | *(required)* | Game server IP or hostname |
| `RCON_PORT` | `8888` | RCON port — HumanitZ default is `8888`. Check your hosting panel for the exact port; some hosts assign a different one |
| `RCON_PASSWORD` | *(required)* | RCON password |
| `GAME_PORT` | *(empty)* | Game port for direct-connect info on the server-status embed. Optional — leave empty to hide the connect line |
| `SERVER_NAME` | *(empty)* | Short display name (appears in daily thread titles / summaries). Multi-server instances use the `name` field in `servers.json` instead |

### SFTP

| Key | Default | Description |
|-----|---------|-------------|
| `FTP_HOST` | *(empty)* | SFTP server hostname |
| `FTP_PORT` | `2022` | SFTP port (see table below) |
| `FTP_USER` | *(empty)* | SFTP username |
| `FTP_PASSWORD` | *(empty)* | SFTP password (or key passphrase when using `FTP_PRIVATE_KEY_PATH`) |
| `FTP_PRIVATE_KEY_PATH` | *(empty)* | Path to SSH private key file for key-based auth (optional, replaces password auth). Example: `~/.ssh/id_rsa` or `C:\Users\you\.ssh\id_ed25519` |

**Common SFTP ports:**

| Port | Host |
|------|------|
| `2022` | BisectHosting (most common) |
| `8821` | Some older BisectHosting plans |
| `22` | Standard SSH/SFTP (self-hosted servers) |
| `21` | Plain FTP (rare, insecure — avoid if possible) |

> **Tip:** Check **SFTP Details** in your hosting panel for the correct port, host, username, and password. These are often different from your panel login and from RCON credentials.

### Pterodactyl Panel API

For hosts that use a Pterodactyl-based panel (BisectHosting, Bloom.host, etc.). Enables the `/qspanel` command (start/stop/restart, console, backups, schedules) and host resource monitoring (CPU/RAM/disk) in the server-status embed.

Non-Pterodactyl users: leave these blank — the bot works perfectly with just RCON + SFTP.

| Key | Default | Description |
|-----|---------|-------------|
| `PANEL_SERVER_URL` | *(empty)* | Full URL when viewing your server in the panel. Example: `https://games.bisecthosting.com/server/a1b2c3d4` |
| `PANEL_API_KEY` | *(empty)* | API key from your panel → Account → API Credentials → Create |
| `ENABLE_PANEL` | `true` | Master toggle for the `/qspanel` command |
| `ENABLE_GAME_SETTINGS_EDITOR` | `true` | Show game settings editor in the panel channel (requires SFTP) |

**How to get your Panel API key:**
1. Go to your hosting panel → **Account** → **API Credentials**
2. Click **Create** — enter a description (e.g. "HumanitZ Bot"), leave Allowed IPs blank
3. Copy the key shown (starts with `ptlc_`) — it won't be shown again

### SSH Resource Monitoring

If you don't have a Pterodactyl panel, you can use SSH for CPU/RAM/disk stats. Reuses FTP_HOST/FTP_USER/FTP_PASSWORD. Most shared game-server hosts do **not** allow SSH — this is for self-hosted servers.

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_SSH_RESOURCES` | `false` | Enable SSH-based resource monitoring |
| `SSH_PORT` | *(uses FTP_PORT)* | SSH port — leave empty to use `FTP_PORT` |
| `RESOURCE_CACHE_TTL` | `30000` | Cache TTL for resource metrics (ms) |

---

## Channel IDs

The bot uses these channels for its various features. Leave a channel ID empty to skip that feature (shown as 🟡 at startup). To get a channel ID: enable Developer Mode in Discord Settings → right-click the channel → Copy Channel ID.

| Key | Purpose | Required For |
|-----|---------|-------------|
| `ADMIN_CHANNEL_ID` | Chat relay, `!admin` alerts, bot online/offline notifications | Chat Relay |
| `CHAT_CHANNEL_ID` | Player chat (in-game → Discord). Empty = uses `ADMIN_CHANNEL_ID` | *(optional)* |
| `LOG_CHANNEL_ID` | Game log events (activity feed, kills, builds, loot) | Log Watcher |
| `SERVER_STATUS_CHANNEL_ID` | Live server-status embed | Server Status |
| `PLAYER_STATS_CHANNEL_ID` | Player stats embed with dropdown menu | Player Stats |
| `PANEL_CHANNEL_ID` | Admin panel (power, console, backups — requires Panel API) | Panel Channel |
| `MAP_CHANNEL_ID` | Auto-post player map image | Player Map (optional) |

> **Tip:** Create dedicated channels for each feature. The bot manages its own messages in these channels — don't post other content in them.

---

## Admin Settings

| Key | Default | Description |
|-----|---------|-------------|
| `ADMIN_ALERT_CHANNEL_IDS` | *(empty)* | Extra channel IDs to receive `!admin` alerts (comma-separated). When set, alerts go ONLY to these channels |
| `ADMIN_USER_IDS` | *(empty)* | Discord user IDs auto-joined to daily threads (comma-separated). Enable Developer Mode → right-click user → Copy User ID |
| `ADMIN_ROLE_IDS` | *(empty)* | Discord role IDs auto-joined to daily threads (comma-separated). Requires **Server Members Intent** enabled in Discord Developer Portal |
| `ADMIN_VIEW_PERMISSIONS` | `Administrator` | Comma-separated Discord permissions that grant "admin view" for admin-only embed sections. Anyone with ANY of these sees admin-only content. Examples: `Administrator`, `ManageGuild`, `ManageChannels`, `ModerateMembers` |

---

## Timezone

| Key | Default | Description |
|-----|---------|-------------|
| `BOT_TIMEZONE` | `UTC` | IANA timezone for daily threads, summaries, and all displayed times. Examples: `America/New_York`, `Europe/London`, `Australia/Sydney`. [Full list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
| `LOG_TIMEZONE` | `UTC` | Timezone the game server writes log timestamps in. Most hosts (Bisect, Nitrado) use UTC — only change if your server logs use a different timezone |
| `DISCORD_INVITE_LINK` | *(empty)* | Shown in-game as a periodic broadcast + in the welcome popup. Leave empty to skip |

---

## Feature Toggles

All modules are enabled by default. The bot checks dependencies at startup — if a required config value is missing (e.g. no SFTP credentials for log watcher), the module is auto-skipped (🟡). Explicitly disabled modules show as ⚫. No module will crash because another is off.

### Core Modules (RCON only)

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_STATUS_CHANNELS` | `true` | Voice-channel player-count dashboard |
| `ENABLE_SERVER_STATUS` | `true` | Live server-status text embed |
| `ENABLE_CHAT_RELAY` | `true` | Bidirectional chat bridge + `!admin` alerts |
| `ENABLE_AUTO_MESSAGES` | `true` | Periodic broadcasts + join welcomes |
| `ENABLE_PLAYTIME` | `true` | Cumulative playtime tracking |

### SFTP-Dependent Modules

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_LOG_WATCHER` | `true` | SFTP log parsing → daily activity threads |
| `ENABLE_PLAYER_STATS` | `true` | Save-file parsing → stats embed + dropdown |

### Player Map Tracking

Tracks player positions from the save file. Powers the `/map` command and optional auto-post to `MAP_CHANNEL_ID`. Requires SFTP save file access and the `@napi-rs/canvas` package.

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_PLAYER_MAP` | `false` | Enable player position tracking from save file |
| `MAP_POLL_INTERVAL` | `300000` | How often to poll save for positions (ms, default 5 min) |
| `MAP_WIDTH` | `1024` | Output image width in pixels |
| `MAP_SHOW_OFFLINE` | `true` | Include offline players on the map |
| `MAP_SHOW_NAMES` | `true` | Show player names next to markers |
| `MAP_IMAGE_URL` | *(empty)* | Custom map image URL (default: built-in HumanitZ map) |

### Thread Mode

| Key | Default | Description |
|-----|---------|-------------|
| `USE_CHAT_THREADS` | `true` | Post chat into daily threads (`true`) or directly into the channel (`false`) |
| `USE_ACTIVITY_THREADS` | `true` | Post activity logs into daily threads (`true`) or directly into the channel (`false`) |

> When threads are enabled, a new thread is created each day with an inline starter embed. Threads auto-archive after 24 hours of inactivity.

---

## Module Settings

### Log Watcher Sub-Features

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_KILL_FEED` | `true` | Post zombie kill batches to daily activity thread |
| `ENABLE_PVP_KILL_FEED` | `true` | Post PvP kills (damage → death attribution) |
| `PVP_KILL_WINDOW` | `60000` | Milliseconds to attribute a kill after damage (default 60s) |
| `ENABLE_DEATH_LOOP_DETECTION` | `true` | Collapse rapid-fire death embeds into a summary |
| `DEATH_LOOP_THRESHOLD` | `3` | Deaths within window to trigger collapse |
| `DEATH_LOOP_WINDOW` | `60000` | Time window for death loop detection (ms) |

**Save-based activity feeds** (posted to the activity thread from save-file diffs):

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_FISHING_FEED` | `true` | "Player caught 3 fish (1 pike)" |
| `ENABLE_RECIPE_FEED` | `true` | "Player learned Crafting: Firearm, Building: Furnace" |
| `ENABLE_SKILL_FEED` | `true` | "Player unlocked Mechanic skill" |
| `ENABLE_PROFESSION_FEED` | `true` | "Player unlocked a new profession" |
| `ENABLE_LORE_FEED` | `true` | "Player found 2 new lore entries" |
| `ENABLE_UNIQUE_FEED` | `true` | "Player found/crafted unique item" |
| `ENABLE_COMPANION_FEED` | `true` | "Player tamed a companion / found a horse" |
| `ENABLE_WORLD_EVENT_FEED` | `true` | Season changes, day milestones, airdrops |
| `ENABLE_CHALLENGE_FEED` | `true` | Show challenge completion events (e.g. "Player completed Bear Hunter") in the activity feed |

> These feeds detect changes between successive save-file polls and post activity embeds to the daily activity thread. They require `ENABLE_PLAYER_STATS=true` (save-file parsing).

> **PvP Kill Attribution:** When a player takes damage from another player and then dies within the kill window, the death is attributed as a PvP kill. All deaths are still counted in stats — only the Discord embed presentation changes. Log timestamps are minute-precision, so the window should be generous (60s default is recommended).

### Auto-Message Sub-Features

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_AUTO_MSG_LINK` | `true` | Periodic Discord-link broadcast (RCON admin message) |
| `ENABLE_AUTO_MSG_PROMO` | `true` | Periodic promo-message broadcast (RCON admin message) |
| `ENABLE_WELCOME_MSG` | `true` | RCON admin welcome on player join (per-player, with playtime + PvP info) |
| `ENABLE_WELCOME_FILE` | `true` | Write `WelcomeMessage.txt` to server via SFTP (colored join popup). Requires SFTP credentials |
| `AUTO_MSG_LINK_TEXT` | *(empty)* | Custom Discord link broadcast text. Leave empty for default. Placeholders: `{server_name}`, `{day}`, `{season}`, `{weather}`, `{pvp_schedule}`, `{discord_link}` |
| `AUTO_MSG_PROMO_TEXT` | *(empty)* | Custom promo broadcast text. Leave empty for default |
| `WELCOME_FILE_LINES` | *(empty)* | Custom welcome lines (pipe-separated `|`). Game rich text tags: `<PN>` red, `<PR>` green, `<SP>` ember, `<FO>` gray, `<CL>` blue — close with `</>` |

### PvP Scheduler

Toggles PvP on/off at scheduled times via SFTP settings edit + server restart. Requires SFTP credentials + `PVP_START_TIME` + `PVP_END_TIME`.

| Key | Default | Description |
|-----|---------|-------------|
| `ENABLE_PVP_SCHEDULER` | `false` | Disabled by default |
| `PVP_START_TIME` | `18:00` | PvP turns ON (HH:MM in `BOT_TIMEZONE`) |
| `PVP_END_TIME` | `22:00` | PvP turns OFF (HH:MM in `BOT_TIMEZONE`) |
| `PVP_RESTART_DELAY` | `10` | Minutes of countdown warnings before restart (10, 5, 3, 2, 1) |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append "PVP Enabled HH:MM-HH:MM tz" to server name during PvP |
| `PVP_DAYS` | *(empty)* | Days PvP is active (e.g. `Mon,Wed,Fri`). Empty = every day. Accepts: `Mon`/`Tue`/.../`Sun`, full names, or 0-6 (Sun=0) |
| `PVP_SETTINGS_OVERRIDES` | *(empty)* | JSON object of `GameServerSettings.ini` keys to change when PvP is ON. Reverted when PvP turns OFF. Example: `{"OnDeath":"0","VitalDrain":"1"}` |
| `PVP_HOURS_MON` … `PVP_HOURS_SUN` | *(empty)* | Per-day PvP hour overrides. Format: `HH:MM-HH:MM`. Blank = use global start/end above |

> **How it works:** When PvP turns ON, the bot connects via SFTP, edits `GameServerSettings.ini` (toggles `PVP=1`, applies any `PVP_SETTINGS_OVERRIDES`), then triggers a server restart via the Panel API. When PvP turns OFF, it reverts the changes and restarts again. The original setting values are cached in memory so they can be restored exactly.

### Poll Intervals

How often each module checks for updates. Defaults are safe for most setups. All values in milliseconds.

| Key | Default | Description |
|-----|---------|-------------|
| `CHAT_POLL_INTERVAL` | `10000` | Chat polling (10s) |
| `STATUS_CACHE_TTL` | `30000` | RCON status cache (30s) |
| `STATUS_CHANNEL_INTERVAL` | `300000` | Voice channel renames (5 min — Discord rate limit safe) |
| `SERVER_STATUS_INTERVAL` | `30000` | Server status embed refresh (30s) |
| `LOG_POLL_INTERVAL` | `30000` | SFTP log polling (30s) |
| `SAVE_POLL_INTERVAL` | `300000` | Save file download (5 min) |
| `AUTO_MSG_LINK_INTERVAL` | `1800000` | Discord link broadcast (30 min) |
| `AUTO_MSG_PROMO_INTERVAL` | `2700000` | Promo message broadcast (45 min) |
| `AUTO_MSG_JOIN_CHECK` | `10000` | Join-check for welcome message (10s) |

### Agent Mode

The bot can use a lightweight parser on the game server instead of downloading the full ~60 MB save file every poll. The parser writes a compact ~200-500 KB JSON cache; the bot downloads only that — **97% less bandwidth**.

| Key | Default | Description |
|-----|---------|-------------|
| `AGENT_MODE` | `auto` | `auto` = try agent first, fall back to direct download. `agent` = agent only. `direct` = always download full `.sav` |
| `AGENT_TRIGGER` | `auto` | How the bot triggers the remote parser: `auto` tries panel command first (if Panel API is configured), then SSH, then skips. Options: `auto`, `panel`, `ssh`, or `none` |
| `AGENT_PANEL_COMMAND` | `parse-save` | Console command the host wrapper listens for (Panel trigger) |
| `AGENT_PANEL_DELAY` | `5000` | ms to wait after sending panel command before checking for cache |
| `AGENT_NODE_PATH` | `node` | Path to Node.js binary on the game server |
| `AGENT_REMOTE_DIR` | *(empty)* | Where to upload the agent script (default: same directory as save file) |
| `AGENT_CACHE_PATH` | *(empty)* | Explicit path to `humanitz-cache.json` (for host-managed agents) |
| `AGENT_TIMEOUT` | `120000` | Max ms to wait for agent to finish (default 120s) |
| `AGENT_POLL_INTERVAL` | `90000` | Poll interval when agent is active (ms). Faster than `SAVE_POLL_INTERVAL` since the cache is only ~500KB. Min 30s. Set to `0` to use `SAVE_POLL_INTERVAL` for both modes |

> **BisectHosting users:** The agent `panel` trigger is not yet available. Use `AGENT_TRIGGER=none` with a Pterodactyl schedule (see [Save Agent § Method 3](Save-Agent#method-3-host-managed-cron--schedule)), or use `AGENT_MODE=direct` (classic full download).

> **Self-hosted / SSH users:** The bot auto-deploys the parser script and runs it via SSH. Needs SSH access + Node.js 16+ on the game server. If nothing works, `auto` falls back to downloading the full `.sav`.

### Web Map

Standalone Express web server serving an interactive Leaflet map with live player positions, heatmaps, and admin actions. Requires `ENABLE_PLAYER_MAP=true` for position data. **Not started automatically by the bot** — run separately: `node src/web-map/server.js`.

| Key | Default | Description |
|-----|---------|-------------|
| `WEB_MAP_PORT` | `3000` | HTTP port for the web map server |
| `MAP_WORLD_X_MIN` | `-20000` | UE4 world X at bottom of map image |
| `MAP_WORLD_X_MAX` | `260000` | UE4 world X at top of map image |
| `MAP_WORLD_Y_MIN` | `-370000` | UE4 world Y at left of map image |
| `MAP_WORLD_Y_MAX` | `20000` | UE4 world Y at right of map image |
| `MAP_HEATMAP_GRID` | `50` | Heatmap grid resolution |
| `MAP_MAX_HISTORY` | `500` | Max position history entries per player |

#### Discord OAuth2 Authentication (optional)

When configured, visitors must log in with Discord and have the required role or permission to access the map. Without these env vars, the web map is publicly accessible.

| Key | Default | Description |
|-----|---------|-------------|
| `DISCORD_OAUTH_SECRET` | *(required)* | OAuth2 client secret from Discord Developer Portal → OAuth2 |
| `WEB_MAP_CALLBACK_URL` | *(required)* | Public callback URL, e.g. `http://localhost:3000/auth/callback` |
| `WEB_MAP_SESSION_SECRET` | *(auto-generated)* | Random string for cookie signing. Auto-generated if empty |
| `WEB_MAP_ALLOWED_ROLES` | *(empty)* | Comma-separated Discord role IDs. If empty, requires **Administrator** permission |

> **Setup:** In the [Discord Developer Portal](https://discord.com/developers), go to your app → OAuth2 → add `WEB_MAP_CALLBACK_URL` as a redirect. Copy the Client Secret to `DISCORD_OAUTH_SECRET`. The Client ID is your existing `DISCORD_CLIENT_ID`.

> **Calibration:** Map coordinate calibration is a one-time setup saved to `data/map-calibration.json`. Use the CLI tool: `node tools/calibrate-map.js`. The web map loads the calibration file automatically.

### SFTP File Paths

Auto-discovered on first run. Override only if auto-discovery fails.

| Key | Default | Description |
|-----|---------|-------------|
| `FTP_BASE_PATH` | *(empty)* | Prefix for all paths below (e.g. `/home/user/serverfiles/hzserver` for self-hosted) |
| `FTP_LOG_PATH` | `/HumanitZServer/HMZLog.log` | Main game log |
| `FTP_CONNECT_LOG_PATH` | `/HumanitZServer/PlayerConnectedLog.txt` | Player connection log |
| `FTP_ID_MAP_PATH` | `/HumanitZServer/PlayerIDMapped.txt` | SteamID ↔ name mapping |
| `FTP_SAVE_PATH` | `/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav` | Save file |
| `FTP_SETTINGS_PATH` | `/HumanitZServer/GameServerSettings.ini` | Server settings file |
| `FTP_WELCOME_PATH` | `/HumanitZServer/WelcomeMessage.txt` | Welcome message file |

---

## Display Toggles

Control what sections appear in Discord embeds. All toggles are independent — disabling one never affects another.

### Player Stats Embed

| Key | Default | Description |
|-----|---------|-------------|
| `SHOW_RAID_STATS` | `false` | Raid stats — **off by default** (PvE servers have no raid data). Enable for PvP servers |
| `SHOW_PVP_KILLS` | `false` | "Last 10 PvP Kills" on the overview embed |
| `SHOW_VITALS` | `true` | Health, hunger, thirst, energy, infection |
| `SHOW_STATUS_EFFECTS` | `true` | Active afflictions |
| `SHOW_INVENTORY` | `true` | Equipped items |
| `SHOW_RECIPES` | `true` | Unlocked recipes |
| `SHOW_LORE` | `true` | Lore entries found |
| `SHOW_CONNECTIONS` | `true` | Join/leave history |
| `SHOW_CHALLENGE_DESCRIPTIONS` | `true` | Challenge descriptions alongside progress |
| `SHOW_COORDINATES` | `false` | Player position from save file — **off by default** (sensitive) |

**Fine-grained sub-toggles** (parent section must also be enabled):

<details>
<summary>Vitals sub-stats</summary>

| Key | Default |
|-----|---------|
| `SHOW_HEALTH` | `true` |
| `SHOW_HUNGER` | `true` |
| `SHOW_THIRST` | `true` |
| `SHOW_STAMINA` | `true` |
| `SHOW_IMMUNITY` | `true` |
| `SHOW_BATTERY` | `true` |

</details>

<details>
<summary>Status effects sub-sections</summary>

| Key | Default |
|-----|---------|
| `SHOW_PLAYER_STATES` | `true` |
| `SHOW_BODY_CONDITIONS` | `true` |
| `SHOW_INFECTION_BUILDUP` | `true` |
| `SHOW_FATIGUE` | `true` |

</details>

<details>
<summary>Inventory sub-sections</summary>

| Key | Default |
|-----|---------|
| `SHOW_EQUIPMENT` | `true` |
| `SHOW_QUICK_SLOTS` | `true` |
| `SHOW_POCKETS` | `true` |
| `SHOW_BACKPACK` | `true` |

</details>

<details>
<summary>Recipes sub-sections</summary>

| Key | Default |
|-----|---------|
| `SHOW_CRAFTING_RECIPES` | `true` |
| `SHOW_BUILDING_RECIPES` | `true` |

</details>

<details>
<summary>Connections sub-sections</summary>

| Key | Default |
|-----|---------|
| `SHOW_CONNECT_COUNT` | `true` |
| `SHOW_ADMIN_ACCESS` | `true` |

</details>

<details>
<summary>Raid sub-sections</summary>

| Key | Default |
|-----|---------|
| `SHOW_RAIDS_OUT` | `true` |
| `SHOW_RAIDS_IN` | `true` |

</details>

### Server Status Embed

| Key | Default | Description |
|-----|---------|-------------|
| `SHOW_SERVER_SETTINGS` | `true` | Server settings grid (from `GameServerSettings.ini`) |
| `SHOW_EXTENDED_SETTINGS` | `true` | Bandits, companions, territory, vehicles |
| `SHOW_LOOT_SCARCITY` | `true` | Loot rarity breakdown |
| `SHOW_WEATHER_ODDS` | `false` | Weather multiplier breakdown (niche) |
| `SHOW_SERVER_VERSION` | `true` | Game version (from RCON) |
| `SHOW_SERVER_PERFORMANCE` | `true` | FPS + AI count (from RCON) |
| `SHOW_HOST_RESOURCES` | `true` | CPU/RAM/disk (requires Panel API or SSH) |
| `SHOW_SERVER_DAY` | `true` | In-game day number |
| `SHOW_SEASON_PROGRESS` | `true` | Day X/Y within current season |
| `SHOW_WORLD_STATS` | `true` | Show world stats (structures, vehicles, zombie kills) from save file on the server status embed |

**Per-category toggles within the settings grid** (requires `SHOW_SERVER_SETTINGS=true`):

| Key | Default | Category |
|-----|---------|----------|
| `SHOW_SETTINGS_GENERAL` | `true` | PvP, Max Players, On Death, Perma Death, Vital Drain, XP Multiplier |
| `SHOW_SETTINGS_TIME` | `true` | Day/Night/Season Length, Start Season |
| `SHOW_SETTINGS_ZOMBIES` | `true` | Zombie Health/Speed/Damage/Spawns/Respawn |
| `SHOW_SETTINGS_ITEMS` | `true` | Weapon Break, Food Decay, Loot Respawn, Air Drops |
| `SHOW_SETTINGS_BANDITS` | `true` | Bandit stats + AI Events (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_COMPANIONS` | `true` | Dog Companion, Companion HP/Dmg (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_BUILDING` | `true` | Building HP/Decay, Gen Fuel, Territory (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_VEHICLES` | `true` | Max Cars (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_ANIMALS` | `true` | Animal Spawns/Respawn (requires `SHOW_EXTENDED_SETTINGS`) |

### Overview Leaderboards

| Key | Default | Description |
|-----|---------|-------------|
| `SHOW_MOST_BITTEN` | `true` | "Most Bitten" leaderboard |
| `SHOW_MOST_FISH` | `true` | "Most Fish Caught" leaderboard |
| `SHOW_WEEKLY_STATS` | `true` | "This Week" alongside all-time stats |
| `WEEKLY_RESET_DAY` | `1` | Day to reset weekly stats (0=Sun, 1=Mon, … 6=Sat) |

### Admin-Only Sections

When `true`, that section is only visible to Discord users with the permissions listed in `ADMIN_VIEW_PERMISSIONS` (default: Administrator). Other users see the embed without those sections — no error, just hidden.

| Key | Default | Description |
|-----|---------|-------------|
| `SHOW_VITALS_ADMIN_ONLY` | `false` | Restrict vitals to admins |
| `SHOW_STATUS_EFFECTS_ADMIN_ONLY` | `false` | Restrict status effects |
| `SHOW_INVENTORY_ADMIN_ONLY` | `false` | Restrict inventory |
| `SHOW_RECIPES_ADMIN_ONLY` | `false` | Restrict recipes |
| `SHOW_LORE_ADMIN_ONLY` | `false` | Restrict lore |
| `SHOW_CONNECTIONS_ADMIN_ONLY` | `false` | Restrict connection history |
| `SHOW_RAID_STATS_ADMIN_ONLY` | `false` | Restrict raid stats |
| `SHOW_CHALLENGE_DESCRIPTIONS_ADMIN_ONLY` | `false` | Restrict challenge descriptions |
| `SHOW_COORDINATES_ADMIN_ONLY` | `true` | Restrict coordinates (**on by default** — coordinates are sensitive) |

---

## Maintenance

| Key | Default | Description |
|-----|---------|-------------|
| `FIRST_RUN` | `false` | Downloads logs via SFTP and rebuilds player-stats + playtime data. Automatically set to `false` after first successful start. Note: the code default is `false`, but `.env.example` ships with `FIRST_RUN=true` so new installs run the import automatically |
| `NUKE_BOT` | `false` | Factory reset — wipes ALL bot messages from Discord, deletes local data files, re-imports from server logs via SFTP. Runs once, then automatically resets to `false`. Use when starting over or fixing corrupted state |

> **Note:** `NUKE_THREADS=true` is accepted as a backward-compatible alias for `NUKE_BOT`.

> **Warning:** `NUKE_BOT=true` is destructive. It deletes every message the bot has posted plus all local data files, then rebuilds from scratch. Only use as a last resort.
