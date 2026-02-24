# Commands

---

**Contents**
- [Slash Commands](#slash-commands)
- [Supported RCON Commands](#supported-rcon-commands)
- [In-Game Commands](#in-game-commands)

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/server` | Show server world info (time, season, weather, player count) |
| `/players` | List all online players with playtime |
| `/playtime [player]` | Playtime leaderboard, or look up a specific player by name |
| `/playerstats` | Player activity stats overview with interactive dropdown |
| `/map <subcommand>` | Show player positions on the game map (requires `ENABLE_PLAYER_MAP=true`) |
| `/rcon <command>` | Send any raw RCON command (Admin only, ephemeral response) |
| `/qspanel <subcommand>` | Server admin panel — power, console, backups, status (Admin only) |
| `/threads [days]` | Rebuild daily activity summary threads from full log history (Admin only) |

### /server
Queries RCON `info` and `Players` commands. Shows all key:value fields returned by the server plus the online player count. If the bot has downloaded server settings via SFTP, parsed settings (from `GameServerSettings.ini`) are also shown. A random gameplay loading tip appears in the embed footer.

### /players
Lists all currently connected players with their playtime. Chunks into multiple fields if the list exceeds Discord's embed limits.

### /playtime
Without arguments, shows a top-20 leaderboard sorted by total playtime. With a player name, shows that player's total playtime, session count, and Steam ID. Player lookup uses **partial name matching** — searching "alex" will find "Alexander".

### /playerstats
Shows a server-wide overview (total deaths, builds, raids, loots) with a dropdown to select individual players. Selecting a player shows their full stats from the **log data** (not the save file — for full merged stats, use the persistent player-stats channel dropdown instead). The dropdown has a 2-minute timeout.

### /map
Show player positions on the game map. Requires `ENABLE_PLAYER_MAP=true` and SFTP save file access. When `SHOW_COORDINATES_ADMIN_ONLY=true` (default), only administrators can use this command.

| Subcommand | Description |
|------------|-------------|
| `players` | Show current/last-known player positions on the map. Options: `offline` (include offline players, default true), `names` (show player names, default true) |
| `heatmap` | Show player activity heatmap — visualizes where players spend time |
| `trail <player>` | Show movement trail for a specific player (by name or Steam ID) |
| `stats` | Show tracking statistics (players tracked, position updates, etc.) |

> **Note:** The `players`, `heatmap`, and `trail` subcommands are currently under development. Only `/map stats` is fully functional at this time.

### /rcon
Sends any raw RCON command and returns the response. Admin-only (requires Administrator permission). Response is ephemeral (only visible to the sender).

**Blocked commands:** The following destructive commands are blocked from Discord for safety: `shutdown`, `quit`, `exit`, `RestartNow`, `QuickRestart`. Use the hosting panel or direct RCON for these.

### /threads
Downloads the full game log from SFTP and creates one daily activity summary thread per day in the log channel. Optionally specify the `days` argument to limit how many days back to rebuild. Useful for rebuilding thread history after a bot migration or data loss. Admin-only (requires Administrator permission). Requires SFTP credentials and `LOG_CHANNEL_ID` to be set.

> **Note:** Chat threads cannot be rebuilt because chat is polled in real-time via RCON and no historical chat data is stored.

### /qspanel
Server admin panel via Pterodactyl API. Requires `PANEL_SERVER_URL` and `PANEL_API_KEY` to be configured. Admin-only (requires Administrator permission).

| Subcommand | Description |
|------------|-------------|
| `status` | Server power state, CPU/RAM/disk usage, host details |
| `start` | Start the game server |
| `stop` | Gracefully stop the game server |
| `restart` | Restart the game server |
| `kill` | Force-kill the server process (emergency only) |
| `console <command>` | Send a console command via the hosting panel |
| `backups` | List server backups with sizes and dates |
| `backup-create [name]` | Create a new server backup |
| `backup-delete <uuid>` | Delete a backup by its UUID |
| `schedules` | List panel schedules (auto-restart, backups, etc.) |

> **Note:** For day-to-day server management, the persistent [Admin Panel Channel](Features#admin-panel-channel) provides a better experience with buttons and live-updating embeds.

---

## Supported RCON Commands

Based on the [HumanitZ RCON documentation](https://help.bisecthosting.com/hc/en-us/articles/46144468611483):

| Command | Description |
|---------|-------------|
| `info` | Prints current world information |
| `Players` | Lists connected players (name + SteamID) |
| `admin [message]` | Sends a message with [Admin] tag |
| `fetchchat` | Fetches recent in-game chat messages |
| `kick [SteamID]` | Kicks a player |
| `ban [SteamID]` | Bans a player |
| `unban [SteamID]` | Unbans a player |
| `fetchbanned` | Lists banned SteamIDs |
| `teleport [SteamID]` | Teleport to nearest spawn |
| `unstuck [SteamID]` | Unstucks a player |
| `season [name]` | Sets the current season |
| `weather [name]` | Sets the current weather |
| `restart [minutes]` | Restarts after X minutes |
| `QuickRestart` | Restarts after 1 minute |
| `RestartNow` | Restarts immediately |
| `CancelRestart` | Cancels a pending restart |
| `shutdown` | Shuts down immediately |

All of these can be used from Discord via the `/rcon` command, except destructive commands (`shutdown`, `quit`, `exit`, `RestartNow`, `QuickRestart`) which are blocked for safety.

## In-Game Commands

| Command | Description |
|---------|-------------|
| `!admin [reason]` | Request admin assistance — triggers an @here ping in the daily chat thread |
