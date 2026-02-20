# Troubleshooting

## Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| **Bot starts but no status channels appear** | Bot lacks Manage Channels permission, or `ENABLE_STATUS_CHANNELS=false` | The bot auto-creates the category and voice channel. Grant the bot **Manage Channels** and **Connect** permissions in the server. |
| **RCON connection refused / times out** | Wrong host, port, or password; server firewall blocking the port | Verify `RCON_HOST`, `RCON_PORT`, `RCON_PASSWORD` in `.env`. Ensure the RCON port (default 27015) is open on the server. |
| **Chat relay shows no messages** | `ADMIN_CHANNEL_ID` not set, or the bot isn't polling yet | Set `ADMIN_CHANNEL_ID` to your relay channel. The relay starts polling once the RCON connection is established. |
| **Player stats embed is empty** | Save file not accessible via SFTP, or path is wrong | Verify `FTP_*` and `FTP_SAVE_PATH` settings. Use `node setup.js --find` to explore the SFTP directory. |
| **"Unknown interaction" on slash commands** | Commands not registered, or a stale cache | Run `node src/deploy-commands.js` manually, or restart the bot (commands auto-register on startup). Discord may cache old commands for up to 1 hour. |
| **SFTP log watcher not posting events** | Wrong log path, or SFTP credentials invalid | Check `FTP_LOG_PATH` and `FTP_CONNECT_LOG_PATH`. Test with `node setup.js --find`. |
| **Bot crashes with "Missing token"** | `.env` file missing or `DISCORD_TOKEN` not set | Copy `.env.example` to `.env` and fill in all required values. See the [Setup Guide](Setup-Guide). |
| **"node: command not found" / wrong Node version on Bisect** | Bisect Hosting startup is using an old or missing Node.js image | Go to **Startup** in the Bisect panel and change the **Docker Image / Node Version** to **Node.js 18+**. The bot requires v18 or higher. |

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
| Send Messages | Chat relay, log watcher, auto-messages |
| Embed Links | Server status, player stats, all embeds |
| Read Message History | Chat relay (reads thread messages) |
| Manage Channels | Status voice channel creation/renaming |
| Connect | Status voice channel (locked, display only) |
| Create Public Threads | Daily log threads, chat relay threads |
| Send Messages in Threads | Posting to daily threads |
| Use Application Commands | Slash command support |

## Environment Variable Reference

See the [Setup Guide](Setup-Guide#environment-variables) for the full list of `.env` variables and their descriptions.
