# Hosting Guide

How to keep the bot running 24/7. Pick the option that matches your setup.

---

**Contents**
- [Bisect Hosting](#bisect-hosting) — Managed Discord bot hosting, no terminal needed
- [Linux VPS](#linux-vps) — Hetzner, DigitalOcean, Contabo, Linode, etc.
- [Windows](#windows) — Home PC or Windows Server
- [macOS](#macos) — Home Mac
- [Docker](#docker) — Containerized deployment
- [PaaS](#paas) — Railway, Render, Fly.io, etc.
- [Updating the Bot](#updating-the-bot)
- [npm Scripts Reference](#npm-scripts-reference)

---

## Bisect Hosting

[Bisect Hosting](https://www.bisecthosting.com/) offers managed Discord bot hosting with Node.js pre-installed. No terminal access needed — everything is done through a web panel.

### Setup

1. Order a **Discord Bot** plan (under "Other Game Hosting" → "Discord Bot")
2. In the Bisect panel, go to **Startup** and set:
   - **Docker Image / Node Version**: **Node.js 18** or higher
   - **Main File**: `src/index.js`
   - **Additional Node Arguments**: leave blank
3. Upload the project files via the **File Manager** tab (or use the **Git** tab to clone from your repo)
4. Create your `.env` file:
   - Click **New File** in the File Manager, name it `.env`
   - Open `.env.example`, copy all contents, paste into `.env`
   - Fill in your values (see [Setup Guide § Configure](Setup-Guide#5-configure-the-bot))
5. Click **Start** — Bisect runs `npm install` automatically, then launches the bot

### First-run data import

Set `FIRST_RUN=true` in your `.env` and click Start. The bot imports historical data automatically and sets `FIRST_RUN=false` when done. No terminal commands needed.

### Viewing logs

Click the **Console** tab in the Bisect panel to see live bot output.

### Restarting

Use the **Restart** button in the panel. Or stop + start.

### Updating

1. Stop the bot
2. Upload new files via File Manager, or if using Git: pull the latest changes via the **Git** tab
3. Your `.env` is preserved — compare with `.env.example` if new settings were added
4. Click Start

### Common Bisect issues

| Problem | Fix |
|---------|-----|
| "node: command not found" | Go to **Startup** → set Node Version to **18+** |
| Can't create `.env` | Use File Manager → **New File** → name it `.env` |
| SFTP connection refused | SFTP creds come from the **game server** panel (Files → SFTP button), not the bot panel. Port is usually `2022`. See [Setup Guide § SFTP](Setup-Guide#4-get-sftp-details). |
| FIRST_RUN keeps re-running | Check that `.env` is writable. Manually set `FIRST_RUN=false`. |

---

## Linux VPS

Best for reliability and full control. Tested on Ubuntu 22.04+ / Debian 12+ but works on any Linux with Node.js 18+.

### 1. Install Node.js

```bash
# Ubuntu / Debian (via NodeSource)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node --version   # must be 18+
npm --version
```

For other distros, see [NodeSource distributions](https://github.com/nodesource/distributions).

### 2. Clone and configure

```bash
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
cp .env.example .env
nano .env   # fill in your values
```

### 3. Install dependencies

```bash
npm install
```

### 4. Test it works

```bash
npm start
```

You should see `[BOT] Logged in as YourBot#1234` and modules starting. Press `Ctrl+C` to stop.

### 5. Keep it running with pm2 (recommended)

[pm2](https://pm2.keymetrics.io/) is a production process manager that auto-restarts on crashes and system reboots.

```bash
# Install pm2 globally
sudo npm install -g pm2

# Start the bot
pm2 start src/index.js --name humanitz-bot

# Save the process list (survives pm2 restarts)
pm2 save

# Auto-start on system boot
pm2 startup
# ↑ Run the command it outputs (starts with sudo)
```

**Useful pm2 commands:**

| Command | Description |
|---------|-------------|
| `pm2 logs humanitz-bot` | Live log output |
| `pm2 logs humanitz-bot --lines 100` | Last 100 lines |
| `pm2 restart humanitz-bot` | Restart the bot |
| `pm2 stop humanitz-bot` | Stop the bot |
| `pm2 delete humanitz-bot` | Remove from pm2 |
| `pm2 monit` | Live resource monitor |

### Alternative: systemd service

If you prefer systemd over pm2:

Create `/etc/systemd/system/humanitz-bot.service`:

```ini
[Unit]
Description=HumanitZ Discord Bot
After=network.target

[Service]
Type=simple
User=your-linux-user
WorkingDirectory=/home/your-linux-user/humanitzbot
ExecStart=/usr/bin/node src/index.js
Restart=on-failure
RestartSec=10
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable humanitz-bot   # auto-start on boot
sudo systemctl start humanitz-bot    # start now
```

**Useful systemd commands:**

| Command | Description |
|---------|-------------|
| `sudo systemctl status humanitz-bot` | Check status |
| `sudo journalctl -u humanitz-bot -f` | Live logs |
| `sudo systemctl restart humanitz-bot` | Restart |
| `sudo systemctl stop humanitz-bot` | Stop |

### Updating on Linux

```bash
cd ~/humanitzbot
pm2 stop humanitz-bot     # or: sudo systemctl stop humanitz-bot
git pull
npm install               # in case dependencies changed
pm2 start humanitz-bot    # or: sudo systemctl start humanitz-bot
```

Compare `.env.example` with your `.env` if new settings were added.

---

## Windows

For home PCs or Windows Server. The bot runs while the terminal is open, or 24/7 with a process manager.

### 1. Install Node.js

1. Download the **LTS** installer from [nodejs.org](https://nodejs.org/)
2. Run the `.msi` installer — accept defaults (this also installs `npm`)
3. Open a **new** Command Prompt or PowerShell and verify:

```cmd
node --version
npm --version
```

### 2. Clone and configure

```cmd
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
copy .env.example .env
notepad .env
```

Or in PowerShell:

```powershell
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
Copy-Item .env.example .env
notepad .env
```

### 3. Install and test

```cmd
npm install
npm start
```

You should see `[BOT] Logged in as YourBot#1234`. Press `Ctrl+C` to stop.

> **Note:** The bot only runs while the terminal window is open. Close the window → bot stops.

### 4. Keep it running 24/7

#### Option A — pm2 (recommended)

```cmd
npm install -g pm2
pm2 start src/index.js --name humanitz-bot
pm2 save
```

To auto-start on Windows boot, install [pm2-windows-startup](https://www.npmjs.com/package/pm2-windows-startup):

```cmd
npm install -g pm2-windows-startup
pm2-startup install
pm2 save
```

**Useful pm2 commands:**

| Command | Description |
|---------|-------------|
| `pm2 logs humanitz-bot` | Live log output |
| `pm2 restart humanitz-bot` | Restart the bot |
| `pm2 stop humanitz-bot` | Stop the bot |
| `pm2 monit` | Resource monitor |

#### Option B — Windows Task Scheduler

For a no-dependencies approach:

1. Open **Task Scheduler** → **Create Basic Task**
2. **Trigger:** When the computer starts
3. **Action:** Start a Program
   - **Program/script:** `node`
   - **Add arguments:** `src/index.js`
   - **Start in:** `C:\path\to\humanitzbot`
4. Check **Run whether user is logged on or not**
5. Under **Settings**, check **Restart the task if it fails** (set retry to 1 minute)

### Updating on Windows

```cmd
cd C:\path\to\humanitzbot
pm2 stop humanitz-bot
git pull
npm install
pm2 start humanitz-bot
```

---

## macOS

### 1. Install Node.js

**Option A — Homebrew (recommended):**

```bash
brew install node@22
```

**Option B:** Download the **LTS** `.pkg` from [nodejs.org](https://nodejs.org/).

Verify:

```bash
node --version   # must be 18+
npm --version
```

### 2. Clone and configure

```bash
git clone https://github.com/QS-Zuq/humanitzbot.git
cd humanitzbot
cp .env.example .env
nano .env   # or open in your editor
```

### 3. Install and test

```bash
npm install
npm start
```

### 4. Keep it running with pm2

```bash
sudo npm install -g pm2
pm2 start src/index.js --name humanitz-bot
pm2 save
pm2 startup   # auto-start on login
```

Same pm2 commands as the Linux section above.

### Updating on macOS

```bash
cd ~/humanitzbot
pm2 stop humanitz-bot
git pull
npm install
pm2 start humanitz-bot
```

---

## Docker

If you prefer containerized deployments:

### Dockerfile

Create a `Dockerfile` in the project root:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "src/index.js"]
```

### Build and run

```bash
docker build -t humanitz-bot .
docker run -d \
  --name humanitz-bot \
  --restart unless-stopped \
  --env-file .env \
  humanitz-bot
```

### Docker Compose

Create `docker-compose.yml`:

```yaml
services:
  bot:
    build: .
    container_name: humanitz-bot
    restart: unless-stopped
    env_file: .env
    volumes:
      - ./data:/app/data   # persist data files
```

```bash
docker compose up -d        # start
docker compose logs -f bot  # view logs
docker compose down         # stop
```

### Updating with Docker

```bash
git pull
docker compose down
docker compose build
docker compose up -d
```

---

## PaaS

Cloud platforms like [Railway](https://railway.app/), [Render](https://render.com/), and [Fly.io](https://fly.io/) can host Node.js apps.

### General steps

1. Connect your Git repository to the platform
2. Set **Build command** to `npm install`
3. Set **Start command** to `node src/index.js`
4. Add all `.env` variables in the platform's **Environment Variables** dashboard (not in a file)
5. Deploy

### Notes

- **No `.env` file** — set variables in the platform dashboard instead
- **Persistent storage** — ensure the `data/` directory is on a persistent volume, not ephemeral filesystem. Without this, player stats reset on each deploy.
- **Free tiers** may have cold-start delays or uptime limits
- **Outbound connections** — ensure the platform allows outbound TCP (RCON) and SFTP connections to your game server

---

## Updating the Bot

Regardless of hosting method, the update process is:

1. **Stop the bot** (pm2 stop / systemctl stop / panel Stop button)
2. **Pull latest code** (`git pull` or upload new files)
3. **Install dependencies** (`npm install` — in case they changed)
4. **Check for new settings** — compare `.env.example` with your `.env`. New keys get sensible defaults, but you may want to customize them.
5. **Start the bot** (pm2 start / systemctl start / panel Start)

> **Data files are preserved** — `data/player-stats.json`, `data/playtime.json`, etc. are never overwritten by updates.

---

## npm Scripts Reference

| Script | Command | Description |
|--------|---------|-------------|
| `npm start` | `node src/index.js` | Production start |
| `npm run dev` | `node --watch src/index.js` | Dev mode (auto-restart on file changes) |
| `npm test` | `node --test test/*.test.js` | Run the test suite |
| `npm run setup` | `node setup.js` | First-run SFTP import |
| `npm run setup:find` | `node setup.js --find` | Explore SFTP directory tree |
| `npm run setup:validate` | `node setup.js --validate` | Validate data against server |
| `npm run setup:local` | `node setup.js --local` | Re-import from local files |
| `npm run deploy-commands` | `node src/deploy-commands.js` | Manual slash command registration |
