# Troubleshooting

---

**Contents**
- [Common Issues](#common-issues)
- [Debugging Tips](#debugging-tips)
- [Permission Checklist](#permission-checklist)
- [Environment Variable Reference](#environment-variable-reference)

> **Using [BisectHosting](https://bisecthosting.com)?** See the dedicated **[Bisect Hosting](Bisect-Hosting)** guide for step-by-step setup, credential locations, and Bisect-specific troubleshooting.

---

## Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| **Bot starts but no status channels appear** | Bot lacks Manage Channels permission, or `ENABLE_STATUS_CHANNELS=false` | The bot auto-creates the category and voice channel. Grant the bot **Manage Channels** and **Connect** permissions in the server. |
| **Module shows 🟡 Skipped in online embed** | A required dependency is missing (channel ID, FTP creds, or parent module inactive) | The skip reason is shown in the embed and console log. Set the missing config value and restart. |
| **RCON connection refused / times out** | Wrong host, port, or password; server firewall blocking the port | Verify `RCON_HOST`, `RCON_PORT`, `RCON_PASSWORD` in `.env`. Ensure the RCON port (default 8888 for HumanitZ) is open on the server. |
| **Chat relay shows no messages** | `ADMIN_CHANNEL_ID` not set, or the bot isn't polling yet | Set `ADMIN_CHANNEL_ID` to your relay channel. The relay starts polling once the RCON connection is established. |
| **Player stats embed is empty** | Save file not accessible via SFTP, or path is wrong | Verify `FTP_*` and `FTP_SAVE_PATH` settings. Use `node setup.js --find` to explore the SFTP directory. |
| **"Unknown interaction" on slash commands** | Commands not registered, or a stale cache | Run `node src/deploy-commands.js` manually, or restart the bot (commands auto-register on startup). Discord may cache old commands for up to 1 hour. |
| **SFTP log watcher not posting events** | Wrong log path, or SFTP credentials invalid | Check `FTP_LOG_PATH` and `FTP_CONNECT_LOG_PATH`. Test with `node setup.js --find`. |
| **SFTP connection refused** | Wrong host, port, or credentials | SFTP creds come from the **game server** panel, not the bot hosting panel. On Bisect: Files tab → SFTP button → popup. Port is usually `2022`, not `22`. See [Bisect Hosting § SFTP](Bisect-Hosting#3-get-sftp-credentials) or [Setup Guide § SFTP](Setup-Guide#4-get-sftp-details). |
| **"Can't find .env" on Bisect** | Bisect has no terminal for `cp .env.example .env` | In the Bisect File Manager, create a new file called `.env`, then copy-paste the contents from `.env.example` into it. See [Bisect Hosting § Create .env](Bisect-Hosting#5-create-your-env-file). |
| **Bot crashes with "Missing token"** | `.env` file missing or `DISCORD_TOKEN` not set | Copy `.env.example` to `.env` and fill in all required values. See the [Setup Guide](Setup-Guide). |
| **"node: command not found" / wrong Node version on Bisect** | Bisect Hosting startup is using an old or missing Node.js image | Go to **Startup** in the Bisect panel and change the **Docker Image / Node Version** to **Node.js 18+**. The bot requires v18 or higher. See [Bisect Hosting § Managing](Bisect-Hosting#managing-your-bot). |
| **0 events parsed / all peaks 0 / log watcher sees no events** | HumanitZ timestamp has a comma in the year (e.g. `2,026` instead of `2026`) | Fixed in latest version — `git pull` to get the timestamp regex fix. Set `FIRST_RUN=true` and restart to re-import data. |
| **Kill Feed / PvP Kill Feed not posting** | Log Watcher is disabled or failed to start | These are sub-features of Log Watcher. Check that `ENABLE_LOG_WATCHER=true`, FTP credentials are set, and `LOG_CHANNEL_ID` is configured. |
| **Bot Online embed not visible** | Log Watcher is inactive AND `ADMIN_CHANNEL_ID` is not set, or the bot lacks **Send Messages** permission | The embed posts to the daily activity thread (visible inline in the log channel) when Log Watcher is active, or falls back to the admin channel. Ensure at least one is configured and the bot has **Send Messages** permission. |
| **Daily threads keep hiding / collapsing** | Discord auto-hides threads for users who haven't joined them | Set `ADMIN_USER_IDS` in `.env` with the Discord user IDs of admins (comma-separated). The bot will auto-join them to every new daily thread. Existing threads require manually clicking to join. |
| **FIRST_RUN keeps re-running** | `.env` is read-only or auto-update failed | Check console for errors writing to `.env`. On Bisect, ensure the file is writable. Manually set `FIRST_RUN=false` if needed. See [Bisect Hosting § Troubleshooting](Bisect-Hosting#troubleshooting). |
| **Panel channel shows no embeds** | `PANEL_CHANNEL_ID` not set, or bot lacks permissions | Set `PANEL_CHANNEL_ID` in `.env`. The bot needs **Send Messages**, **Embed Links**, and **Read Message History** in the panel channel. |
| **Panel shows "No panel API" / no server panel** | Panel API not configured | Set `PANEL_SERVER_URL` (full Pterodactyl URL) and `PANEL_API_KEY` (client API key). Without these, only the Bot Controls embed is shown. |
| **Per-day PvP hours not working** | Env var format wrong or typo in day name | Use `HH:MM-HH:MM` format (e.g. `PVP_HOURS_FRI=20:00-02:00`). Check console logs at startup for "Per-day PvP overrides" confirmation. |

> **Bisect Hosting users:** See the dedicated [Bisect Hosting](Bisect-Hosting) page for Bisect-specific setup, RCON/SFTP credentials, file management, and common issues.

## Debugging Tips

### Enable verbose logging
The bot prefixes all console output with `[BOT]`, `[RCON]`, `[SFTP]`, `[CHAT]`, etc. Run it in a terminal to see live output:
```bash
node src/index.js
```

### Test RCON independently
Use the `/rcon` slash command (admin only) to send a raw command and see the response. Good test commands:
- `info` — server info
- `Players` — online player list
- `fetchchat` — latest chat messages

### Test SFTP paths
```bash
node setup.js --find
```
This will connect to SFTP and print the directory tree, helping you find the correct paths.

### Validate data integrity
```bash
node setup.js --validate
```
Downloads fresh logs and compares against your existing `data/` files. Reports any discrepancies without overwriting.

### Reset data files
Delete the files in `data/` and run:
```bash
node setup.js
```
This will re-download everything from the server and rebuild from scratch.

## Permission Checklist

The bot requires these Discord permissions:

| Permission | Used By |
|-----------|---------|
| View Channels | All modules — bot must be able to see channels it operates in |
| Send Messages | Chat relay, log watcher, server status, player stats, PvP scheduler |
| Send Messages in Threads | Daily activity threads, chat relay threads |
| Embed Links | Server status, player stats, all embeds |
| Read Message History | Chat relay thread search, server status + player stats message cleanup |
| Add Reactions | Chat relay (✅/❌ on outbound admin messages) |
| Manage Channels | Status voice channel creation/renaming |
| Manage Messages | Server status + player stats (deletes old bot messages on startup) |
| Manage Threads | Chat relay + log watcher (unarchives yesterday's thread on restart) |
| Connect | Status voice channels (locked, display only) |
| Create Public Threads | Daily activity threads, chat relay threads |
| Mention Everyone | Chat relay (!admin alerts send @here ping) |
| Use Application Commands | Slash command support (user-facing, configure per role) |

> **Panel Channel:** The panel channel should be restricted to admins using Discord's channel permissions. All panel interactions require the `Administrator` Discord permission.

## Environment Variable Reference

See the **[Configuration](Configuration)** page for the full list of every `.env` variable, toggle, and interval.
