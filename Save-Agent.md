# Save Agent

The **Save Agent** is a lightweight parser that runs directly on the game server. Instead of downloading the full ~60MB save file every poll cycle, the agent parses it locally and writes a compact ~200-500KB JSON cache. The bot then downloads only the small cache — dramatically reducing bandwidth, SFTP transfer time, and enabling faster poll intervals.

---

**Contents**
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Setup Methods](#setup-methods)
  - [Method 1: SSH (Self-Hosted)](#method-1-ssh-self-hosted)
  - [Method 2: Panel Command (Bisect Hosting)](#method-2-panel-command-bisect-hosting)
  - [Method 3: Host-Managed (Cron / Schedule)](#method-3-host-managed-cron--schedule)
- [Configuration Reference](#configuration-reference)
- [Performance & Resource Usage](#performance--resource-usage)
- [How the Bot Detects the Agent](#how-the-bot-detects-the-agent)
- [Troubleshooting](#troubleshooting)

---

## How It Works

```
Game Server                          Bot Server
┌─────────────────────┐              ┌─────────────────────┐
│                     │              │                     │
│  Save file (~60MB)  │              │  Bot downloads only  │
│        ↓            │    SFTP      │  the cache (~500KB) │
│  humanitz-agent.js  │ ─────────→  │        ↓            │
│        ↓            │   500KB     │  Updates embeds,    │
│  humanitz-cache.json│              │  feeds, web map     │
│      (~500KB)       │              │                     │
└─────────────────────┘              └─────────────────────┘
```

1. The bot uploads `humanitz-agent.js` to your game server via SFTP (one-time)
2. The agent is triggered to run (via SSH, panel command, or external schedule)
3. The agent reads `Save_DedicatedSaveMP.sav` locally — no network transfer
4. It writes `humanitz-cache.json` with player positions, kills, vitals, inventory, etc.
5. The bot downloads only `humanitz-cache.json` (~500KB) instead of the full save (~60MB)

## Requirements

**On the game server:**
- **Node.js 16+** — the agent is a single JavaScript file with zero npm dependencies
- **Read access** to the save file (`Save_DedicatedSaveMP.sav`)
- **Write access** to the same directory (for `humanitz-cache.json`)

> The agent is a single file — no `npm install`, no `node_modules`, no package.json needed. Just Node.js.

> **Source code:** The generated agent script lives at [`src/game-server/humanitz-agent.js`](../blob/main/src/game-server/humanitz-agent.js) — a standalone zero-dependency UE4 GVAS save parser with CLI. This is the file that gets deployed to the game server.

**On the bot server:**
- SFTP access to the game server (same credentials you already configured)
- For SSH trigger: SSH access (usually the same host/credentials as SFTP)

---

## Setup Methods

### Method 1: SSH (Self-Hosted)

**Best for:** VPS, dedicated servers, or any host where you have SSH access.

The bot handles everything automatically:
1. Uploads the agent script via SFTP
2. Executes it via SSH each poll cycle
3. Downloads the resulting cache

**Configuration:**
```env
# Agent mode (auto = try agent, fall back to direct download)
AGENT_MODE=auto

# How to trigger the agent (ssh = SSH exec)
AGENT_TRIGGER=ssh

# Path to Node.js on the game server (default: 'node')
AGENT_NODE_PATH=node

# Agent poll interval (default: 90s — faster than direct due to small cache)
AGENT_POLL_INTERVAL=90000
```

That's it. Set these, restart the bot, and it auto-deploys.

**How it works under the hood:**
1. Bot connects via SFTP, uploads `humanitz-agent.js` to the save file directory
2. Bot opens SSH connection, runs: `node humanitz-agent.js --save /path/to/Save_DedicatedSaveMP.sav`
3. Agent parses the save, writes `humanitz-cache.json`
4. Bot downloads the ~500KB cache via SFTP

> **SSH uses the same credentials as SFTP.** If your SFTP is on a non-standard SSH port, set `SSH_PORT` in `.env`.

---

### Method 2: Panel Command (Bisect Hosting)

**Best for:** Bisect Hosting, PebbleHost, or any Pterodactyl-based host with a console.

Since managed hosts don't allow SSH, the bot sends a console command that your host's wrapper script intercepts and runs the agent.

**This requires a wrapper on the host side** — ask your host provider if they support custom console commands, or set up the agent to run on a schedule instead (Method 3).

**Configuration:**
```env
AGENT_MODE=auto
AGENT_TRIGGER=panel

# The console command the bot sends (host wrapper must recognize this)
AGENT_PANEL_COMMAND=parse-save

# How long to wait for the host to finish parsing (ms)
AGENT_PANEL_DELAY=5000

# Panel API must also be configured:
PANEL_SERVER_URL=https://panel.example.com/api/client/servers/xxxxxxxx
PANEL_API_KEY=your_panel_api_key
```

> **Bisect Hosting note:** The `panel` trigger is not yet implemented — Bisect does not currently support custom console commands. Use Method 3 (schedule) instead, or use `AGENT_MODE=direct` for classic full downloads.

---

### Method 3: Host-Managed (Cron / Schedule)

**Best for:** Any host where you can set up a scheduled task — the simplest and most reliable method for managed hosting.

You run the agent on a schedule (cron job, systemd timer, or Pterodactyl schedule). The bot simply checks if the cache file exists and is fresh.

**Step 1: Upload the agent**

Copy `humanitz-agent.js` to your game server's save directory. You can do this via SFTP or the host's file manager.

The file goes in the same directory as `Save_DedicatedSaveMP.sav`, typically:
```
/HumanitZServer/Saved/SaveGames/SaveList/Default/
```

**Step 2: Set up a schedule**

The agent needs to run periodically to keep the cache fresh.

**Pterodactyl schedule (Bisect, PebbleHost, etc.):**
1. Go to your game server panel → **Schedules**
2. Create a new schedule running every **1-5 minutes**
3. Add a task: **Type: Script**, **Command:**
   ```
   node /path/to/humanitz-agent.js --save /path/to/Save_DedicatedSaveMP.sav
   ```
   
   Example for a typical Bisect path:
   ```
   node /home/container/HumanitZServer/Saved/SaveGames/SaveList/Default/humanitz-agent.js --save /home/container/HumanitZServer/Saved/SaveGames/SaveList/Default/Save_DedicatedSaveMP.sav
   ```

**Linux cron:**
```bash
# Run every 2 minutes
*/2 * * * * cd /path/to/save/dir && node humanitz-agent.js --save Save_DedicatedSaveMP.sav
```

**Or use watch mode** (agent stays running and re-parses on change):
```bash
node humanitz-agent.js --watch --interval 60 --save /path/to/Save_DedicatedSaveMP.sav
```

**Step 3: Configure the bot**
```env
AGENT_MODE=auto
AGENT_TRIGGER=none

# Explicit path to the cache file (if different from default location)
# AGENT_CACHE_PATH=/path/to/humanitz-cache.json

# Agent poll interval — how often the bot checks for a new cache
AGENT_POLL_INTERVAL=90000
```

The bot checks for `humanitz-cache.json` each poll cycle. If a fresh cache exists, it uses it. If not, it falls back to downloading the full `.sav` (direct mode).

---

## Configuration Reference

| Env Key | Default | Description |
|---------|---------|-------------|
| `AGENT_MODE` | `auto` | `auto` = try agent, fall back to direct. `agent` = agent only (fail if unavailable). `direct` = always download full .sav. |
| `AGENT_TRIGGER` | `auto` | `auto` = try SSH → passive. `ssh` = SSH exec. `panel` = Pterodactyl console command (**not yet implemented** — requires host-side support). `none` = passive (host runs agent). |
| `AGENT_NODE_PATH` | `node` | Path to Node.js binary on the game server. |
| `AGENT_REMOTE_DIR` | *(auto)* | Directory for agent upload. Defaults to the save file directory. |
| `AGENT_CACHE_PATH` | *(auto)* | Full path to `humanitz-cache.json`. Defaults to `{save-dir}/humanitz-cache.json`. |
| `AGENT_TIMEOUT` | `120000` | Max ms to wait for SSH agent execution. |
| `AGENT_PANEL_COMMAND` | `parse-save` | Console command sent for panel trigger. |
| `AGENT_PANEL_DELAY` | `5000` | Ms to wait after panel command before reading cache. |
| `AGENT_POLL_INTERVAL` | `90000` | Poll interval when agent is active (ms). Faster than direct since cache is small. Min: 30s. Set to `0` to use `SAVE_POLL_INTERVAL` instead. |
| `SAVE_POLL_INTERVAL` | `300000` | Poll interval for direct .sav downloads (ms). Used when agent is not active. |

---

## Performance & Resource Usage

The agent is a **one-shot process** — it runs, parses, writes the cache, and exits. No persistent memory usage.

| Metric | Typical Value | Notes |
|--------|--------------|-------|
| **Parse time** | 2-5 seconds | Logged in agent output as `{elapsed}ms` |
| **Peak memory** | ~150-200 MB | During parse only — drops to 0 when process exits |
| **Cache size** | 200-500 KB | vs ~60 MB for the raw .sav file |
| **CPU per run** | 2-5 seconds | Single-threaded, mostly I/O + buffer parsing |
| **Disk I/O** | Read ~60MB, write ~500KB | One read, one write per run |

### Hourly resource impact

| Poll Interval | Runs/Hour | CPU/Hour | Bandwidth Saved/Hour |
|--------------|-----------|----------|---------------------|
| 5 min (default direct) | 12 | N/A (60MB × 12 = **720MB** downloaded) | Baseline |
| 90s (agent default) | 40 | ~80-200s | 500KB × 40 = **20MB** (vs 720MB) |
| 60s | 60 | ~120-300s | 500KB × 60 = **30MB** (vs 720MB) |
| 30s (minimum) | 120 | ~240-600s | 500KB × 120 = **60MB** (vs 720MB) |

> **With the agent at 90s intervals, you transfer ~20MB/hour instead of ~720MB/hour — a 97% bandwidth reduction.**

### Watch mode

If you use `--watch` mode, the agent stays running as a persistent process:
- **Idle memory**: ~50 MB
- **Polls by stat()**: checks file modification time (no CPU)
- **Only re-parses when the save file actually changes**

---

## How the Bot Detects the Agent

When `AGENT_MODE=auto` (the default):

1. **First poll**: Bot checks for an existing `humanitz-cache.json` on the game server
2. **If cache exists and is fresh**: Uses it immediately (agent mode confirmed)
3. **If no cache**: Tries to trigger the agent:
   - `auto` trigger: Tries panel command → SSH exec → gives up
   - Specific trigger: Only tries the configured method
4. **If agent fails**: Falls back to downloading the full `.sav` file (direct mode)
5. **Remembers**: Once a mode works, it sticks with it for subsequent polls

The bot logs which mode it's using:
```
[PSC] Save poll every 90s (agent mode: auto)
[SaveService] Starting save service — mode: auto (agent-capable: unknown), poll every 90s
[SaveService] Downloaded cache: 0.45MB (23 players)
```

---

## Troubleshooting

### Agent cache not found

| Symptom | Fix |
|---------|-----|
| `Agent triggered (ssh) but cache not found` | Check that Node.js is installed on the game server. SSH into the server and run `node --version`. |
| `SSH exec timed out` | Increase `AGENT_TIMEOUT` (default 120s). Large saves may take longer on slow hosts. |
| `Agent exited with code 1` | Check the error output in the bot console. Common cause: wrong save file path. |

### SSH connection issues

| Symptom | Fix |
|---------|-----|
| `SSH authentication failed` | SSH uses SFTP credentials by default. If SSH uses a different port, set `SSH_PORT`. |
| `ECONNREFUSED` on SSH | Your host may not allow SSH. Use `AGENT_TRIGGER=none` and a schedule instead. |

### Cache is stale (bot falls back to direct)

The bot skips the cache if it hasn't changed since the last poll. If the agent isn't running:
- Check that the scheduled task is active
- Check that the agent has write permission to the save directory
- Look for `humanitz-cache.json` in the save file directory

### "node: command not found" on game server

Node.js isn't in PATH on the game server. Try:
- Setting `AGENT_NODE_PATH` to the full path: `/usr/bin/node` or `/usr/local/bin/node`
- For Bisect: `/usr/local/bin/node` or contact support for the Node.js path
- Verify with SSH: `which node` or `whereis node`

### Agent works but bot still downloads full .sav

Check that `AGENT_MODE` is set to `auto` or `agent` (not `direct`). Check the bot console for mode detection logs.
