# Web Panel

Browser-based admin dashboard with Discord OAuth authentication and role-based access control. Accessible at `http://your-server:WEB_MAP_PORT`.

## Setup

### Requirements

- `WEB_MAP_PORT` set in `.env` (e.g., `3000`)
- `DISCORD_OAUTH_SECRET` from the Discord Developer Portal (OAuth2 → Client Secret)
- `WEB_MAP_CALLBACK_URL` set to `http://your-ip:port/auth/callback`

### Discord Developer Portal

1. Go to your application in the [Developer Portal](https://discord.com/developers/applications)
2. Navigate to **OAuth2**
3. Copy the **Client Secret** → set as `DISCORD_OAUTH_SECRET`
4. Under **Redirects**, add your callback URL:
   - Development: `http://localhost:3000/auth/callback`
   - Production: `https://panel.yourdomain.com/auth/callback`

### Production (HTTPS)

For production, use a reverse proxy (nginx, Caddy) to terminate TLS:

```nginx
server {
    listen 443 ssl;
    server_name panel.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/panel.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Update `.env`:
```env
WEB_MAP_CALLBACK_URL=https://panel.yourdomain.com/auth/callback
```

---

## Authentication

### Access Tiers

The web panel uses a four-tier RBAC system based on Discord roles:

| Tier | Level | Who |
|---|---|---|
| **Public** | 0 | Not logged in. Sees only the landing page. |
| **Survivor** | 1 | Any Discord guild member (or specific roles via `WEB_PANEL_SURVIVOR_ROLES`). |
| **Mod** | 2 | Users with roles listed in `WEB_PANEL_MOD_ROLES`. |
| **Admin** | 3 | Users with Discord Administrator permission, or roles listed in `WEB_PANEL_ADMIN_ROLES`. |

### Tier Resolution

When a user logs in:

1. Bot checks if the user is a member of the configured Discord guild
2. Checks for Discord Administrator permission → **admin**
3. Checks for roles in `WEB_PANEL_ADMIN_ROLES` → **admin**
4. Checks for roles in `WEB_PANEL_MOD_ROLES` → **mod**
5. Checks for roles in `WEB_PANEL_SURVIVOR_ROLES` → **survivor**
6. If no survivor roles are configured, any guild member → **survivor**
7. Otherwise → **public**

Highest matching tier wins.

### Role Configuration

```env
# Comma-separated Discord role IDs
WEB_PANEL_SURVIVOR_ROLES=123456789,987654321
WEB_PANEL_MOD_ROLES=111222333
WEB_PANEL_ADMIN_ROLES=444555666
```

Leave survivor roles empty to give all guild members survivor access.

### Session Security

- HMAC-SHA256 signed session cookies (`hmz_session`)
- 24-hour session TTL
- CSRF state parameter on OAuth login flow
- In-memory session store (sessions don't survive bot restarts unless `WEB_MAP_SESSION_SECRET` is set)
- Security headers: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection

---

## Landing Page (Public)

Visible to everyone without logging in. Shows:

- Server online/offline status
- Player count
- World info (day, season, weather)
- Connect address and port
- Difficulty schedule (if server scheduler is enabled)
- Multi-server cards (if multiple servers are configured)
- "Sign in with Discord" button

---

## Dashboard (Survivor)

Overview of server state with auto-refresh (30s).

### Server Stats
- Online status, player count
- Total registered players
- Events today (from activity_log)
- Chat messages today (from chat_log)

### Difficulty Schedule
Current and upcoming difficulty profile schedule with timings (when server scheduler is enabled).

### Resource Monitoring
CPU, RAM, and disk usage when panel API or SSH monitoring is configured.

### Recent Activity Feed
Latest activity events with type icons and timestamps.

### Recent Chat
Latest chat messages with player names and direction indicators.

---

## Live Map (Mod)

Interactive Leaflet map with real-time entity positions. Auto-refreshes every 15 seconds.

### Layers

All layers are toggleable via the layer control:

| Layer | Contents |
|---|---|
| **Players** | Player markers with names, online status indicators |
| **Structures** | All buildings placed on the map |
| **Vehicles** | Vehicle positions with type and fuel level |
| **Containers** | Container positions with item counts |
| **Companions** | Tamed companions |
| **Dead Bodies** | Backpack/body locations |
| **AI Entities** | Zombie, animal, bandit positions (from save data) |

### Features
- Search bar for finding players by name
- Toggle to show/hide offline players
- Player sidebar with clickable names
- Click any marker for a detail popup
- Coordinate display on hover

## Timeline (Mod)

Historical playback system for reviewing past server state. Fetches snapshots from the database and allows scrubbing through time.

### Controls
- Time slider for scrubbing
- Play/pause button
- Step forward/backward
- Playback speed control (1x, 2x, 5x, 10x)

### Layers
- Players (position trails over time)
- Zombies
- Animals
- Bandits
- Vehicles
- Structures
- Companions
- Backpacks/bodies
- Death markers

Snapshots are recorded periodically by the snapshot service and stored in the `timeline_*` database tables.

---

## Players (Survivor)

Searchable, sortable player table.

### Table Columns
- Online status indicator
- Player name
- Kills (zombie, animal, bandit, PvP)
- Total playtime
- Last seen timestamp
- Days survived

Online players are sorted to the top by default.

### Player Detail Modal

Click any player for a full stat modal:

- **Vitals** — HP, hunger, thirst, stamina, immunity (with progress bars)
- **Inventory** — Equipment, quickslots, pockets, backpack. Each item shows name, durability, ammo, attachments in a hover popup.
- **Skills** — All 21 skills with level and XP progress bars
- **Perks** — Profession and unlocked perks
- **Recipes** — Crafting and building recipes
- **Afflictions** — Current status effects and conditions
- **Challenges** — Progress on all 49 challenges
- **Coordinates** — Map position (admin only)
- **Clan** — Clan membership and role

### Item Fingerprint Integration

Items in the player's inventory link to the item tracking system. Click an item to see its movement history (where it came from, who had it before).

---

## Clans (Survivor)

Overview of all clans on the server.

### Stats Bar
- Total clans
- Players in clans
- Largest clan
- Online clan members

### Clan Cards

Grid of cards showing:
- Clan name
- Member list with online indicators
- Total kill count across members
- Online member count

Searchable by clan name. Sortable by member count, name, online count, kills.

---

## Activity (Survivor)

Filterable event stream from the `activity_log` database table.

### Event Types
All 11 tracked event types, individually filterable:
- Player connect / disconnect
- Player death (all causes)
- PvP kill
- Player build
- Container loot
- Raid damage
- Building destroyed
- Damage taken
- Admin access
- Anticheat flag

### Filters
- Event type toggles (click to enable/disable each type)
- Player name search
- Date picker

### Pagination
Results are paginated with configurable page size. Events show:
- Timestamp
- Event type icon
- Player name
- Event details
- Target information (for PvP, raids, etc.)

---

## Chat (Survivor)

Full chat log from the `chat_log` database table.

### Features
- Real-time auto-refresh (8s)
- Direction indicators (inbound = from game, outbound = from Discord)
- Player names with timestamps
- Admin message styling
- **Send messages** (mod+ only) — type a message to send to the game server via RCON

---

## Items (Admin)

Item fingerprint tracking system. Every unique item instance is tracked across the server.

### Views
- **All items** — Combined view of instances and groups
- **Instances** — Unique items tracked by fingerprint (hash of item + durability + ammo + attachments)
- **Groups** — Fungible items (identical fingerprints) tracked as counted groups
- **Movements** — Item movement history

### Search
Search by item name, player name, or location.

### Item Detail Modal

Click any item to see:
- Item properties (name, durability, ammo, attachments)
- Current location (player inventory, container, world)
- Full movement chain — provenance history showing every time the item changed hands or location, with timestamps and attributed players

---

## Console (Admin)

RCON terminal for sending commands directly to the game server.

### Features
- Command input with send button
- Command helper dropdown with common commands:
  - `info` — Server information
  - `Players` — Player list
  - `save` — Force save
  - `say <message>` — Server message
  - `kick <steamid>` — Kick player
  - `ban <steamid>` — Ban player
- Command history (up/down arrows)
- Clear button
- Output display with timestamps

### Rate Limiting
10 commands per 10 seconds per user.

### Blocked Commands
Same as the `/rcon` slash command: `shutdown`, `quit`, `exit`, `restartnow`, `quickrestart`, `cancelrestart`, `destroyall`, `destroy_all`, `wipe`, `reset`.

---

## Settings (Admin)

Game server settings editor. Reads and writes `GameServerSettings.ini` via SFTP.

### Features
- All server settings grouped by category
- Search/filter settings by name
- Save button with change detection (highlights modified values)
- Descriptions for each setting from the game's setting definitions

### Blocked Settings
For security, these settings cannot be modified through the web panel:
- `AdminPass`
- `RCONPass`
- `Password`
- `RConPort`
- `RCONEnabled`

### Environment Editor
Also provides access to `.env` bot configuration. Sensitive values (tokens, passwords) are masked. `ENV_SCHEMA_VERSION` cannot be modified.

### Rate Limiting
5 saves per 30 seconds.

---

## Controls (Admin)

Server power management and operations.

### Power Controls
- **Start** — Start the game server
- **Stop** — Gracefully stop the game server
- **Restart** — Restart the game server
- **Kill** — Force-kill the process (emergency only)

Power controls work through the Pterodactyl Panel API or Docker, depending on your setup.

### Backups
- List existing backups with timestamps and sizes
- Create new backups with optional names

### Quick Commands
- Server info
- Player list
- Force save

### Action Log
Recent actions performed through the controls tab with timestamps and results.

### Rate Limiting
3 power actions per 30 seconds.

---

## Database (Admin)

Raw database browser for querying the SQLite database.

### Table Browser
- Select any database table from a dropdown
- Browse rows with search and pagination
- Column information and row counts

### SQL Query Mode
Execute raw SELECT queries against the database (read-only). Maximum 1,000 rows returned.

### Rate Limiting
5 queries per 10 seconds.

---

## Anticheat (Admin)

Anticheat flag browser for reviewing detected anomalies. Requires the anticheat module.

### Flag Browser
- Filterable by status (open, confirmed, dismissed, whitelisted)
- Filterable by severity (info, low, medium, high, critical)
- Filterable by player (SteamID) and detector type
- Pagination

### Flag Actions
- **Confirm** — Mark a flag as a confirmed cheat
- **Dismiss** — Mark as false positive
- **Whitelist** — Whitelist the player for this detector

### Player Risk Scores
Overview of all players with their calculated risk scores.

### Summary
Quick counts: open flags, confirmed, dismissed, total.

---

## API Reference

All endpoints are prefixed with `/api`. Rate limits are per-IP.

### Public

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/landing` | Server status for landing page |

### Authentication

| Method | Path | Description |
|---|---|---|
| `GET` | `/auth/login` | Start Discord OAuth flow |
| `GET` | `/auth/callback` | OAuth callback |
| `GET` | `/auth/logout` | Destroy session |
| `GET` | `/auth/me` | Current session info |
| `GET` | `/auth/refresh` | Re-check guild membership |

### Survivor (Tier 1)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/servers` | List configured servers |
| `GET` | `/api/panel/players` | All player data (positions, stats, inventory) |
| `GET` | `/api/panel/players/:steamId` | Single player detail |
| `GET` | `/api/panel/rcon-players` | Online player list from RCON |
| `GET` | `/api/panel/status` | Server status (RCON + resources) |
| `GET` | `/api/panel/quick-stats` | Summary stats (players, events, chats today) |
| `GET` | `/api/panel/activity` | Activity feed (filterable, paginated) |
| `GET` | `/api/panel/activity/trends` | Activity trends (by type, hourly, daily, top actors) |
| `GET` | `/api/panel/clans` | All clans |
| `GET` | `/api/panel/mapdata` | World entities with map coordinates |
| `GET` | `/api/panel/items/lookup` | Item instance/group lookup |
| `GET` | `/api/panel/reference/:type` | Game reference data lookup |
| `GET` | `/api/panel/chat` | Chat log (searchable) |
| `GET` | `/api/panel/schedule` | Scheduler status |
| `GET` | `/api/timeline/range` | Timeline snapshot time range |
| `GET` | `/api/timeline/snapshots` | Snapshot list |
| `GET` | `/api/timeline/snapshot/:id` | Full snapshot data |
| `GET` | `/api/timeline/player-trail` | Player position history |
| `GET` | `/api/timeline/ai/population` | AI population over time |
| `GET` | `/api/timeline/deaths/recent` | Recent deaths with coordinates |
| `GET` | `/api/timeline/deaths/breakdown` | Death cause statistics |

### Mod (Tier 2)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/admin/kick` | Kick player by SteamID |
| `POST` | `/api/panel/chat/send` | Send in-game message via RCON |
| `POST` | `/api/panel/refresh-snapshot` | Force save + re-poll + snapshot |

### Admin (Tier 3)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/panel/all-entity-positions` | Raw entity positions for calibration |
| `GET/POST` | `/api/calibration` | Get/set map calibration |
| `POST` | `/api/calibration/from-points` | Calibrate from reference points |
| `POST` | `/api/admin/ban` | Ban player by SteamID |
| `GET` | `/api/panel/db/tables` | Database table list with schema |
| `POST` | `/api/panel/db/query` | Execute SQL query (SELECT only) |
| `GET` | `/api/panel/db/browse/:table` | Browse database table |
| `GET` | `/api/panel/items` | All item instances/groups |
| `GET` | `/api/panel/items/:id/movements` | Item movement history |
| `GET` | `/api/panel/items/groups/:id` | Item group detail |
| `GET` | `/api/panel/items/movements/recent` | Recent item movements |
| `POST` | `/api/panel/rcon` | Execute RCON command |
| `POST` | `/api/panel/power` | Server power control |
| `GET` | `/api/panel/backups` | List backups |
| `GET` | `/api/panel/settings` | Read game server settings |
| `POST` | `/api/panel/settings` | Write game server settings |
| `GET` | `/api/panel/env` | Read .env configuration |
| `POST` | `/api/panel/env` | Write .env keys |
| `GET` | `/api/panel/anticheat/flags` | Anticheat flags |
| `GET` | `/api/panel/anticheat/risk-scores` | Player risk scores |
| `POST` | `/api/panel/anticheat/flags/:id/review` | Review anticheat flag |
| `GET` | `/api/panel/anticheat/summary` | Anticheat summary counts |
