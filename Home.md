# HumanitZ Discord Bot

A comprehensive Discord bot for HumanitZ dedicated servers. Connects via RCON for live server data, SFTP for log parsing and save file analysis, and provides a full dashboard experience with player stats, clan tracking, bidirectional chat, and more.

## See It Live

| | |
|---|---|
| **Server** | `[EU] Howyagarn Newbies - PVE - Low Zombies / Long Seasons` |
| **Direct Connect** | `66.248.194.203:9098` |
| **Discord** | [Discord.gg/Dp2M2CaQhj](https://discord.gg/Dp2M2CaQhj) |

## Pages

- **[Setup Guide](Setup-Guide)** — Bot creation, credentials, and first run
- **[Bisect Hosting](Bisect-Hosting)** — Complete Bisect-specific setup, credentials, and troubleshooting
- **[Hosting Guide](Hosting)** — Run 24/7 on Bisect, Linux VPS, Windows, macOS, Docker, or PaaS
- **[Configuration](Configuration)** — Complete `.env` reference — every toggle, interval, and channel ID
- **[Features](Features)** — Detailed breakdown of every feature and how it works
- **[Commands](Commands)** — Slash commands and supported RCON commands
- **[Architecture](Architecture)** — Project structure, data flow, and module reference
- **[Setup Utility](Setup-Utility)** — First-run data import, validation, and recovery
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions

## Quick Start

```bash
npm install
npm start               # Slash commands register automatically
```

Copy `.env.example` to `.env` first — see the [Setup Guide](Setup-Guide#5-configure-the-bot) for minimum required settings, the [Configuration](Configuration) page for all options, and the [Hosting Guide](Hosting) for platform-specific deployment.
