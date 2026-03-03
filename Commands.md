# Commands

## Slash Commands

All slash commands are auto-registered when the bot starts. No manual deployment needed.

### /server

Show server info, world state, and difficulty schedule.

Queries the game server via RCON and displays:
- Difficulty schedule (if server scheduler is enabled)
- Server name, in-game time, season, weather, day
- FPS, AI count, game version
- Player count and online player names
- Random loading tip in the footer

**Permissions:** Everyone

### /players

Show online players on the server.

Lists all currently connected players with their total playtime. Groups players into chunks of 15 if the server is busy.

**Permissions:** Everyone

### /playerstats

View player activity stats (deaths, builds, raids, etc.).

Shows an overview of total stats across all players, then presents a select menu to view individual player profiles. Selecting a player shows their log-based stats (deaths, builds, loot, raids).

**Permissions:** Everyone

### /playtime [player]

Show playtime leaderboard or look up a specific player.

Without a player name: shows the top 20 playtime leaderboard with medals and session counts.

With a player name: fuzzy-matches the name and shows that player's rank, total playtime, and session count.

**Permissions:** Everyone

### /rcon \<command\>

Send a raw RCON command to the server.

Executes the command and returns the output. Response is truncated to 1,900 characters.

**Blocked commands:** `shutdown`, `quit`, `exit`, `restartnow`, `quickrestart`, `cancelrestart`, `destroyall`, `destroy_all`, `wipe`, `reset`

**Permissions:** Administrator

### /qspanel

Server admin panel with subcommands for power control, console, and backups.

Requires the Pterodactyl Panel API to be configured (`PANEL_SERVER_URL` + `PANEL_API_KEY`).

| Subcommand | Description |
|---|---|
| `/qspanel status` | Server power state, resources, and host details |
| `/qspanel start` | Start the game server |
| `/qspanel stop` | Gracefully stop the game server |
| `/qspanel restart` | Restart the game server |
| `/qspanel kill` | Force-kill the game server process (emergency only) |
| `/qspanel console <command>` | Send a console command via the hosting panel |
| `/qspanel backups` | List server backups |
| `/qspanel backup-create [name]` | Create a new server backup with optional name |
| `/qspanel backup-delete <uuid>` | Delete a server backup by its UUID |
| `/qspanel schedules` | List panel schedules (auto-restart, etc.) |

**Permissions:** Administrator

### /threads [days]

Rebuild daily activity summary threads from log history.

Downloads HMZLog.log and PlayerConnectedLog.txt via SFTP, re-parses all events, groups by date, and recreates summary threads. Optionally specify how many days back to rebuild (default: all).

Useful after data recovery or if threads get out of sync.

**Permissions:** Administrator