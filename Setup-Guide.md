# Setup Guide

## 1. Create a Discord Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** and give it a name
3. Go to the **Bot** tab and click **Reset Token** — copy the token
4. Under **Privileged Gateway Intents**, enable **Message Content Intent**
5. Go to **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Permissions: `View Channels`, `Send Messages`, `Send Messages in Threads`, `Embed Links`, `Read Message History`, `Add Reactions`, `Manage Channels`, `Manage Messages`, `Manage Threads`, `Connect`, `Create Public Threads`, `Mention Everyone`
6. Copy the generated URL and open it in your browser to invite the bot to your server

## 2. Get Your Discord IDs

Enable **Developer Mode** in Discord settings first (User Settings → Advanced → Developer Mode).

| ID | How to get it |
|----|--------------|
| **Client ID** | Discord Developer Portal → your app → General Information |
| **Guild ID** | Right-click your Discord server name → Copy Server ID |
| **Admin Channel ID** | Right-click the channel → Copy Channel ID |
| **Server Status Channel ID** | A dedicated channel for the live status embed |
| **Player Stats Channel ID** | A dedicated channel for the stats embed + dropdowns |
| **Chat Channel ID** *(optional)* | Separate channel for in-game chat relay. If omitted, chat goes to the admin channel |
| **Admin User IDs** *(optional)* | Right-click user → Copy User ID. Comma-separated list of admin Discord user IDs to auto-join to daily threads |

## 3. Get RCON Details

1. Log in to your server hosting panel
2. Ensure **RCON** is enabled
3. Note the **RCON Password**
4. Copy the RCON **IP:Port** (on Bisect Hosting, this is the third address on the Network tab)

## 4. Get SFTP Details (for logs + save parsing)

SFTP access is needed for:
- Activity log parsing (deaths, damage, builds, raids)
- Playtime tracking (connect/disconnect events)
- Save file parsing (kill stats, vitals, inventory, clans)
- PvP scheduler (toggling PvP in GameServerSettings.ini)

Get SFTP credentials from your hosting panel. On Bisect Hosting, use the SFTP tab for host, port, username, and password.

> **You only need the credentials** — the bot auto-discovers all file paths (log, save, settings) on first run via SFTP. Discovered paths are saved back to your `.env` automatically.

## 5. Configure the Bot

```bash
cp .env.example .env
```

Edit `.env` and fill in your values. At minimum you need:

```env
DISCORD_TOKEN=your_bot_token
DISCORD_CLIENT_ID=your_client_id
DISCORD_GUILD_ID=your_guild_id
ADMIN_CHANNEL_ID=your_admin_channel_id
RCON_HOST=your_server_ip
RCON_PORT=27015
RCON_PASSWORD=your_rcon_password
```

### Optional Settings

#### Timezone

Controls daily thread boundaries, summaries, and all displayed times across the bot.

| Setting | Default | Description |
|---------|---------|-------------|
| `BOT_TIMEZONE` | `UTC` | IANA timezone (e.g. `America/New_York`, `Europe/Tallinn`). Falls back to `PVP_TIMEZONE` if set. See [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). |

#### Feature Toggles — Major Modules

All major features are **enabled by default**. Set any to `false` to completely disable that module at startup.

The bot checks dependencies at startup — if a required config value is missing, the module is automatically **skipped** (shown as 🟡 in the online embed). Disabled modules show as ⚫. No module will crash because another is off.

**Core modules** (no dependencies beyond RCON):

| Setting | Default | Dependencies |
|---------|---------|-------------|
| `ENABLE_STATUS_CHANNELS` | `true` | None — works with just RCON |
| `ENABLE_SERVER_STATUS` | `true` | Requires `SERVER_STATUS_CHANNEL_ID` |
| `ENABLE_CHAT_RELAY` | `true` | Requires `ADMIN_CHANNEL_ID` |
| `ENABLE_AUTO_MESSAGES` | `true` | None — sub-features controlled separately |
| `ENABLE_PLAYTIME` | `true` | Always active internally; other modules auto-init if needed |

**FTP-dependent modules** (require `FTP_HOST` + `FTP_USER` + `FTP_PASSWORD`):

| Setting | Default | Dependencies |
|---------|---------|-------------|
| `ENABLE_LOG_WATCHER` | `true` | FTP credentials + `LOG_CHANNEL_ID` |
| `ENABLE_PLAYER_STATS` | `true` | FTP credentials + `PLAYER_STATS_CHANNEL_ID`. Enhanced when Log Watcher is active (adds kill/survival feed) |
| `ENABLE_PVP_SCHEDULER` | `false` | FTP credentials + `PVP_START_TIME` + `PVP_END_TIME`. Enhanced when Log Watcher is active |

> **Tip:** `ADMIN_CHANNEL_ID` is where Bot Online/Offline embeds are posted on startup/shutdown. It's recommended even if you disable Chat Relay and Log Watcher.

#### Feature Toggles — Auto-Message Sub-Features

Only apply when `ENABLE_AUTO_MESSAGES=true`.

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_AUTO_MSG_LINK` | `true` | Periodic Discord link broadcast |
| `ENABLE_AUTO_MSG_PROMO` | `true` | Periodic promo message broadcast |
| `ENABLE_AUTO_MSG_WELCOME` | `true` | Welcome messages on player join |

#### Thread Toggles

Control whether chat and activity log events use daily threads or post directly to the channel.

| Setting | Default | Description |
|---------|---------|-------------|
| `USE_CHAT_THREADS` | `true` | Chat relay messages go to daily threads (`💬 Chat Log — 19 Feb 2026`). Set `false` to post directly in the chat/admin channel. |
| `USE_ACTIVITY_THREADS` | `true` | Activity log events go to daily threads (`Activity Log — 19 Feb 2026`). Set `false` to post directly in the log channel. |

#### Feature Toggles — Kill & Survival Feed

These only work when `ENABLE_LOG_WATCHER` is **active** (not just enabled — it must have started successfully with valid FTP credentials and `LOG_CHANNEL_ID`). If Log Watcher is off, these are auto-skipped (🟡).

| Setting | Default | Description |
|---------|---------|-------------|
| `ENABLE_KILL_FEED` | `true` | Post kill and survival activity deltas to the daily activity thread |
| `ENABLE_PVP_KILL_FEED` | `true` | Post PvP kills to the daily activity thread (damage→death attribution) |
| `PVP_KILL_WINDOW` | `60000` | Milliseconds to attribute a kill after damage (default 60s) |

#### Feature Toggles — Player Stats Sections

Only apply when `ENABLE_PLAYER_STATS=true`. All are **on by default** (except raid stats).

| Setting | Default | Description |
|---------|---------|-------------|
| `SHOW_RAID_STATS` | `false` | Raid stats display (for PVP servers) |
| `SHOW_PVP_KILLS` | `false` | Show "Last 10 PvP Kills" on the server stats overview embed |
| `SHOW_VITALS` | `true` | Vitals bars (health, hunger, thirst, etc.) |
| `SHOW_STATUS_EFFECTS` | `true` | Status effects and body conditions |
| `SHOW_INVENTORY` | `true` | Inventory, equipment, and quick slots |
| `SHOW_RECIPES` | `true` | Unlocked crafting and building recipes |
| `SHOW_LORE` | `true` | Lore entry count |
| `SHOW_CONNECTIONS` | `true` | Connect/disconnect/admin login counts |

#### PvP Scheduler Settings

Only apply when `ENABLE_PVP_SCHEDULER=true`. Both times must be set for the scheduler to activate.

| Setting | Default | Description |
|---------|---------|-------------|
| `PVP_START_TIME` | — | PvP turns ON (HH:MM format, e.g. `22:00`, `18:30`). Also accepts just the hour: `18` |
| `PVP_END_TIME` | — | PvP turns OFF (HH:MM format, e.g. `23:00`, `06:00`). Also accepts just the hour: `22` |
| `PVP_TIMEZONE` | `UTC` | IANA timezone (e.g. `America/New_York`, `Europe/Tallinn`). DST handled automatically. |
| `PVP_RESTART_DELAY` | `10` | Minutes of countdown warnings before server restart |
| `PVP_UPDATE_SERVER_NAME` | `false` | Append PvP schedule to server name during PvP window |
| `FTP_SETTINGS_PATH` | `/HumanitZServer/GameServerSettings.ini` | SFTP path to the server settings ini file |

> See the [Features → PvP Scheduler](Features#pvp-scheduler) page for a detailed explanation and examples.

#### Channel IDs

| Setting | Description |
|---------|-------------|
| `ADMIN_CHANNEL_ID` | Admin channel for chat relay, log events, `!admin` alerts, and Bot Online/Offline notifications. Recommended even if chat relay is disabled. |
| `CHAT_CHANNEL_ID` | Separate channel for in-game chat relay (falls back to admin channel) |
| `SERVER_STATUS_CHANNEL_ID` | Channel for the live server-status embed |
| `PLAYER_STATS_CHANNEL_ID` | Channel for the player-stats embed + dropdowns |
| `LOG_CHANNEL_ID` | Channel for game log events (falls back to admin channel) |
| `DISCORD_INVITE_LINK` | Discord invite link to broadcast in-game |

See `.env.example` for the full list.

### Polling Intervals

All intervals are configurable via `.env` (values in milliseconds).

| System | Env Variable | Default | Description |
|--------|-------------|---------|-------------|
| Chat Relay | `CHAT_POLL_INTERVAL` | 10 s | Polls in-game chat via RCON `fetchchat` |
| Status Cache | `STATUS_CACHE_TTL` | 30 s | Refreshes the cached server info response |
| Server Status Embed | `SERVER_STATUS_INTERVAL` | 30 s | Updates the live server-status text embed |
| Status Voice Channels | `STATUS_CHANNEL_INTERVAL` | 5 min | Renames voice channels (player count) |
| Log Watcher | `LOG_POLL_INTERVAL` | 30 s | Polls game logs via SFTP |
| Save File Parser | `SAVE_POLL_INTERVAL` | 5 min | Downloads and parses the save file via SFTP |
| Auto-Msg: Discord Link | `AUTO_MSG_LINK_INTERVAL` | 30 min | Broadcasts Discord invite link in-game |
| Auto-Msg: Promo | `AUTO_MSG_PROMO_INTERVAL` | 45 min | Broadcasts promo message in-game |
| Auto-Msg: Join Check | `AUTO_MSG_JOIN_CHECK` | 10 s | Checks for new player joins (welcome message) |

> **Note:** Discord rate-limits voice channel renames to ~2 per 10 minutes per channel. Keep `STATUS_CHANNEL_INTERVAL` at 5 minutes or higher.

## 6. Install & Run

Requires **Node.js 18+**.

```bash
npm install
npm start
```

Slash commands are automatically registered on startup — no need to run `deploy-commands.js` separately.

### First-Run Data Import

On first start, the bot imports historical player stats and playtime from your server logs:

1. Set `FIRST_RUN=true` in your `.env` (this is the default in `.env.example`)
2. Start the bot — it will:
   - Connect via SFTP and auto-discover all file paths
   - Download logs and rebuild `player-stats.json` and `playtime.json`
   - Save discovered paths back to your `.env`
   - Automatically set `FIRST_RUN=false` when done
3. No manual steps needed after the first start

You can set `FIRST_RUN=true` again at any time to rebuild/repair your data files from scratch.

> **Bisect Hosting users:** Since Bisect only runs the main file, use the `FIRST_RUN=true` toggle instead of running `setup.js` directly.

## Hosting the Bot

The bot needs to run 24/7 to keep the dashboard, chat relay, and status channels live. You have several options:

### Bisect Hosting (Dedicated Bot Hosting)

[Bisect Hosting](https://www.bisecthosting.com/) offers dedicated Discord bot hosting with Node.js pre-installed — no need to install Node yourself.

1. Order a **Discord Bot** plan from Bisect Hosting (under "Other Game Hosting" → "Discord Bot")
2. In the Bisect panel, go to **Startup** and set:
   - **Docker Image / Node Version**: Select **Node.js 18** or higher (the bot requires 18+)
   - **Main File**: `src/index.js`
   - **Additional Node Arguments**: leave blank
3. Upload the project files via the **File Manager** tab (or use the **Git** tab to clone from your repo)
4. Create your `.env` file in the root directory via the file manager — paste your configuration (see [Section 5](#5-configure-the-bot) above)
5. Install dependencies: click **Console** and the panel will run `npm install` automatically on startup
6. Click **Start** — the bot will install packages and launch

> **Tip:** For RCON/SFTP host, you can often use `localhost` or the internal IP if the game server is on the same Bisect node, which reduces latency.

> **Node.js version:** Bisect's Discord Bot plans come with Node.js pre-installed. You choose the version in the **Startup** tab. Make sure it's set to **v18 or higher** — the bot won't work on older versions.

### Other Options

| Option | Notes |
|--------|-------|
| **VPS** (e.g. Hetzner, DigitalOcean, Contabo) | Full control. Use `pm2` or `systemd` to keep the bot running. |
| **Home PC / local machine** | Free, but the bot goes offline when your PC is off. Fine for testing. |
| **Railway / Render** | PaaS options that can run Node.js apps. May have cold-start issues. |

For any host, ensure the bot can reach your game server's RCON port and SFTP port from the network.

## First-Run Data Import

If your server has been running and you want to import historical data:

```bash
node setup.js
```

This downloads log files via SFTP and builds the data files. See [Setup Utility](Setup-Utility) for details.
