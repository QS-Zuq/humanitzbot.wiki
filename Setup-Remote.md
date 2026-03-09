# Remote / Bisect Setup

Your game server is hosted by a provider and the bot runs on a separate machine (VPS, home PC, etc.). You connect to the game server over the network.

## Prerequisites

- A machine to run the bot (VPS recommended, or any always-on computer)
- Node.js 18+ installed
- Git installed
- Your game server's RCON credentials (host, port, password)
- SFTP credentials from your hosting provider

<details>
<summary>Installing Node.js on Debian / Proxmox / Ubuntu</summary>

Most distros ship an outdated Node.js. Use the NodeSource repository to get Node.js 22:

```bash
sudo apt update && sudo apt install -y curl git
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node --version   # should show v22.x.x
```

**Proxmox LXC containers:** Use a Debian 12 template. Works identically inside LXC.
</details>

<details>
<summary>Windows</summary>

Download the LTS installer from [nodejs.org](https://nodejs.org/). Git from [git-scm.com](https://git-scm.com/). Verify with `node --version` and `git --version` in your terminal.
</details>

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

If your host is bisecthosting, see **[bisecthosting](BisectHosting)** for where to find these.

## Configure

There are two ways to configure the bot: the **setup wizard** (recommended) or **manual editing**.

## First Run

### Option A: Setup Wizard (recommended)

The wizard handles RCON, SFTP, file discovery, and channel assignment through an interactive Discord panel. You just need to give it enough to log in.

**Step 1 — Generate the `.env` file:**

```bash
npm start
```

The bot creates `.env` from the template and exits immediately:

```
══════════════════════════════════════════════════════════
  .env file created from template.
  Open .env and set your Discord credentials...
══════════════════════════════════════════════════════════
```

This is expected — it exits so you can edit the file.

**Step 2 — Set your Discord credentials:**

<details>
<summary>Linux / macOS</summary>

```bash
nano .env
```
</details>

<details>
<summary>Windows</summary>

```cmd
notepad .env
```
</details>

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

Save and close. Leave everything else as-is — the wizard will handle the rest.

**Step 3 — Start the bot:**

```bash
npm start
```

The bot logs into Discord and detects that RCON is not configured. It launches the **setup wizard** in your panel channel:

1. **Hosting profile** — Choose "Bisect / Remote". The wizard pre-fills common remote defaults (RCON port 27015, SFTP port 8821).
2. **RCON** — Enter your RCON host, port, and password. The bot tests the connection live.
3. **SFTP** — Enter your SFTP host, port, username, and password. The bot connects and auto-discovers all game file paths.
4. **Channels** — Enter channel IDs for status, stats, activity, chat (all optional).
5. **Apply** — The bot writes everything to `.env` and restarts with the full configuration.

After the wizard completes, the bot restarts, imports server data, and starts posting to your channels.

---

### Option B: Manual Configuration

If you prefer to set everything in `.env` yourself, run `npm start` once to generate the file (it exits after creating it), then fill in all values:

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
# Bot token — Developer Portal → your app → Bot → Reset Token
DISCORD_TOKEN=paste_your_bot_token_here

# Application ID — Developer Portal → your app → General Information → Application ID
DISCORD_CLIENT_ID=paste_your_application_id_here

# Server ID — right-click your server name in Discord → Copy Server ID
DISCORD_GUILD_ID=paste_your_server_id_here

# RCON (remote server)
RCON_HOST=your.server.ip
RCON_PORT=8888
RCON_PASSWORD=your_rcon_password

# SFTP (remote server)
FTP_HOST=your.server.ip
FTP_PORT=2022
FTP_USER=your_sftp_user
FTP_PASSWORD=your_sftp_password

# Panel channel ID — right-click the channel → Copy Channel ID
PANEL_CHANNEL_ID=paste_your_channel_id_here
```

You do **not** need to set any `FTP_*_PATH` values. The bot auto-discovers file paths on first connection.

Then start the bot:

```bash
npm start
```

If all credentials are valid, the bot connects and starts immediately.

Run the setup utility to import existing historical data:

```bash
npm run setup
```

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
- [bisecthosting](BisectHosting) — bisecthosting-specific details
