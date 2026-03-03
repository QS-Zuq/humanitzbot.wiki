# VPS / Self-Hosted Setup

Your game server and bot run on the same machine. This is the recommended setup.

> **Recommended VPS specs:** 6 vCores (3.8GHz+), 16GB RAM, 160GB NVMe, 16TB bandwidth. [Bisect Hosting VPS](https://www.bisecthosting.com/clients/cart.php?a=add&pid=584&billingcycle=monthly&currency=1&language=english) offers this tier.

## Prerequisites

- A VPS or dedicated server running Linux (Ubuntu 22.04+, Debian 12+, or similar)
- HumanitZ dedicated server installed and running
- RCON enabled in `GameServerSettings.ini` (`RCONEnabled=true`, `RCONPort=8888`)
- Node.js 18+ installed (`node --version` to check)
- Git installed

<details>
<summary>Installing Node.js on Debian / Proxmox / Ubuntu</summary>

Most distros ship an outdated Node.js. Use the NodeSource repository to get Node.js 22:

```bash
# Install prerequisites
sudo apt update && sudo apt install -y curl git

# Add NodeSource repo and install Node.js 22
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node --version   # should show v22.x.x
npm --version    # should show 10.x.x
```

**Proxmox LXC containers:** If running the bot in a Proxmox LXC container, use a Debian 12 (Bookworm) template. The above NodeSource method works identically inside LXC. Make sure the container has outbound internet access for `npm install` and Discord API.

If `curl` isn't available, install it first with `apt install curl`.
</details>

## Install

```bash
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
npm install
```

## First Run

There are two ways to configure the bot: the **setup wizard** (recommended) or **manual editing**.

### Option A: Setup Wizard (recommended)

The wizard handles RCON, SFTP, and channel assignment through an interactive Discord panel. You just need to give it enough to log in.

**Step 1 — Generate the `.env` file:**

```bash
npm start
```

The bot creates `.env` from `.env.example` and exits immediately with this message:

```
══════════════════════════════════════════════════════════
  .env file created from template.
  Open .env and set your Discord credentials...
══════════════════════════════════════════════════════════
```

This is expected. The bot exits so you can edit the file.

**Step 2 — Set your Discord credentials:**

Open `.env` in a text editor:

```bash
nano .env
```

Set only these four values (see [Setup Guide — Create a Discord Bot](Setup-Guide#create-a-discord-bot) for where to find each one):

```env
# Bot token — Developer Portal → your app → Bot → Reset Token
DISCORD_TOKEN=paste_your_bot_token_here

# Application ID — Developer Portal → your app → General Information → Application ID
DISCORD_CLIENT_ID=paste_your_application_id_here

# Server ID — right-click your server name in Discord → Copy Server ID
DISCORD_GUILD_ID=paste_your_server_id_here

# Panel channel ID — right-click the channel → Copy Channel ID
PANEL_CHANNEL_ID=paste_your_channel_id_here
```

Save and close. Leave everything else as-is — the wizard will handle RCON, SFTP, channels, and file paths.

**Step 3 — Start the bot:**

```bash
npm start
```

The bot logs into Discord and detects that RCON is not configured. It launches the **setup wizard** as an interactive embed in your panel channel:

1. **Hosting profile** — Choose "VPS / Self-hosted". The wizard pre-fills RCON and SFTP with localhost defaults.
2. **RCON** — Pre-filled as `127.0.0.1:8888`. Enter your RCON password. The bot tests the connection live.
3. **SFTP** — Pre-filled as `127.0.0.1:22`. Enter your username and password. The bot connects, searches for game files, and auto-discovers all paths.
4. **Channels** — Enter channel IDs for server status, player stats, activity log, and chat relay (all optional).
5. **Apply** — The bot writes all settings to `.env` and restarts with the full configuration.

After the wizard completes, everything is configured. The bot restarts, imports server data, and starts posting to your channels.

---

### Option B: Manual Configuration

If you prefer to set everything in `.env` yourself, run `npm start` once to generate the file (it exits after creating it), then fill in all values:

```bash
nano .env
```

```env
# Bot token — Developer Portal → your app → Bot → Reset Token
DISCORD_TOKEN=paste_your_bot_token_here

# Application ID — Developer Portal → your app → General Information → Application ID
DISCORD_CLIENT_ID=paste_your_application_id_here

# Server ID — right-click your server name in Discord → Copy Server ID
DISCORD_GUILD_ID=paste_your_server_id_here

# RCON (localhost since same machine)
RCON_HOST=127.0.0.1
RCON_PORT=8888
RCON_PASSWORD=your_rcon_password

# SFTP (localhost)
FTP_HOST=127.0.0.1
FTP_PORT=22
FTP_USER=your_linux_user
FTP_PASSWORD=your_linux_password

# Panel channel ID — right-click the channel → Copy Channel ID
PANEL_CHANNEL_ID=paste_your_channel_id_here
```

For SSH key authentication instead of password:
```env
FTP_PRIVATE_KEY_PATH=/home/youruser/.ssh/id_rsa
```

Save and close. See [Configuration](Configuration) for the full reference of every setting.

Then start the bot:

```bash
npm start
```

If all credentials are valid, the bot connects and starts immediately. SFTP file paths are auto-discovered on first connection — you don't need to set them manually.

### Setup Utility (optional)

To import existing historical data (past player stats, playtime, activity):

```bash
npm run setup
```

This downloads logs from the game server via SFTP, parses them, and populates the database with historical data. It also auto-discovers file paths if they aren't set in `.env`.

Other setup modes:
```bash
npm run setup:find      # Just discover file paths, don't import
npm run setup:validate  # Compare server data against local data
npm run setup:local     # Re-import from already-downloaded files in data/
```

## Run as a Service

To keep the bot running after you close your terminal:

### systemd (recommended)

Create `/etc/systemd/system/humanitzbot.service`:

```ini
[Unit]
Description=HumanitZ Discord Bot
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/path/to/humanitzbot
ExecStart=/usr/bin/node src/index.js
Restart=on-failure
RestartSec=10
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable humanitzbot
sudo systemctl start humanitzbot
```

Check status:
```bash
sudo systemctl status humanitzbot
sudo journalctl -u humanitzbot -f    # live logs
```

### pm2

```bash
npm install -g pm2
pm2 start src/index.js --name humanitzbot
pm2 save
pm2 startup    # auto-start on boot
```

## Web Panel

To enable the web panel, add to `.env`:

```env
WEB_MAP_PORT=3000
DISCORD_OAUTH_SECRET=your_oauth_secret
WEB_MAP_CALLBACK_URL=http://your-server-ip:3000/auth/callback
```

Get your OAuth secret from the [Discord Developer Portal](https://discord.com/developers/applications) → your app → OAuth2 → Client Secret.

Add `http://your-server-ip:3000/auth/callback` as a redirect URI in the Developer Portal under OAuth2 → Redirects.

For production with a domain, use HTTPS through a reverse proxy (nginx, Caddy):

```env
WEB_MAP_CALLBACK_URL=https://panel.yourdomain.com/auth/callback
```

See [Web Panel](Web-Panel) for full documentation.

## Docker Game Server

If your game server runs in Docker (e.g., LinuxGSM container), configure RCON to connect to the container's exposed port and set the Docker container name for restart commands:

```env
DOCKER_CONTAINER=hzserver
```

The server scheduler uses `docker exec -u linuxgsm <container> /app/hzserver restart` for graceful restarts via LinuxGSM inside the container.

## Firewall

If you're using UFW or iptables, make sure these ports are open:

| Port | Protocol | Purpose |
|---|---|---|
| 7777 | UDP | Game server |
| 27015 | UDP | Steam query |
| 8888 | TCP | RCON (keep localhost-only if bot is on same machine) |
| 3000 | TCP | Web panel (or whatever `WEB_MAP_PORT` you set) |

For RCON on localhost only:
```bash
# Do NOT open 8888 to the internet if bot is on the same machine
sudo ufw allow from 127.0.0.1 to any port 8888 proto tcp
```

## Next Steps

- [Configuration](Configuration) — full `.env` reference
- [Features](Features) — what each module does
- [Web Panel](Web-Panel) — web panel setup and usage
- [Commands](Commands) — slash commands and RCON reference
