# Bisect Hosting

Platform-specific setup details for Bisect Hosting customers. This page supplements the main setup guides.

> **Recommended:** For the best experience, run your game server, bot, and web panel from a single [Bisect Hosting VPS](https://www.bisecthosting.com/vps-server-hosting). Minimum specs for all three: **4 cores, 8GB RAM, 40GB disk**. Recommended: 6 cores, 16GB RAM, 80GB+ disk. This gives you localhost RCON, full SFTP access, and the lowest latency. Follow the **[VPS Setup](Setup-VPS)** guide.

If your game server is on Bisect's game server hosting (not VPS), follow the **[Remote Setup](Setup-Remote)** guide and use the credentials below.

## Finding Your Credentials

### RCON

1. Log into the Bisect Hosting Game Panel
2. Go to your HumanitZ server
3. Navigate to **Startup** or **Configuration**
4. Look for:
   - **Server IP** — your RCON host
   - **RCON Port** — usually 8888
   - **RCON Password** — set in the server configuration or GameServerSettings.ini

### SFTP

1. In the Game Panel, go to **Settings** or look for **SFTP Details**
2. You'll find:
   - **SFTP Host** — usually the server IP
   - **SFTP Port** — commonly 2022
   - **SFTP Username** — displayed in the panel
   - **SFTP Password** — your panel account password

### File Paths

You don't need to configure file paths manually. The bot's setup wizard and `npm run setup` both auto-discover file paths on Bisect servers.

Common Bisect paths (for reference):
```
/HumanitZServer/HMZLog.log
/HumanitZServer/PlayerConnectedLog.txt
/HumanitZServer/PlayerIDMapped.txt
/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav
/HumanitZServer/GameServerSettings.ini
/HumanitZServer/WelcomeMessage.txt
```

## Save Agent on Bisect

The [Save Agent](Save-Agent) works on Bisect servers and is recommended for reducing SFTP bandwidth. Since the game server has Node.js available, the bot can deploy and execute the agent remotely.

For Bisect's game panel hosting, the agent trigger works through the Pterodactyl panel API:

```env
AGENT_MODE=auto
AGENT_TRIGGER=panel
PANEL_SERVER_URL=https://games.bisecthosting.com/server/your-server-id
PANEL_API_KEY=your_panel_api_key
```

Get your Panel API key from the Bisect Game Panel → Account → API Credentials.

## Pterodactyl Panel API

Bisect uses Pterodactyl for their game panel. If you want server power controls (start/stop/restart) and backups from the bot:

```env
PANEL_SERVER_URL=https://games.bisecthosting.com/server/your-server-id
PANEL_API_KEY=your_panel_api_key
```

The `PANEL_SERVER_URL` is the full URL when viewing your server in the Bisect panel.

This enables the `/qspanel` slash command and the Controls tab in the web panel.

## Interactive Console

Bisect's game panel doesn't give you a persistent terminal, but the bot has a stdin console mode that works through the Pterodactyl console:

```env
ENABLE_STDIN_CONSOLE=true
```

## Troubleshooting

### SFTP connection refused
Bisect SFTP port is usually 2022, not the default 22. Make sure `FTP_PORT=2022` in your `.env`.

### RCON connection timeout
Check that RCON is enabled in your server settings (`RCONEnabled=true`). Some Bisect plans require you to enable it manually in GameServerSettings.ini via the file manager.

### File paths not found
If auto-discovery fails, check the file manager in Bisect's panel to locate the actual paths. Different Bisect plans may mount files at different locations.

### Save file too large for frequent polling
The save file is ~60MB. On a remote connection, polling every 5 minutes is the default. Use the [Save Agent](Save-Agent) to reduce this to ~200–500KB per poll.
