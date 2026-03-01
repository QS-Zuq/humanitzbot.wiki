# RCON Only Setup

You have RCON access to your game server but no SFTP or filesystem access. This is the minimal setup.

## What You Get

| Feature | Available? |
|---|---|
| Server status embed | Yes |
| Chat relay | Yes |
| Online player list | Yes |
| Slash commands (server info, players, RCON) | Yes |
| Auto messages (welcome, broadcasts) | Yes (RCON-based only) |
| Player stats from save file | No |
| Activity feed (kills, deaths, building) | No |
| PvP scheduler | No |
| Server scheduler | No |
| Save file parsing | No |
| Web panel (full) | Partial — dashboard and chat only |
| Playtime tracking | No |

## What You Don't Get

Without SFTP, the bot cannot read log files or the save file. This means no:
- Per-player kill counts, inventories, skills, vitals, recipes
- Activity logging (deaths, PvP, building, looting, raids)
- Playtime tracking
- PvP or server scheduler (requires editing GameServerSettings.ini via SFTP)
- Save-based features (player stats channel, live map positions)

If your host offers SFTP and you want these features, switch to the **[Remote Setup](Setup-Remote)** guide instead.

## Install

```bash
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
npm install
```

> **Node.js required.** Download from [nodejs.org](https://nodejs.org/) if you don't have it. Verify with `node --version`.

## Configure

**Step 1 — Generate the `.env` file:**

```bash
npm start
```

The bot creates `.env` from the template and exits. This is expected.

**Step 2 — Set your credentials:**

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

# RCON
RCON_HOST=your.server.ip
RCON_PORT=8888
RCON_PASSWORD=your_rcon_password

# Panel channel ID — right-click the channel → Copy Channel ID
PANEL_CHANNEL_ID=paste_your_channel_id_here

# Optional channels
SERVER_STATUS_CHANNEL_ID=your_status_channel_id
CHAT_CHANNEL_ID=your_chat_channel_id
```

Leave all `FTP_*` fields empty.

## Start

```bash
npm start
```

The bot connects to RCON and starts the enabled modules. SFTP-dependent modules are skipped automatically.

Alternatively, if you only set the four Discord credentials and leave RCON blank, the bot launches the **setup wizard** in your panel channel — choose "RCON Only" and enter your RCON details through the interactive prompts.

## Keeping the Bot Running

<details>
<summary>Linux (systemd or pm2)</summary>

See **[VPS Setup — Run as a Service](Setup-VPS#run-as-a-service)** for full systemd and pm2 instructions.
</details>

<details>
<summary>Windows</summary>

```cmd
npm install -g pm2
pm2 start src/index.js --name humanitzbot
pm2 save
```

Or use [NSSM](https://nssm.cc/) to wrap `node src/index.js` as a Windows service.
</details>

<details>
<summary>macOS</summary>

```bash
npm install -g pm2
pm2 start src/index.js --name humanitzbot
pm2 save
pm2 startup
```
</details>

## Upgrading Later

If you get SFTP access later, just add the credentials to `.env`:

```env
FTP_HOST=your.server.ip
FTP_PORT=2022
FTP_USER=your_sftp_user
FTP_PASSWORD=your_sftp_password
```

Restart the bot and run `npm run setup` to import existing data. File paths are auto-discovered.

## Next Steps

- [Configuration](Configuration) — full `.env` reference
- [Commands](Commands) — available slash commands
- [Features](Features) — what each module does
