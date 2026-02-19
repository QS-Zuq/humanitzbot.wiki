# HumanitZ Discord Bot

A comprehensive Discord bot for HumanitZ dedicated servers. Connects via RCON for live server data, SFTP for log parsing and save file analysis, and provides a full dashboard experience with player stats, clan tracking, bidirectional chat, and more.

## See It Live

| | |
|---|---|
| **Server** | `[EU] Howyagarn Newbies - PVE - Low Zombies / Long Seasons` |
| **Direct Connect** | `66.248.194.203:9098` |
| **Discord** | [Discord.gg/Dp2M2CaQhj](https://discord.gg/Dp2M2CaQhj) |

## Pages

- **[Setup Guide](Setup-Guide)** — Discord bot creation, RCON/SFTP configuration, hosting (Bisect, VPS, etc.), all `.env` options
- **[Features](Features)** — Detailed breakdown of every feature and how it works
- **[Commands](Commands)** — Slash commands and supported RCON commands
- **[Architecture](Architecture)** — Project structure, data flow, and module reference
- **[Setup Utility](Setup-Utility)** — First-run data import, validation, and recovery
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions

## Quick Start

```bash
cp .env.example .env    # Configure your settings
npm install
npm start               # Slash commands register automatically
```

See the [Setup Guide](Setup-Guide) for detailed instructions.
