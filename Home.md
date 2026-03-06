# HumanitZ Bot

Discord bot and web panel for HumanitZ dedicated servers. Tracks player stats, relays chat, logs activity, parses save files, and provides a full browser-based admin dashboard.

## What You Get

- **Server status** embed that updates automatically
- **Chat relay** between Discord and in-game
- **Activity feed** with kills, deaths, PvP, building, looting, raids
- **Player profiles** with kills, inventory, skills, vitals, recipes, challenges
- **Live web map** with player positions, structures, vehicles, containers
- **12-tab web panel** with Discord OAuth and role-based access
- **PvP scheduler** with per-day overrides and automatic server restarts
- **Server scheduler** with timed restarts and difficulty profiles
- **Milestone announcements** for kills, playtime, and survival streaks
- **Daily/weekly recaps** with top performers and stat summaries
- **Multi-server** support from a single bot instance
- **718 items, 122 buildings, 154 recipes, 68 loot tables** all queryable from the database

## Requirements

| Requirement | Minimum |
|---|---|
| Node.js | 18+ (22 recommended) |
| Discord bot | Token from the [Developer Portal](https://discord.com/developers/applications) |
| HumanitZ server | Dedicated server with RCON enabled |

**SFTP access** is optional but needed for save file parsing, player stats, activity logging, PvP scheduling, and the full web panel experience.

## Quick Start

Pick your setup type and follow the guide:

| I have... | Guide |
|---|---|
| A VPS where both the game server and bot run | **[VPS / Self-Hosted](Setup-VPS)** |
| A game server hosted elsewhere (Bisect, Nitrado, etc.) and the bot runs separately | **[Remote / Bisect](Setup-Remote)** |
| Only RCON access, no file access to the server | **[RCON Only](Setup-RCON-Only)** |

> **Recommended setup:** Run the game server, bot, and web panel all on one VPS. This gives you the lowest latency, simplest networking, and access to every feature. For VPS hosting, we recommend [Bisect Hosting VPS](https://www.bisecthosting.com/clients/cart.php?a=add&pid=584&billingcycle=monthly&currency=1&language=english) — their **16GB RAM, 160GB NVMe, 6 vCores @ 3.8GHz+** plan is what we run and recommend.

If you're already running on Bisect Hosting, see the **[Bisect Hosting](Bisect-Hosting)** page for platform-specific setup.

## How It Works

```
Game Server ──RCON──► Bot ──► SQLite DB ──► Discord Embeds
      │                │                       Web Panel
      └──SFTP──────────┘
```

The bot connects to your game server over RCON (live queries) and SFTP (log files + save file). Everything gets stored in a local SQLite database. Discord embeds and the web panel read from the database. The DB is the source of truth.

For technical details, see [Architecture](Architecture).

## Support

<p align="center">
  Want to support the project?
  <br />
  <a href="https://buymeacoffee.com/qszuq">
    <img src="https://img.shields.io/badge/%E2%80%8B-Buy_Me_a_Coffee-FF6D00?logo=buymeacoffee&logoColor=white" alt="Buy Me a Coffee" />
  </a>
</p>

## Hosted by BisectHosting

<p align="center">
  <a href="https://www.bisecthosting.com/zuq?r=githubhome">
    <img src="https://www.bisecthosting.com/partners/custom-banners/3ad6b933-dc50-4c3c-aaa2-858dc43b73ed.webp" alt="BisectHosting Partner Banner" />
  </a>
</p>
