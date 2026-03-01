# Remote / Bisect Setup

Your game server is hosted by a provider and the bot runs on a separate machine (VPS, home PC, etc.). You connect to the game server over the network.

## Prerequisites

- A machine to run the bot (VPS recommended, or any always-on computer)
- Node.js 18+ installed
- Git installed
- Your game server's RCON credentials (host, port, password)
- SFTP credentials from your hosting provider

## Install

On the machine where the bot will run:

```bash
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
npm install
```

> **Node.js required.** Download from [nodejs.org](https://nodejs.org/) if you don't have it. Verify with `node --version`.

## Get Your Credentials

### RCON

Your hosting provider should give you:
- **RCON Host** — the server IP address
- **RCON Port** — usually 8888 (check your host's control panel)
- **RCON Password** — set in GameServerSettings.ini or your host's config

### SFTP

Most hosting providers offer SFTP access. You need:
- **SFTP Host** — usually the same IP as your game server
- **SFTP Port** — commonly 2022, 8821, or 22 (varies by host)
- **SFTP Username** — from your host's panel
- **SFTP Password** — from your host's panel

If your host is Bisect Hosting, see **[Bisect Hosting](Bisect-Hosting)** for where to find these.

## Configure

Open `.env` in a text editor:

<details>
<summary>Linux / macOS</summary>

```bash
nano .env
```
</details>

<details>
<summary>Windows (Command Prompt)</summary>

```cmd
notepad .env
```
</details>

<details>
<summary>Windows (PowerShell)</summary>

```powershell
notepad .env
# or, if you have VS Code:
code .env
```
</details>

```env
# Discord (required)
DISCORD_TOKEN=your_bot_token
DISCORD_CLIENT_ID=your_client_id
DISCORD_GUILD_ID=your_guild_id

# RCON (remote server)
RCON_HOST=your.server.ip
RCON_PORT=8888
RCON_PASSWORD=your_rcon_password

# SFTP (remote server)
FTP_HOST=your.server.ip
FTP_PORT=2022
FTP_USER=your_sftp_user
FTP_PASSWORD=your_sftp_password

# Panel channel (required)
PANEL_CHANNEL_ID=your_panel_channel_id
```

You do **not** need to set any `FTP_*_PATH` values. The bot auto-discovers file paths on first run.

## First Run

```bash
npm start
```

### Option A: Setup Wizard (recommended)

If this is your first time, the bot starts in setup wizard mode. In your Discord panel channel, you'll see an interactive guide:

1. **Hosting profile** — Choose "Remote / Bisect"
2. **RCON** — Enter host, port, password. The bot tests the connection.
3. **SFTP** — Enter host, port, user, password. The bot tests the connection and auto-discovers all 6 game files.
4. **Channels** — Enter channel IDs for status, stats, activity, chat.
5. **Apply** — The bot writes everything to `.env` and restarts.

### Option B: Manual

If you already configured `.env`, the bot connects directly. Run the setup utility to import existing data:

```bash
npm run setup
```

This downloads logs via SFTP, discovers file paths, and populates the database.

## Performance Notes

- SFTP polling over the network is slightly slower than localhost. The default poll intervals are tuned for this:
  - Save file: every 5 minutes (300s) — the save file is ~60MB
  - Logs: every 30 seconds
  - Chat: every 10 seconds
- The **Save Agent** can dramatically reduce bandwidth. It parses the save file on the game server and the bot downloads only a ~200–500KB cache instead of the full 60MB save. See [Save Agent](Save-Agent).
- If you're experiencing high latency, increase poll intervals in `.env`.

## Web Panel

Works identically to the VPS setup. Add to `.env`:

```env
WEB_MAP_PORT=3000
DISCORD_OAUTH_SECRET=your_oauth_secret
WEB_MAP_CALLBACK_URL=http://your-bot-ip:3000/auth/callback
```

The web panel runs on the bot's machine, not the game server. Use the bot machine's IP or domain in the callback URL.

See [Web Panel](Web-Panel) for full documentation.

## Keeping the Bot Running

If you're running on a VPS or headless server, see **[VPS Setup — Run as a Service](Setup-VPS#run-as-a-service)** for systemd and pm2 instructions.

<details>
<summary>Windows</summary>

Use pm2 (cross-platform) or run as a Windows service:

```cmd
npm install -g pm2
pm2 start src/index.js --name humanitzbot
pm2 save
```

Alternatively, use [NSSM](https://nssm.cc/) to wrap `node src/index.js` as a Windows service.
</details>

<details>
<summary>macOS</summary>

Use pm2 or create a launchd plist:

```bash
npm install -g pm2
pm2 start src/index.js --name humanitzbot
pm2 save
pm2 startup
```
</details>

## Next Steps

- [Configuration](Configuration) — full `.env` reference
- [Features](Features) — what each module does
- [Save Agent](Save-Agent) — reduce SFTP bandwidth
- [Bisect Hosting](Bisect-Hosting) — Bisect-specific details
