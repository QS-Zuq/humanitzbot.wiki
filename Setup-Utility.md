# Setup Utility

The `setup.js` script is a standalone CLI tool for first-run data import, file discovery, and data validation. It downloads server logs via SFTP, parses them, and builds the `data/` files the bot uses at runtime.

## Usage

### Via FIRST_RUN toggle (recommended for hosted bots)

If you can't run scripts directly (e.g. Bisect Hosting), use the built-in toggle:

1. Set `FIRST_RUN=true` in your `.env`
2. Start or restart the bot — it runs the full import before starting
3. Set `FIRST_RUN=false` in `.env` after the first successful start

This runs the same import logic as `node setup.js`.

### Via command line

```bash
node setup.js               # Full first-run import (download + parse)
node setup.js --find         # Explore SFTP directory structure
node setup.js --validate     # Download and compare against existing data
node setup.js --fix          # Same as default — re-download and rebuild
node setup.js --local        # Use previously downloaded files (skip SFTP)
```

## Modes

### Default / `--fix`
1. Connects to SFTP using your `.env` credentials
2. Downloads `HMZLog.log`, `PlayerConnectedLog.txt`, and `PlayerIDMapped.txt` to `data/`
3. Parses all log entries (kills, deaths, builds, raids, loot, damage, playtime, etc.)
4. Writes fresh `player-stats.json` and `playtime.json`

Use this on **first run** or whenever you want to rebuild data from scratch.

### `--find`
Explores the SFTP directory tree to help you locate the correct file paths. Useful when configuring `FTP_LOG_PATH`, `FTP_CONNECT_LOG_PATH`, and `FTP_ID_MAP_PATH` for the first time.

### `--validate`
Downloads fresh logs and compares parsed results against existing `data/player-stats.json` and `data/playtime.json`. Reports any differences found (missing players, stat mismatches, etc.) without overwriting anything.

### `--local`
Skips SFTP entirely. Parses files already present in `data/` from a previous download. Useful for testing or re-processing without server access.

## Prerequisites

Your `.env` must include the SFTP settings:

```env
FTP_HOST=your.server.ip
FTP_PORT=8821
FTP_USER=your-ftp-user
FTP_PASSWORD=your-ftp-password
FTP_LOG_PATH=/HumanitZServer/HMZLog.log
FTP_CONNECT_LOG_PATH=/HumanitZServer/PlayerConnectedLog.txt
FTP_ID_MAP_PATH=/HumanitZServer/PlayerIDMapped.txt
```

Use `--find` mode if you're unsure of the file paths on your server.

## Output

The utility creates/overwrites these files in `data/`:

| File | Description |
|------|-------------|
| `player-stats.json` | Per-player stats derived from logs (deaths, builds, raids, loot, damage, etc.) |
| `playtime.json` | Cumulative playtime records with session counts |
| `HMZLog-downloaded.log` | Cached copy of the downloaded game log |
| `PlayerConnectedLog.txt` | Cached copy of the connection log |
| `PlayerIDMapped.txt` | Cached copy of the SteamID-to-name map |

## Notes

- The setup script parses logs using the **same logic** as the runtime modules (`player-stats.js`, `playtime-tracker.js`). This ensures your initial data matches what the bot would track live.
- Backups of existing data files are created automatically before overwriting (timestamped JSON files in `data/`).
- The `--validate` mode is handy after a server wipe to verify your data files are consistent.
