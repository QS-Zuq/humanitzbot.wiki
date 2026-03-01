# Setup Guide

This page helps you pick the right setup path. The bot supports three deployment models depending on what access you have to your game server.

## Which setup do I need?

### I run everything on one machine (VPS or dedicated box)

Your game server and the bot are on the same machine. You have full access to the filesystem, can install Node.js, and can connect to RCON on `localhost`.

**→ [VPS / Self-Hosted Setup](Setup-VPS)**

This is the recommended setup. You get every feature, the lowest latency, and the simplest configuration.

---

### My game server is hosted somewhere else

The game server runs on a hosting provider (Bisect Hosting, Nitrado, etc.) and the bot runs on a separate VPS or your local machine. You connect to the game server over the network via RCON and SFTP.

**→ [Remote / Bisect Setup](Setup-Remote)**

You get all features, but SFTP polling is slightly slower over the network. The setup wizard auto-discovers file paths so you don't need to find them manually.

If your host is specifically Bisect Hosting, also see **[Bisect Hosting](Bisect-Hosting)** for platform-specific details.

---

### I only have RCON access

Your host gives you RCON credentials but no SFTP or file access. This is common with some budget hosting providers.

**→ [RCON Only Setup](Setup-RCON-Only)**

You get server status, chat relay, basic player list, and RCON commands. No save file parsing, no activity logging, no player stats, no PvP scheduler. These features require SFTP.

---

## Before You Start

All three setup paths need a Discord bot. If you don't have one yet:

### Create a Discord Bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application**, give it a name
3. Go to **Bot** in the left sidebar
4. Click **Reset Token** and copy the token — save it somewhere safe, you won't see it again
5. Under **Privileged Gateway Intents**, enable:
   - **Message Content Intent** (required for chat relay)
   - **Server Members Intent** (only if you plan to use `ADMIN_ROLE_IDS`)
6. Go to **OAuth2** in the left sidebar
7. Under **Scopes**, check `bot` and `applications.commands`
8. Under **Bot Permissions**, check:
   - Send Messages
   - Manage Messages
   - Embed Links
   - Read Message History
   - Use Slash Commands
   - Manage Threads
   - Create Public Threads
   - Send Messages in Threads
   - Manage Channels (for voice channel status updates)
9. Copy the generated URL and open it in your browser to invite the bot to your server

You'll need four values. Here's exactly where to find each one:

| Value | `.env` key | Where to find it |
|---|---|---|
| **Bot Token** | `DISCORD_TOKEN` | [Developer Portal](https://discord.com/developers/applications) → your app → **Bot** → click **Reset Token** and copy it. You only see it once. |
| **Application ID** | `DISCORD_CLIENT_ID` | [Developer Portal](https://discord.com/developers/applications) → your app → **General Information** → **Application ID** (top of the page). Copy the number. |
| **Server ID** | `DISCORD_GUILD_ID` | In Discord: right-click your **server name** (top of the channel list) → **Copy Server ID**. If you don't see this option, enable Developer Mode first (see below). |
| **Panel Channel ID** | `PANEL_CHANNEL_ID` | In Discord: right-click the **channel** you want the bot's admin panel in → **Copy Channel ID**. |

> **Don't see "Copy ID" options?** Open Discord → Settings (⚙️) → **App Settings** → **Advanced** → enable **Developer Mode**. Now right-click menus will show ID options.

### Create Discord Channels

Create at least one channel for the admin panel before setup. The rest are optional — the bot skips features for any channel you don't configure.

| Channel | Purpose | Required? |
|---|---|---|
| **Panel** | Bot admin dashboard with controls and settings | **Yes** |
| **Server Status** | Auto-updating server info embed | Optional |
| **Player Stats** | Player leaderboard and stat profiles | Optional |
| **Activity / Log** | Activity feed (kills, deaths, building, etc.) | Optional |
| **Chat Relay** | Bidirectional in-game ↔ Discord chat | Optional |

To get a channel ID: right-click the channel → **Copy Channel ID**.
