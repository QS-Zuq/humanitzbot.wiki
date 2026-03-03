# Bisect Hosting

Platform-specific setup details for Bisect Hosting customers. This page supplements the main setup guides.

> **Recommended:** For the best experience, run your game server, bot, and web panel from a single [Bisect Hosting VPS](https://www.bisecthosting.com/clients/cart.php?a=add&pid=584&billingcycle=monthly&currency=1&language=english). Recommended specs: **16GB RAM, 160GB NVMe, 6 vCores @ 3.8GHz+** (16TB bandwidth). This gives you localhost RCON, full SFTP access, and the lowest latency. Follow the **[VPS Setup](Setup-VPS)** guide.

If your game server is on Bisect's game server hosting (not VPS), follow the **[Remote Setup](Setup-Remote)** guide and use the credentials below.

## Finding Your Credentials

### RCON

1. Log into the Bisect Hosting Game Panel (`games.bisecthosting.com`)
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
   - **SFTP Password** — your Bisect panel account password

You can also click **Launch SFTP** to open your default SFTP client directly with the credentials pre-filled.

For a full walkthrough with screenshots, see [Bisect's SFTP setup guide](https://help.bisecthosting.com/hc/en-us/articles/40088934812955).

### File Paths

You don't need to configure file paths manually. The bot's setup wizard and `npm run setup` both auto-discover file paths on Bisect servers via SFTP.

Common Bisect paths (for reference):
```
/HumanitZServer/HMZLog.log
/HumanitZServer/PlayerConnectedLog.txt
/HumanitZServer/PlayerIDMapped.txt
/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav
/HumanitZServer/GameServerSettings.ini
/HumanitZServer/WelcomeMessage.txt
```

## Pterodactyl Panel API

Bisect uses Pterodactyl for their game panel. Configuring the Panel API enables server power controls (start/stop/restart), backups, resource monitoring, and WebSocket RCON from the bot:

```env
PANEL_SERVER_URL=https://games.bisecthosting.com/server/your-server-id
PANEL_API_KEY=your_panel_api_key
```

The `PANEL_SERVER_URL` is the full URL you see in your browser when viewing your server in the Bisect panel. The API key is generated from your Bisect panel account settings.

This enables:
- The `/qspanel` slash command (start, stop, restart, backups, console)
- Server power controls in the panel channel
- The Controls tab in the web panel
- Resource monitoring (CPU, RAM, disk) in the server status embed
- **WebSocket RCON** — an alternative to TCP RCON that routes through the Pterodactyl console. Used automatically as a fallback when direct TCP RCON isn't reachable.
- **Save file parsing** — The bot downloads and parses save files directly through the Panel API. **No SFTP required.** This gives you full player stats, world data, inventory tracking, timeline snapshots, and the activity log — all from the Panel API alone.

## Save File Polling

With RCON and the Panel API configured, the bot's **Save Service** uses the fastest available method automatically:

### Native Cache Mode (recommended)

Bisect's game panel supports the `createHZSocket` command. When sent via the Pterodactyl console, Bisect's wrapper tells the game server to write a pre-parsed `humanitz-cache.json` file (~4MB) directly. The bot:

1. Sends `createHZSocket` via RCON
2. Waits briefly for the server to write the cache (default 3 seconds)
3. Downloads `humanitz-cache.json` via the Panel API (~4MB, typically under 1 second)
4. Syncs the pre-parsed data into the database

This is **near-realtime** — the entire poll cycle completes in a few seconds. No SFTP, no SSH, no extra scripts. The default settings (`AGENT_MODE=auto`, `AGENT_TRIGGER=auto`) detect RCON and use this path automatically.

### Direct Mode (fallback)

If RCON isn't available, the bot falls back to downloading the full save file (~60MB) via the Panel API. It checks the file's modification time before each download and skips unchanged files. Most polls are a single lightweight API call; only actual changes trigger a full download.

If you also have SFTP configured, SFTP is preferred for save file downloads. The Panel API is the fallback.

See [Save Agent](Save-Agent) for full details on all polling modes.

## Interactive Console

The bot has a stdin console mode that reads commands from standard input and writes to standard output. On Bisect, the Pterodactyl web console forwards input/output to the bot process, so you can type bot commands directly in the panel console:

```env
ENABLE_STDIN_CONSOLE=true
```

This gives you access to RCON commands, bot diagnostics, player lists, and server info through the Bisect panel's console tab — no SSH required.

## Troubleshooting

### SFTP connection refused
Bisect SFTP port varies by plan — commonly 2022 or 8821, not the default 22. Check the SFTP connection details in the Files tab. Make sure `FTP_PORT` in `.env` matches what Bisect shows.

### RCON connection timeout
Check that RCON is enabled in your server settings (`RCONEnabled=true`). Some Bisect plans require you to enable it manually in GameServerSettings.ini via the file manager. Verify the RCON port matches your **connection port + 2** (e.g., connection port 1005 → RCON port 1007). Also confirm the RCON password matches the value shown on the **Startup** tab — the value in GameServerSettings.ini may be incorrect until the server has been started at least once.

### File paths not found
If auto-discovery fails, open the file manager in Bisect's panel (Files tab) and browse to find the actual file locations. Different Bisect plans may mount files at different paths. Set `FTP_BASE_PATH` if files are under a non-standard root.

### Save file downloads seem slow
The save file is ~60MB. The bot checks modification time before downloading, so unchanged files are skipped. If downloads feel slow, check your network connection between the bot and Bisect's servers. Consider increasing `SAVE_POLL_INTERVAL` (default 300000ms / 5 minutes) if bandwidth is limited.
