# BisectHosting

Platform-specific setup details for BisectHosting customers. This page supplements the main setup guides.

<p align="center">
  <a href="https://www.bisecthosting.com/zuq?r=githubbisect">
    <img src="https://www.bisecthosting.com/partners/custom-banners/3ad6b933-dc50-4c3c-aaa2-858dc43b73ed.webp" alt="BisectHosting Partner Banner" />
  </a>
</p>

> **Recommended:** For the best experience, run your game server, bot, and web panel from a single [BisectHosting VPS](https://www.bisecthosting.com/clients/aff.php?aff=7202&pid=584). Recommended specs: **16GB RAM, 160GB NVMe, 6 vCores @ 3.8GHz+** (16TB bandwidth). This gives you localhost RCON, full SFTP access, and the lowest latency. Follow the **[VPS Setup](Setup-VPS)** guide.

If your game server is on BisectHosting's game server hosting (not VPS), follow the **[Remote Setup](Setup-Remote)** guide and use the credentials below.

---

**Contents**
- [Products Relevant to the Bot](#products-relevant-to-the-bot)
- [Finding Your Credentials](#finding-your-credentials)
- [Bot Hosting Setup](#bot-hosting-setup)
- [Setup Wizard](#setup-wizard)
- [Web Panel on Bot Hosting](#web-panel-on-bot-hosting)
- [Web Hosting (Optional Domain Redirect)](#web-hosting-optional-domain-redirect)
- [Pterodactyl Panel API](#pterodactyl-panel-api)
- [Save File Polling](#save-file-polling)
- [Interactive Console](#interactive-console)
- [Troubleshooting](#troubleshooting)

---

## Products Relevant to the Bot

Three BisectHosting products are relevant to running the bot. You need the **game server** at minimum. Bot hosting and web hosting are optional — you can run the bot anywhere with network access to the game server.

| Product | What It Runs | Required? | Panel |
|---------|-------------|-----------|-------|
| **Game Server** | HumanitZ dedicated server | ✅ Yes | `games.bisecthosting.com` (Pterodactyl) |
| **Bot Hosting** | Node.js — Discord bot + web panel | Optional (can run anywhere) | `games.bisecthosting.com` (same panel, separate server) |
| **Web Hosting** | Static redirect page (cPanel) | Optional | `webserver.bisecthosting.com:2083` (cPanel, separate system) |

- The **game server** is where players connect to play HumanitZ. The bot connects to it via RCON and SFTP.
- **Bot hosting** runs Node.js. If you host the bot here, it's a separate server on the same BisectHosting panel as your game server. The web panel also runs here.
- **Web hosting** (cPanel) can provide a custom domain for the web panel. Since cPanel can't run Node.js, it serves a redirect page that forwards visitors to the bot server. Entirely optional — users can access the web panel directly by IP:port.

> **Note:** The game server and bot hosting are separate servers on the same panel (`games.bisecthosting.com`). RCON and SFTP credentials come from the _game server_, not the bot server.

---

## Finding Your Credentials

### RCON

1. Log into the BisectHosting Game Panel (`games.bisecthosting.com`)
2. Go to your HumanitZ server
3. Navigate to the **Startup** tab — RCON settings are listed as startup variables
4. Look for:
   - **Server IP** — shown on the server overview page (your RCON host)
   - **RCON Port** — your **connection port + 2**. For example, if your game connection port is 1005, the RCON port is 1007.
   - **RCON Password** — pull this from the **Startup** tab. Don't copy it from `GameServerSettings.ini` — the config file may not have the correct value until the server has been run at least once.

### SFTP

1. In the Game Panel, go to the **Files** tab
2. Click the **SFTP** button (top-right of the file manager)
3. You'll see:
   - **SFTP Host** — usually `sftp://your.server.ip` (use just the IP/hostname)
   - **SFTP Port** — commonly 2022 or 8821 (shown in the connection details)
   - **SFTP Username** — displayed on the SFTP page
   - **SFTP Password** — your BisectHosting panel account password

You can also click **Launch SFTP** to open your default SFTP client directly with the credentials pre-filled.

For a full walkthrough with screenshots, see [BisectHosting's SFTP setup guide](https://help.bisecthosting.com/hc/en-us/articles/40088934812955).

### File Paths

You don't need to configure file paths manually. The bot's setup wizard and `npm run setup` both auto-discover file paths on BisectHosting servers via SFTP.

Common BisectHosting paths (for reference):
```
/HumanitZServer/HMZLog.log
/HumanitZServer/PlayerConnectedLog.txt
/HumanitZServer/PlayerIDMapped.txt
/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav
/HumanitZServer/GameServerSettings.ini
/HumanitZServer/WelcomeMessage.txt
```

---

## Bot Hosting Setup

If you're running the bot on BisectHosting's bot hosting:

1. Buy **Discord Bot** hosting from BisectHosting (under Other Game Hosting)
2. In the bot panel, go to **Startup** and set:
   - **Docker Image / Node Version**: Node.js 18 or higher
   - **Main File**: `src/index.js`
3. Upload the bot code:
   - **Git (recommended):** Git tab → clone `https://github.com/QS-Zuq/humanitzbot.git`
   - **Manual:** Download ZIP from GitHub → upload via File Manager
4. Create `.env` from `.env.example`:
   - BisectHosting doesn't have a terminal, so open `.env.example` in File Manager → select all → copy
   - Create a **New File** named `.env` → paste and fill in your values
5. Minimum `.env` settings to start:
   ```env
   DISCORD_TOKEN=your_bot_token
   DISCORD_CLIENT_ID=your_client_id
   DISCORD_GUILD_ID=your_guild_id
   PANEL_CHANNEL_ID=your_admin_channel_id
   FIRST_RUN=true
   ```
6. Click **Start** — the setup wizard appears in your Discord panel channel

---

## Setup Wizard

The setup wizard is the easiest way to configure the bot on BisectHosting. When you start with `FIRST_RUN=true` and a `PANEL_CHANNEL_ID`, the wizard:

1. Posts an interactive setup embed in your Discord panel channel
2. You select **BisectHosting / Remote** as your hosting profile
3. You paste your BisectHosting panel URL and API key into a modal
4. The wizard auto-detects:
   - RCON host, port, and password (from startup variables)
   - SFTP host, port, and credentials
   - Game file paths (logs, save file, settings, welcome message)
   - Bot server (if the same API key covers both game + bot servers)
   - Available port allocations for the web panel
5. If a second port is found on the bot server, it auto-configures the web panel
6. Everything is saved to `.env` and the bot restarts with full configuration

### Getting Your API Key

1. Go to `games.bisecthosting.com`
2. Click your profile (top right) → **Account** → **API Credentials**
3. Create a new key — this key works for all servers on your account

---

## Web Panel on Bot Hosting

The web panel is an Express.js server that runs inside the bot process. On BisectHosting bot hosting, it needs its own port allocation.

### Getting a Port

Your bot server starts with one port (used by Pterodactyl). The web panel needs a second one.

1. Go to your bot server's **Network** tab
2. If there's only one port, contact BisectHosting support and request a second port allocation
3. The setup wizard detects extra allocations automatically

### Required Settings

```env
WEB_MAP_PORT=25577              # Your second port allocation
WEB_MAP_TRUST_PROXY=1           # Required for Pterodactyl
DISCORD_OAUTH_SECRET=...        # From Discord Developer Portal → OAuth2
WEB_MAP_CALLBACK_URL=http://bot-ip:25577/auth/callback
```

### Why `WEB_MAP_TRUST_PROXY=1`?

Pterodactyl containers sit behind Docker networking and a reverse proxy. Without this setting, Express sees every request as coming from an internal Docker IP, which breaks rate limiting, OAuth redirects, and session security. Setting it to `1` tells Express to trust the `X-Forwarded-For` header from the proxy.

### Discord OAuth Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers) → your application
2. Go to **OAuth2** → **Redirects**
3. Add: `http://<bot-server-ip>:<web-panel-port>/auth/callback`
4. Copy the **Client Secret** → set as `DISCORD_OAUTH_SECRET` in `.env`
5. Set `WEB_MAP_CALLBACK_URL` in `.env` to the same URL

---

## Web Hosting (Optional Domain Redirect)

BisectHosting's web hosting is standard cPanel shared hosting. It **cannot run Node.js**, so the web panel runs on the bot server. The cPanel site acts as a redirect to give you a custom domain.

Skip this if you don't need a custom domain — users can access the web panel directly at `http://<bot-ip>:<port>`.

### Setup

1. Find the redirect files in the bot code: `src/web-map/bisect-bridge/`
2. Edit `index.html` — set `BOT_PANEL_URL` to your bot server's web panel URL:
   ```js
   var BOT_PANEL_URL = 'http://123.456.789.0:25577';
   ```
3. Log in to cPanel at `webserver.bisecthosting.com:2083`
4. Upload `index.html` (and optionally `.htaccess`) to `public_html/`
5. Your domain now redirects visitors to the bot's web panel

> **OAuth note:** `WEB_MAP_CALLBACK_URL` should point to the bot server's direct URL, not the cPanel domain. The redirect happens before OAuth, so Discord OAuth must go directly to the bot server.

---

## Pterodactyl Panel API

BisectHosting uses Pterodactyl for their game panel. Configuring the Panel API enables server power controls (start/stop/restart), backups, resource monitoring, and WebSocket RCON from the bot:

```env
PANEL_SERVER_URL=https://games.bisecthosting.com/server/your-server-id
PANEL_API_KEY=your_panel_api_key
```

The `PANEL_SERVER_URL` is the full URL you see in your browser when viewing your server in the BisectHosting panel. The API key is generated from your BisectHosting panel account settings.

This enables:
- The `/qspanel` slash command (start, stop, restart, backups, console)
- Server power controls in the panel channel
- The Controls tab in the web panel
- Resource monitoring (CPU, RAM, disk) in the server status embed
- **WebSocket RCON** — an alternative to TCP RCON that routes through the Pterodactyl console. Used automatically as a fallback when direct TCP RCON isn't reachable.
- **Save file parsing** — The bot downloads and parses save files directly through the Panel API. **No SFTP required.** This gives you full player stats, world data, inventory tracking, timeline snapshots, and the activity log — all from the Panel API alone.

---

## Save File Polling

With RCON and the Panel API configured, the bot's **Save Service** uses the fastest available method automatically:

### Native Cache Mode (recommended)

BisectHosting's game panel supports the `createHZSocket` command. When sent via the Pterodactyl console, BisectHosting's wrapper tells the game server to write a pre-parsed `humanitz-cache.json` file (~4MB) directly. The bot:

1. Sends `createHZSocket` via RCON
2. Waits briefly for the server to write the cache (default 3 seconds)
3. Downloads `humanitz-cache.json` via the Panel API (~4MB, typically under 1 second)
4. Syncs the pre-parsed data into the database

This is **near-realtime** — the entire poll cycle completes in a few seconds. No SFTP, no SSH, no extra scripts. The default settings (`AGENT_MODE=auto`, `AGENT_TRIGGER=auto`) detect RCON and use this path automatically.

### Direct Mode (fallback)

If RCON isn't available, the bot falls back to downloading the full save file (~60MB) via the Panel API. It checks the file's modification time before each download and skips unchanged files. Most polls are a single lightweight API call; only actual changes trigger a full download.

If you also have SFTP configured, SFTP is preferred for save file downloads. The Panel API is the fallback.

See [Save Agent](Save-Agent) for full details on all polling modes.

---

## Interactive Console

The bot has a stdin console mode that reads commands from standard input and writes to standard output. On BisectHosting, the Pterodactyl web console forwards input/output to the bot process, so you can type bot commands directly in the panel console:

```env
ENABLE_STDIN_CONSOLE=true
```

This gives you access to RCON commands, bot diagnostics, player lists, and server info through the BisectHosting panel's console tab — no SSH required.

---

## Managing the Bot

### Viewing Logs

Click the **Console** tab in the BisectHosting panel. All bot output appears in real-time. Look for:
- `[BOT] Logged in as ...` — bot started successfully
- `[RCON] Connected` — RCON connection established
- Module status lines showing 🟢 Active, ⚫ Disabled, or 🟡 Skipped

### Restarting

Use the **Restart** button in the panel. The bot saves all data and posts a Bot Offline embed before shutting down.

### Updating

1. **Stop** the bot
2. Pull latest code (Git tab → Pull, or upload new files via File Manager)
3. Compare `.env.example` with your `.env` — new features may add new settings
4. Click **Start**

Data is preserved — the SQLite database and data files are never overwritten by updates.

---

## Troubleshooting

### SFTP connection refused
BisectHosting SFTP port varies by plan — commonly 2022 or 8821, not the default 22. Check the SFTP connection details in the Files tab. Make sure `FTP_PORT` in `.env` matches what Bisect shows.

### RCON connection timeout
Check that RCON is enabled in your server settings (`RCONEnabled=true`). Some BisectHosting plans require you to enable it manually in GameServerSettings.ini via the file manager. Verify the RCON port matches your **connection port + 2** (e.g., connection port 1005 → RCON port 1007). Also confirm the RCON password matches the value shown on the **Startup** tab — the value in GameServerSettings.ini may be incorrect until the server has been started at least once.

### Web panel not accessible

| Symptom | Fix |
|---------|-----|
| Connection refused on web panel port | Check that `WEB_MAP_PORT` matches a port allocation on your **bot server** (Network tab). |
| OAuth redirects fail | Set `WEB_MAP_TRUST_PROXY=1` in `.env`. |
| "Redirect URI mismatch" from Discord | `WEB_MAP_CALLBACK_URL` must exactly match a redirect URI in your Discord app's OAuth2 settings. |
| Only one port on bot server | Contact BisectHosting support to request an additional port allocation. |

### File paths not found
If auto-discovery fails, open the file manager in Bisect's panel (Files tab) and browse to find the actual file locations. Different BisectHosting plans may mount files at different paths. Set `FTP_BASE_PATH` if files are under a non-standard root.

### Save file downloads seem slow
The save file is ~60MB. The bot checks modification time before downloading, so unchanged files are skipped. If downloads feel slow, check your network connection between the bot and BisectHosting's servers. Consider increasing `SAVE_POLL_INTERVAL` (default 300000ms / 5 minutes) if bandwidth is limited.

### Can't create .env file
Use File Manager → **New File** → name it `.env`. You can't use terminal commands like `cp` on BisectHosting bot hosting.

### Bot starts but modules are skipped
Check the **Bot Online** embed or console output. Each module shows its status:
- 🟢 **Active** — working
- ⚫ **Disabled** — `ENABLE_*=false`
- 🟡 **Skipped** — missing config (reason shown)

Common causes: missing channel IDs, SFTP not configured, or RCON credentials wrong.
