# Setup Guide

Step-by-step instructions to get the bot running. For hosting options see the [Hosting Guide](Hosting). For all `.env` options see [Configuration](Configuration).

---

**Contents**
- [1. Create a Discord Bot](#1-create-a-discord-bot)
- [2. Get Your Discord IDs](#2-get-your-discord-ids)
- [3. Get RCON Details](#3-get-rcon-details)
- [4. Get SFTP Details](#4-get-sftp-details)
- [5. Configure the Bot](#5-configure-the-bot)
- [6. Install & First Run](#6-install--first-run)
- [Next Steps](#next-steps)

---

## 1. Create a Discord Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** and give it a name
3. Go to the **Bot** tab and click **Reset Token** — copy the token
4. Under **Privileged Gateway Intents**, enable **Message Content Intent**
5. Go to **OAuth2 → URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Permissions: `View Channels`, `Send Messages`, `Send Messages in Threads`, `Embed Links`, `Read Message History`, `Add Reactions`, `Manage Channels`, `Manage Messages`, `Manage Threads`, `Connect`, `Create Public Threads`, `Mention Everyone`
6. Copy the generated URL and open it in your browser to invite the bot to your server

> **Tip:** See the [Troubleshooting § Permission Checklist](Troubleshooting#permission-checklist) for what each permission is used for.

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
| **Log Channel ID** *(optional)* | Separate channel for activity log events. If omitted, events go to the admin channel |
| **Admin User IDs** *(optional)* | Right-click user → Copy User ID. Comma-separated list for auto-joining daily threads |

## 3. Get RCON Details

1. Log in to your **game server** hosting panel
2. Ensure **RCON** is enabled in the server settings
3. Note the **RCON Password**
4. Copy the RCON **IP** and **Port** separately — they go into different `.env` keys

<details><summary><strong>Bisect Hosting</strong></summary>

1. Go to the **Network** tab on your game server panel
2. You'll see up to three addresses — the **third address** is your RCON connection
3. The IP part (before the colon) goes in `RCON_HOST`, the port (after the colon) goes in `RCON_PORT`
4. The RCON password is under the **Startup** tab → **RCON Password** field

> **Important:** These are your *game server* panel credentials, not your Bisect account login.

</details>

<details><summary><strong>Self-hosted / localhost</strong></summary>

If you're running the game server on the same machine as the bot, use `127.0.0.1` as `RCON_HOST`. The default RCON port is `27015` unless you changed it in `GameServerSettings.ini`.

</details>

## 4. Get SFTP Details

SFTP enables the bot's advanced features — activity logs, player stats, save file parsing, and PvP scheduling. **It's optional** — without SFTP the bot still works for chat relay, server status, and commands.

> **You only need four values** (`FTP_HOST`, `FTP_PORT`, `FTP_USER`, `FTP_PASSWORD`) — the bot auto-discovers all file paths on first run.

<details><summary><strong>Bisect Hosting</strong></summary>

1. Go to your **game server** panel (not the Discord bot panel)
2. Click the **Files** tab
3. Click the **SFTP** button (top of the file manager) — a popup shows your credentials

| Popup field | `.env` key | Example |
|-------------|-----------|----------|
| Server Address | `FTP_HOST` | `gamesXXX.bisecthosting.com` |
| Port | `FTP_PORT` | `2022` |
| Username | `FTP_USER` | `yourusername.xxxxxxxx` |
| Password | `FTP_PASSWORD` | (your SFTP password) |

> **Common mistake:** SFTP credentials come from the **game server** panel, not the Discord bot panel. They are different logins.

> **Port:** Bisect SFTP uses port `2022`, not the standard `22`.

</details>

<details><summary><strong>Self-hosted / localhost</strong></summary>

**Option A — Skip SFTP entirely.** Leave `FTP_HOST` blank. FTP-dependent modules are auto-skipped at startup.

**Option B — Use SFTP for full features.** Install an SSH server (e.g. OpenSSH) on the game server machine:

```env
FTP_HOST=127.0.0.1
FTP_PORT=22
FTP_USER=your_os_username
FTP_PASSWORD=your_os_password
```

</details>

<details><summary><strong>Other hosting providers</strong></summary>

Look for "SFTP" or "File Access" in your hosting panel. You need: **Host**, **Port** (usually `22` or `2022`), **Username**, and **Password**.

If your host only provides FTP (not SFTP), the bot cannot connect — it requires SFTP (SSH-based file transfer).

</details>

## 5. Configure the Bot

### Create the .env file

<details><summary><strong>Linux / macOS</strong></summary>

```bash
cp .env.example .env
nano .env   # or vim, VS Code, etc.
```

</details>

<details><summary><strong>Windows</strong></summary>

```cmd
copy .env.example .env
```

Then open `.env` in Notepad or your preferred editor.

</details>

<details><summary><strong>Bisect Hosting / web file manager</strong></summary>

In the file manager, create a new file called `.env` and paste the contents of `.env.example` into it.

</details>

### Minimum required settings

```env
DISCORD_TOKEN=your_bot_token
DISCORD_CLIENT_ID=your_client_id
DISCORD_GUILD_ID=your_guild_id
ADMIN_CHANNEL_ID=your_admin_channel_id
RCON_HOST=your_server_ip
RCON_PORT=27015
RCON_PASSWORD=your_rcon_password
```

### Add SFTP for full features (optional)

```env
FTP_HOST=your_sftp_host
FTP_PORT=2022
FTP_USER=your_sftp_username
FTP_PASSWORD=your_sftp_password
```

> **File paths are auto-discovered** — you don't need to set `FTP_LOG_PATH`, `FTP_SAVE_PATH`, etc. unless auto-discovery fails.

### Add channel IDs for specific features

```env
SERVER_STATUS_CHANNEL_ID=...   # Live server status embed
PLAYER_STATS_CHANNEL_ID=...   # Player/clan stats + dropdowns
LOG_CHANNEL_ID=...             # Activity log events
CHAT_CHANNEL_ID=...            # In-game chat relay (optional, falls back to admin channel)
```

> For the full list of every setting, toggle, and interval, see the **[Configuration](Configuration)** page.

## 6. Install & First Run

### Install Node.js (18+)

Skip this if you're using Bisect Hosting (Node.js is pre-installed).

| Platform | Install |
|----------|---------|
| **Windows** | Download the **LTS** installer from [nodejs.org](https://nodejs.org/) and run it |
| **macOS** | `brew install node@22` or download from [nodejs.org](https://nodejs.org/) |
| **Linux (Ubuntu/Debian)** | `curl -fsSL https://deb.nodesource.com/setup_22.x \| sudo -E bash -` then `sudo apt-get install -y nodejs` |

Verify with: `node --version` (must be 18+)

### Install and start

```bash
npm install
npm start
```

Slash commands register **automatically** on startup — no manual step needed.

### Import historical data (first run)

If your server has existing players and you want to import their stats:

1. Set `FIRST_RUN=true` in your `.env` (this is the default in `.env.example`)
2. Start the bot — it will auto-discover SFTP paths, download logs, rebuild data files, and set `FIRST_RUN=false` when done
3. No manual steps after — just restart normally

> **Bisect Hosting:** You can't run terminal commands on Bisect. Just set `FIRST_RUN=true` in `.env` and click Start — the bot handles everything.

> **Re-import anytime:** Set `FIRST_RUN=true` again to rebuild data from scratch. See [Setup Utility](Setup-Utility) for advanced options (`--find`, `--validate`, `--local`).

---

## Next Steps

| What | Page |
|------|------|
| Set up 24/7 hosting | **[Hosting Guide](Hosting)** — Bisect, Linux VPS, Windows, macOS, Docker |
| Configure all features | **[Configuration](Configuration)** — Every `.env` setting, toggle, and interval |
| Learn what each module does | **[Features](Features)** — Detailed feature breakdown |
| See available commands | **[Commands](Commands)** — Slash commands + RCON reference |
| Fix issues | **[Troubleshooting](Troubleshooting)** — Common problems and solutions |
