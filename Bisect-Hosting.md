# Bisect Hosting

Complete guide for running the HumanitZ Discord Bot on [Bisect Hosting](https://www.bisecthosting.com/). Bisect offers managed Discord bot hosting with Node.js pre-installed — no terminal access needed.

> **Important:** Bisect has two separate panels — the **game server** panel (where your HumanitZ server runs) and the **Discord bot** panel (where the bot runs). Most credentials come from the _game server_ panel.

---

**Contents**
- [Quick Start](#quick-start)
- [1. Order a Discord Bot Plan](#1-order-a-discord-bot-plan)
- [2. Get RCON Credentials](#2-get-rcon-credentials)
- [3. Get SFTP Credentials](#3-get-sftp-credentials)
- [4. Upload Bot Files](#4-upload-bot-files)
- [5. Create Your .env File](#5-create-your-env-file)
- [6. Start the Bot](#6-start-the-bot)
- [Managing the Bot](#managing-the-bot)
- [Updating the Bot](#updating-the-bot)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

If you've already set up the bot and just need a refresher:

1. Upload files to the bot panel via File Manager or Git
2. Create `.env` from `.env.example` (File Manager → New File)
3. Set **Main File** to `src/index.js` and **Node Version** to 18+ in Startup
4. Set `FIRST_RUN=true` in `.env` and click Start
5. Bot auto-discovers paths, imports data, and is ready to go

---

## 1. Order a Discord Bot Plan

1. Go to [bisecthosting.com](https://www.bisecthosting.com/)
2. Under **Other Game Hosting**, select **Discord Bot**
3. Choose a plan — the cheapest tier is sufficient
4. In the Bisect **bot panel**, go to **Startup** and set:
   - **Docker Image / Node Version**: **Node.js 18** or higher (required)
   - **Main File**: `src/index.js`
   - **Additional Node Arguments**: leave blank

---

## 2. Get RCON Credentials

RCON credentials come from your **game server** panel (not the bot panel).

1. Log in to your **game server** panel on Bisect
2. Go to the **Network** tab
3. You'll see up to three addresses — the **third address** is your RCON connection
4. The IP part (before the colon) goes in `RCON_HOST`, the port (after the colon) goes in `RCON_PORT`
5. Find the RCON password under the **Startup** tab → **RCON Password** field

```env
RCON_HOST=66.248.194.203       # IP from the third Network address
RCON_PORT=14541                # Port from the third Network address
RCON_PASSWORD=your_password    # From Startup tab
```

> **These are your _game server_ panel credentials, not your Bisect account login.**

---

## 3. Get SFTP Credentials

SFTP enables advanced features — activity logs, player stats, save file parsing, and PvP scheduling. It's optional but recommended.

1. Go to your **game server** panel (not the bot panel)
2. Click the **Files** tab
3. Click the **SFTP** button (top of the file manager) — a popup shows your credentials

| Popup field | `.env` key | Example |
|-------------|-----------|----------|
| Server Address | `FTP_HOST` | `gamesXXX.bisecthosting.com` |
| Port | `FTP_PORT` | `2022` |
| Username | `FTP_USER` | `yourusername.xxxxxxxx` |
| Password | `FTP_PASSWORD` | (your SFTP password) |

> **Common mistake #1:** SFTP credentials come from the **game server** panel, not the Discord bot panel. They are different logins.

> **Common mistake #2:** Bisect SFTP uses port `2022`, not the standard `22`. Double-check this.

> **File paths are auto-discovered** — you don't need to set `FTP_LOG_PATH`, `FTP_SAVE_PATH`, etc. The bot finds them automatically on first run.

---

## 4. Upload Bot Files

### Option A — Git (recommended)

1. In the Bisect bot panel, go to the **Git** tab
2. Enter the repository URL: `https://github.com/QS-Zuq/humanitzbot.git`
3. Click Clone — all files are downloaded automatically
4. Future updates: just pull from the Git tab

### Option B — File Manager

1. Download the bot files from GitHub (Code → Download ZIP)
2. In the Bisect bot panel, go to the **File Manager** tab
3. Upload the extracted files

---

## 5. Create Your .env File

Bisect doesn't have a terminal, so you can't run `cp .env.example .env`. Instead:

1. In the File Manager, open `.env.example` and **select all → copy** the contents
2. Click **New File** and name it `.env`
3. Paste the contents and fill in your values

### Minimum required settings

```env
DISCORD_TOKEN=your_bot_token
DISCORD_CLIENT_ID=your_client_id
DISCORD_GUILD_ID=your_guild_id
ADMIN_CHANNEL_ID=your_admin_channel_id
RCON_HOST=your_server_ip
RCON_PORT=14541
RCON_PASSWORD=your_rcon_password
```

### Add SFTP for full features

```env
FTP_HOST=gamesXXX.bisecthosting.com
FTP_PORT=2022
FTP_USER=yourusername.xxxxxxxx
FTP_PASSWORD=your_sftp_password
```

### Add channel IDs for specific features

```env
SERVER_STATUS_CHANNEL_ID=...   # Live server status embed
PLAYER_STATS_CHANNEL_ID=...   # Player/clan stats + dropdowns
LOG_CHANNEL_ID=...             # Activity log events
CHAT_CHANNEL_ID=...            # In-game chat relay (optional)
```

> See [Configuration](Configuration) for the full list of every setting.

---

## 6. Start the Bot

1. Set `FIRST_RUN=true` in your `.env` (this is the default in `.env.example`)
2. Click **Start** in the Bisect panel

On first start, the bot will:
- Run `npm install` automatically
- Auto-discover all SFTP file paths
- Download logs and rebuild data files
- Save discovered paths back to `.env`
- Set `FIRST_RUN=false` when done
- Start all modules

No manual steps needed — just start and wait.

> **Re-import anytime:** Set `FIRST_RUN=true` again to rebuild data from scratch.

---

## Managing the Bot

### Viewing logs

Click the **Console** tab in the Bisect panel. All bot output appears here in real-time. Look for:
- `[BOT] Logged in as ...` — bot started successfully
- `[RCON] Connected` — RCON connection established
- Module status lines showing 🟢 Active, ⚫ Disabled, or 🟡 Skipped

### Restarting

Use the **Restart** button in the panel. The bot handles restarts gracefully — it saves all data and posts a Bot Offline embed before shutting down.

### Stopping

Use the **Stop** button. All data files are automatically saved.

---

## Updating the Bot

1. **Stop** the bot
2. Pull latest code:
   - **Git:** Go to the Git tab and pull
   - **File Manager:** Upload new files (your `.env` is preserved)
3. Compare `.env.example` with your `.env` — new settings get sensible defaults, but some new features may need new keys
4. Click **Start**

> **Data files are preserved** — `data/player-stats.json`, `data/playtime.json`, etc. are never overwritten by updates.

---

## Troubleshooting

### SFTP connection refused

| Symptom | Fix |
|---------|-----|
| `SFTP connection refused` in console | SFTP creds come from the **game server** panel (Files → SFTP button), not the bot panel. Port is `2022`, not `22`. |
| `SFTP authentication failed` | Double-check `FTP_USER` and `FTP_PASSWORD`. The username format is `yourusername.xxxxxxxx` (with a dot). |
| Module shows 🟡 Skipped (FTP not set) | Set `FTP_HOST`, `FTP_PORT`, `FTP_USER`, and `FTP_PASSWORD` in `.env`. |

### Can't create .env file

Use File Manager → **New File** → name it `.env`. You can't use terminal commands like `cp` on Bisect.

### "node: command not found" / wrong Node version

Go to **Startup** in the Bisect panel and change the **Docker Image / Node Version** to **Node.js 18+**. The bot requires v18 or higher.

### FIRST_RUN keeps re-running

Check that `.env` is writable. Go to the console and look for errors writing to `.env`. If needed, manually set `FIRST_RUN=false`.

### Bot starts but modules are skipped

Check the **Bot Online** embed or console output. Each module shows its status:
- 🟢 **Active** — working
- ⚫ **Disabled** — you set `ENABLE_*=false`
- 🟡 **Skipped** — missing config (the specific reason is shown)

Common causes: missing channel IDs, SFTP not configured, or RCON credentials wrong.

### "Unknown interaction" on slash commands

Slash commands register automatically on startup. If they appear stale, restart the bot. Discord may cache old commands for up to 1 hour.

### 0 events parsed / no log data

If you see `2,026` instead of `2026` in timestamps, this is a known HumanitZ bug. Update to the latest bot version (`git pull`) and set `FIRST_RUN=true` to re-import.

### Need more help?

See the full [Troubleshooting](Troubleshooting) page, or join the [Discord server](https://discord.gg/Dp2M2CaQhj) for support.
