# Configuration

Complete reference for every `.env` setting. See [Setup Guide § Configure](Setup-Guide#5-configure-the-bot) for the minimum required settings to get started.

---

**Contents**
- [Required Settings](#required-settings)
- [Channel IDs](#channel-ids)
- [SFTP Credentials](#sftp-credentials)
- [Timezone](#timezone)
- [Feature Toggles — Major Modules](#feature-toggles--major-modules)
- [Feature Toggles — Auto-Messages](#feature-toggles--auto-messages)
- [Feature Toggles — Threads](#feature-toggles--threads)
- [Feature Toggles — Kill & Survival Feed](#feature-toggles--kill--survival-feed)
- [Feature Toggles — Death Loop Detection](#feature-toggles--death-loop-detection)
- [Feature Toggles — Player Stats Sections](#feature-toggles--player-stats-sections)
- [Feature Toggles — Server Status Sections](#feature-toggles--server-status-sections)
- [Feature Toggles — Overview Leaderboards](#feature-toggles--overview-leaderboards)
- [PvP Scheduler](#pvp-scheduler)
- [Polling Intervals](#polling-intervals)
- [Other Settings](#other-settings)

---

## Required Settings

These must be set for the bot to start.

| Setting | Description |
|---------|-------------|
| `DISCORD_TOKEN` | Bot token from the [Discord Developer Portal](https://discord.com/developers/applications) |
| `DISCORD_CLIENT_ID` | Application/Client ID from the Developer Portal |
| `DISCORD_GUILD_ID` | Your Discord server ID |
| `ADMIN_CHANNEL_ID` | Channel for bot notifications, chat relay fallback, and `!admin` alerts |
| `RCON_HOST` | Game server IP address |
| `RCON_PORT` | RCON port (default: `27015`) |
| `RCON_PASSWORD` | RCON password |

## Channel IDs

Optional channels that enable specific features. If omitted, features fall back to `ADMIN_CHANNEL_ID` or are skipped.

| Setting | Description | Required by |
|---------|-------------|-------------|
| `ADMIN_CHANNEL_ID` | Bot notifications, chat fallback, `!admin` alerts | Chat Relay, Bot lifecycle |
| `CHAT_CHANNEL_ID` | Dedicated channel for in-game chat relay | Chat Relay (optional — falls back to admin) |
| `SERVER_STATUS_CHANNEL_ID` | Live server status embed | Server Status |
| `PLAYER_STATS_CHANNEL_ID` | Player/clan stats embed + dropdowns | Player Stats Channel |
| `LOG_CHANNEL_ID` | Activity log events and daily threads | Log Watcher |
| `DISCORD_INVITE_LINK` | Discord invite URL broadcast in-game | Auto-Messages |
| `ADMIN_ALERT_CHANNEL_IDS` | Extra channel IDs for `!admin` alerts (comma-separated). When set, alerts go only to these channels. | Chat Relay |
| `ADMIN_USER_IDS` | Comma-separated Discord user IDs to auto-join to daily threads | All thread-creating modules |

## SFTP Credentials

Required for log parsing, save file analysis, and PvP scheduling. **All file paths are auto-discovered** on first run — you only need the four credentials below.

| Setting | Description |
|---------|-------------|
| `FTP_HOST` | SFTP server address (e.g. `gamesXXX.bisecthosting.com`). Leave blank to skip all SFTP features. |
| `FTP_PORT` | SFTP port (`22` standard, `2022` on Bisect) |
| `FTP_USER` | SFTP username |
| `FTP_PASSWORD` | SFTP password |

Auto-discovered paths (set automatically, override only if needed):

| Setting | Description |
|---------|-----------|
| `FTP_BASE_PATH` | Optional prefix prepended to all paths below. Useful for self-hosted servers where the game isn't at the SFTP root. Example: `/home/user/serverfiles/hzserver` |
| `FTP_LOG_PATH` | Path to `HMZLog.log` |
| `FTP_CONNECT_LOG_PATH` | Path to `PlayerConnectedLog.txt` |
| `FTP_ID_MAP_PATH` | Path to `PlayerIDMapped.txt` |
| `FTP_SAVE_PATH` | Path to `Save_DedicatedSaveMP.sav` |
| `FTP_SETTINGS_PATH` | Path to `GameServerSettings.ini` |
| `FTP_WELCOME_PATH` | Path to `WelcomeMessage.txt` |

## Timezone

| Setting | Default | Description |
|---------|---------|-------------|
| `BOT_TIMEZONE` | `UTC` | IANA timezone for daily thread boundaries, summaries, and displayed times. Examples: `America/New_York`, `Europe/London`, `Australia/Sydney`. See [full list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). |
| `LOG_TIMEZONE` | `UTC` | IANA timezone the game server writes log timestamps in. Most dedicated-server hosts (Bisect, Nitrado, etc.) use UTC. Only change if your server's log timestamps are not in UTC. |

## Feature Toggles — Major Modules

All modules are **enabled by default**. Set to `false` to disable. The bot checks dependencies at startup — missing requirements cause a module to be **skipped** (🟡) rather than crash.

### Core modules (RCON only)

| Setting | Default | Dependencies |
|---------|---------|-------------|
| `ENABLE_STATUS_CHANNELS` | `true` | None |
| `ENABLE_SERVER_STATUS` | `true` | `SERVER_STATUS_CHANNEL_ID` |
| `ENABLE_CHAT_RELAY` | `true` | `ADMIN_CHANNEL_ID` |
| `ENABLE_AUTO_MESSAGES` | `true` | None |
| `ENABLE_PLAYTIME` | `true` | Always active internally |

### SFTP-dependent modules

| Setting | Default | Dependencies |
|---------|---------|-------------|
| `ENABLE_LOG_WATCHER` | `true` | SFTP credentials + `LOG_CHANNEL_ID` |
| `ENABLE_PLAYER_STATS` | `true` | SFTP credentials + `PLAYER_STATS_CHANNEL_ID` |
| `ENABLE_PVP_SCHEDULER` | `false` | SFTP credentials + `PVP_START_TIME` + `PVP_END_TIME` |

> **Startup reporting:** The Bot Online embed shows each module's status — 🟢 Active, ⚫ Disabled, 🟡 Skipped (with reason).

## Feature Toggles — Auto-Messages

Only apply when `ENABLE_AUTO_MESSAGES=true`.

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_AUTO_MSG_LINK` | `true` | Periodic Discord invite link broadcast in-game |
| `ENABLE_AUTO_MSG_PROMO` | `true` | Periodic promo message broadcast in-game |
| `ENABLE_WELCOME_MSG` | `true` | RCON admin welcome message on player join (personalized per-player with playtime + PvP countdown). |
| `ENABLE_WELCOME_FILE` | `true` | Write `WelcomeMessage.txt` to server via SFTP (rich-text join popup). Requires SFTP credentials. |
| `WELCOME_FILE_LINES` | (empty) | Custom welcome file lines (pipe-separated). Leave empty for the rich default layout. Placeholders: `{server_name}`, `{day}`, `{season}`, `{weather}`, `{pvp_schedule}`, `{discord_link}`. Game rich text tags: `<PN>` red, `<PR>` green, `<SP>` ember, `<FO>` gray, `<CL>` blue. Close with `</>`. Multiple tags can appear on the same line for mixed colors. |

## Feature Toggles — Threads

| Setting | Default | Description |
|---------|---------|-------------|
| `USE_CHAT_THREADS` | `true` | Chat relay uses daily threads (`💬 Chat Log — 21 Feb 2026`). Set `false` to post directly in the channel. |
| `USE_ACTIVITY_THREADS` | `true` | Log events use daily threads (`Activity Log — 21 Feb 2026`). Set `false` to post directly in the channel. |

## Feature Toggles — Kill & Survival Feed

Require `ENABLE_LOG_WATCHER` to be **active** (not just enabled).

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_KILL_FEED` | `true` | Post kill/survival deltas to the daily activity thread |
| `ENABLE_PVP_KILL_FEED` | `true` | Post PvP kills (damage→death attribution) |
| `PVP_KILL_WINDOW` | `60000` | Milliseconds to attribute a kill after damage (default 60s) |

## Feature Toggles — Death Loop Detection

Require `ENABLE_LOG_WATCHER` to be **active**. Collapses rapid-fire death embeds into a single summary. All deaths are still counted in stats — only Discord embed spam is reduced.

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_DEATH_LOOP_DETECTION` | `true` | Detect rapid deaths and post a summary instead of individual embeds |
| `DEATH_LOOP_THRESHOLD` | `3` | Number of deaths within the window to trigger collapse |
| `DEATH_LOOP_WINDOW` | `60000` | Time window in milliseconds (default 60s) |

## Feature Toggles — Player Stats Sections

Only apply when `ENABLE_PLAYER_STATS=true`. Control what's shown on individual player embeds.

| Setting | Default | Description |
|---------|---------|-------------|
| `SHOW_VITALS` | `true` | Vitals bars (health, hunger, thirst, stamina, immunity, battery) |
| `SHOW_STATUS_EFFECTS` | `true` | Status effects and body conditions |
| `SHOW_INVENTORY` | `true` | Inventory, equipment, and quick slots |
| `SHOW_RECIPES` | `true` | Unlocked crafting and building recipes |
| `SHOW_LORE` | `true` | Lore entry count |
| `SHOW_CONNECTIONS` | `true` | Connect/disconnect/admin login counts |
| `SHOW_CHALLENGE_DESCRIPTIONS` | `true` | Show challenge descriptions alongside progress numbers |
| `SHOW_RAID_STATS` | `false` | Raid stats (for PVP servers) |
| `SHOW_PVP_KILLS` | `false` | "Last 10 PvP Kills" on the overview embed |

## Feature Toggles — Server Status Sections

Only apply when `ENABLE_SERVER_STATUS=true`. Control what's shown on the server status embed.

| Setting | Default | Description |
|---------|---------|-------------|
| `SHOW_SERVER_SETTINGS` | `true` | Parsed server settings from `GameServerSettings.ini` |
| `SHOW_EXTENDED_SETTINGS` | `true` | Extra settings: bandits, companions, territory, vehicles |
| `SHOW_SETTINGS_GENERAL` | `true` | PvP, Max Players, On Death, Perma Death, Vital Drain, XP Multiplier |
| `SHOW_SETTINGS_TIME` | `true` | Day/Night/Season Length, Start Season |
| `SHOW_SETTINGS_ZOMBIES` | `true` | Zombie Health/Speed/Damage/Spawns/Respawn, Zombie Dogs |
| `SHOW_SETTINGS_ITEMS` | `true` | Weapon Break, Food Decay, Loot Respawn, Air Drops |
| `SHOW_SETTINGS_BANDITS` | `true` | Bandit stats + AI Events (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_COMPANIONS` | `true` | Dog Companion, Companion HP/Dmg (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_BUILDING` | `true` | Building HP/Decay, Gen Fuel, Territory, Dismantle (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_VEHICLES` | `true` | Max Cars (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_SETTINGS_ANIMALS` | `true` | Animal Spawns/Respawn (requires `SHOW_EXTENDED_SETTINGS`) |
| `SHOW_LOOT_SCARCITY` | `true` | Loot rarity breakdown |
| `SHOW_WEATHER_ODDS` | `false` | Weather multiplier breakdown (niche — off by default) |
| `SHOW_SERVER_VERSION` | `true` | Game version (from RCON) |
| `SHOW_SERVER_PERFORMANCE` | `true` | FPS + AI count (from RCON) |
| `SHOW_SERVER_DAY` | `true` | In-game day number |
| `SHOW_SEASON_PROGRESS` | `true` | Day X/Y within current season (requires DaysPerSeason from settings) |

> **Hierarchy:** `SHOW_SERVER_SETTINGS` is the master switch for the entire grid. `SHOW_EXTENDED_SETTINGS` controls the extended section. The 9 category toggles (`SHOW_SETTINGS_*`) give finer control within those sections — extended category toggles only take effect when `SHOW_EXTENDED_SETTINGS=true`.

## Feature Toggles — Overview Leaderboards

Only apply when `ENABLE_PLAYER_STATS=true`. Control which leaderboards appear on the overview embed.

| Setting | Default | Description |
|---------|---------|-------------|
| `SHOW_MOST_BITTEN` | `true` | "Most Bitten" leaderboard |
| `SHOW_MOST_FISH` | `true` | "Most Fish Caught" leaderboard |
| `SHOW_WEEKLY_STATS` | `true` | "This Week" leaderboards alongside all-time (requires save + logs) |
| `WEEKLY_RESET_DAY` | `1` | Day of week to reset weekly stats (0=Sun, 1=Mon, … 6=Sat) |

## PvP Scheduler

Only apply when `ENABLE_PVP_SCHEDULER=true`. See [Features § PvP Scheduler](Features#pvp-scheduler) for a detailed explanation with examples.

| Setting | Default | Description |
|---------|---------|-------------|
| `PVP_START_TIME` | — | PvP turns ON (HH:MM, e.g. `22:00`). Also accepts just the hour: `22` |
| `PVP_END_TIME` | — | PvP turns OFF (HH:MM, e.g. `06:00`). Overnight windows supported. |
| `PVP_RESTART_DELAY` | `10` | Minutes of countdown warnings before restart |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append PvP schedule to server name during PvP window |
| `PVP_DAYS` | (empty) | Comma-separated days PvP is active (e.g. `Mon,Wed,Fri`). Empty = every day. Accepts: `Mon`/`Tue`/`Wed`/`Thu`/`Fri`/`Sat`/`Sun`, full names, or 0–6 (Sun=0). |
| `FTP_SETTINGS_PATH` | auto-discovered | Path to `GameServerSettings.ini` on SFTP |

**Example — PvP 6 PM to 10 PM US Eastern, weekdays only:**

```env
ENABLE_PVP_SCHEDULER=true
PVP_START_TIME=18:00
PVP_END_TIME=22:00
BOT_TIMEZONE=America/New_York
PVP_RESTART_DELAY=10
PVP_UPDATE_SERVER_NAME=true
PVP_DAYS=Mon,Tue,Wed,Thu,Fri
```

## Polling Intervals

All intervals are in **milliseconds** unless noted.

| Setting | Default | Description |
|---------|---------|-------------|
| `CHAT_POLL_INTERVAL` | `10000` (10s) | In-game chat polling via RCON |
| `STATUS_CACHE_TTL` | `30000` (30s) | Server info cache refresh |
| `SERVER_STATUS_INTERVAL` | `30000` (30s) | Server status embed update |
| `STATUS_CHANNEL_INTERVAL` | `300000` (5min) | Voice channel rename (keep ≥5min — Discord rate limit) |
| `LOG_POLL_INTERVAL` | `30000` (30s) | Game log polling via SFTP |
| `SAVE_POLL_INTERVAL` | `300000` (5min) | Save file download + parse |
| `AUTO_MSG_LINK_INTERVAL` | `1800000` (30min) | Discord invite broadcast |
| `AUTO_MSG_PROMO_INTERVAL` | `2700000` (45min) | Promo message broadcast |
| `AUTO_MSG_JOIN_CHECK` | `10000` (10s) | New player join detection |

> **Tip:** Discord rate-limits voice channel renames to ~2 per 10 minutes. Keep `STATUS_CHANNEL_INTERVAL` at 5 minutes or higher.

## Other Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `FIRST_RUN` | `true` (in `.env.example`) | Triggers first-run data import on startup. Auto-set to `false` after completion. |
