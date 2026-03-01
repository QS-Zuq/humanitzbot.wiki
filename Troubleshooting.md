# Troubleshooting

Common issues and solutions.

## Bot Won't Start

### ".env file created from template"
The bot found no `.env` file and created one from `.env.example`. This is the expected first step — **the bot exits on purpose** so you can edit the file before it tries to connect. Open `.env`, set at minimum `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `DISCORD_GUILD_ID`, and `PANEL_CHANNEL_ID`, then run `npm start` again. See [Setup Guide](Setup-Guide) for the full walkthrough.

### Setup wizard doesn't appear
The setup wizard only launches after the bot successfully logs into Discord. You need to complete these steps in order:

1. `npm start` — creates `.env` from template, exits
2. Edit `.env` — set your four Discord credentials (`DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `DISCORD_GUILD_ID`, `PANEL_CHANNEL_ID`)
3. `npm start` again — bot logs into Discord, detects RCON is not configured, launches the wizard in your panel channel

If you set RCON credentials in `.env` before starting, the bot skips the wizard and connects directly. The wizard only appears when RCON is missing or has placeholder values like `your_rcon_password`.

### "Missing or placeholder value for: discordToken"
Your `.env` file has the default placeholder values. Replace `your_discord_bot_token_here` with your actual bot token.

### "PANEL_CHANNEL_ID is required"
The bot requires a panel channel. Create a channel in Discord, copy its ID, and set `PANEL_CHANNEL_ID` in `.env`.

### Node.js version too old
The bot requires Node.js 18 or newer. Check with `node --version`. On Debian/Ubuntu, the system package (`apt install nodejs`) often installs an outdated version. Use the [NodeSource repository](https://deb.nodesource.com/) instead:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

### Proxmox LXC container issues
If running the bot inside a Proxmox LXC container:
- Use a Debian 12 (Bookworm) or Ubuntu 22.04 template
- Ensure the container has outbound internet access (DNS + HTTP/HTTPS)
- Install Node.js via NodeSource, not the default Debian package
- If `npm install` fails with permission errors, run as root or use `--unsafe-perm`
- If `better-sqlite3` fails to compile, install build tools: `apt install build-essential python3`

### Module not starting
Most modules have dependencies:
- SFTP modules (log watcher, player stats, activity log, PvP scheduler) require `FTP_HOST`, `FTP_USER`, `FTP_PASSWORD`
- Save-based modules require SFTP + a valid save file path
- Panel API features require `PANEL_SERVER_URL` + `PANEL_API_KEY`
- Web panel requires `WEB_MAP_PORT`

Modules log why they skipped on startup. Check the console output.

## RCON

### Connection refused
- Verify the game server is running
- Check `RCONEnabled=true` in GameServerSettings.ini
- Verify the port (`RCON_PORT`) matches `RCONPort` in GameServerSettings.ini
- If the bot is on the same machine, use `127.0.0.1` as `RCON_HOST`
- Check firewall rules: RCON port must be accessible from the bot's machine

### Authentication failed
The RCON password in `.env` must exactly match `RConPassword` in GameServerSettings.ini (case-sensitive).

### Commands return empty
Some RCON commands only work when players are online (e.g., `Players` returns empty with no players). This is normal game behavior.

### `say` command not working
The `say` RCON command was removed in a March 2026 game update. Use `admin <message>` instead. The bot and web panel handle this automatically.

### Timeout
RCON uses TCP. If the connection frequently times out:
- Check network latency between bot and game server
- The bot auto-reconnects on connection loss
- If the game server is under heavy load, RCON may be slow to respond

## SFTP

### Connection refused
- Verify the SFTP host and port. Common ports: 22, 2022, 8821.
- Check that the game server or host allows SFTP connections.
- Some hosts require you to enable SFTP separately.

### Authentication failed
- Double-check username and password
- For SSH key auth: verify `FTP_PRIVATE_KEY_PATH` points to the correct private key file
- Some hosts use your panel account password for SFTP

### File not found
- Run `npm run setup:find` to auto-discover file paths
- The setup wizard also auto-discovers paths during SFTP setup
- Check your host's file manager to find the actual paths
- If your host has a non-standard root, set `FTP_BASE_PATH`

### Permission denied
- The SFTP user needs read access to log files and the save file
- For PvP scheduler and welcome file: write access to `GameServerSettings.ini` and `WelcomeMessage.txt`
- Some hosts restrict write access to certain directories

## Discord

### Bot not responding to slash commands
- Verify the bot is online in Discord (check the panel channel)
- Commands are auto-registered on startup. If they don't appear, wait a few minutes (Discord caches command registration)
- Check that the bot has the `applications.commands` scope in your invite URL

### Missing permissions
The bot needs these permissions in channels it uses:
- Send Messages, Embed Links, Read Message History
- Manage Messages (for cleaning old embeds)
- Manage Threads, Create Public Threads, Send Messages in Threads
- Manage Channels (for voice channel status updates)

### Embeds not updating
- Server status embed refreshes every 30s by default
- Player stats refresh on save poll (5 min by default, 90s with agent)
- If embeds are stuck, check the bot's console output for errors
- The bot deletes and reposts embeds on startup — a restart refreshes everything

### Duplicate embeds
If you see duplicate embeds after a restart, the bot failed to clean old messages. This can happen if:
- The bot was restarted very quickly (within seconds)
- The bot lost permission to delete messages
- The channel was changed while the bot was offline

Run `NUKE_BOT=true` in `.env` and restart to wipe all bot messages and start fresh. It resets itself to `false` after running.

## Web Panel

### "No redirect URI" error on login
Add your callback URL (`http://your-ip:port/auth/callback`) to the Discord Developer Portal → OAuth2 → Redirects. It must exactly match `WEB_MAP_CALLBACK_URL` in `.env`.

### Logged in but no access
- Check your Discord role matches the configured tier roles
- With no `WEB_PANEL_SURVIVOR_ROLES` set, any guild member gets survivor access
- Admin access requires the Discord Administrator permission or a role in `WEB_PANEL_ADMIN_ROLES`
- Try `/auth/refresh` to re-check your roles without logging out

### Session lost on restart
Set `WEB_MAP_SESSION_SECRET` to a fixed value in `.env`. Without it, sessions are signed with an auto-generated secret that changes on each restart.

### Map not showing positions
- The map requires save file parsing (SFTP configured)
- Map positions need calibration. Go to the map tab as admin, use the calibration tool.
- If positions are offset, recalibrate with two known reference points.

## Save Parser

### Parse errors
- The save file format changes with game updates. Check for bot updates.
- Corrupted save files will fail to parse. The bot logs the error and retries on the next poll.

### Stale data
- Check `SAVE_POLL_INTERVAL` — default is 5 minutes
- With the agent: check `AGENT_POLL_INTERVAL` — default is 90 seconds
- Verify the game server is auto-saving (check GameServerSettings.ini)

## Performance

### High memory usage
- The bot typically uses 100–300MB depending on server population and save file size
- SQLite is efficient but large databases (many months of data) grow. The DB file is in `data/humanitzbot.db`.
- Snapshot tables grow over time. Consider lowering `SAVE_POLL_INTERVAL` if disk space is a concern.

### Slow SFTP polling
- The full save file is ~60MB. Over a network, this can take seconds.
- Use the [Save Agent](Save-Agent) to reduce transfer size to ~200–500KB.
- Increase poll intervals if bandwidth is limited.

## Factory Reset

If something is fundamentally broken, reset everything:

```env
NUKE_BOT=true
```

Restart the bot. This:
1. Deletes all bot messages from all configured channels
2. Deletes all daily threads created by the bot
3. Deletes local data files
4. Re-imports from server logs
5. Rebuilds the database
6. Sets itself back to `false`

Your `.env` settings are preserved. Only bot-created content is wiped.

## Getting Help

1. Check the bot's console output — it logs detailed error messages
2. Run `npm test` to verify the installation is healthy
3. Check the panel channel diagnostics (uptime, memory, RCON/SFTP status)
4. Open an issue on [GitHub](https://github.com/QS-Zuq/humanitzbot/issues)
