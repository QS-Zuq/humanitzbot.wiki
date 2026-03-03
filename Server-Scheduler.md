# Server Scheduler

Automated server restarts at configured times, with optional difficulty profile rotation. Each restart can apply a different set of GameServerSettings.ini overrides, letting you cycle between difficulty presets throughout the day.

## Basic Setup — Timed Restarts

At minimum, you need restart times:

```env
ENABLE_SERVER_SCHEDULER=true
RESTART_TIMES=06:00,18:00
RESTART_DELAY=10
```

This restarts the server at 06:00 and 18:00 (in `BOT_TIMEZONE`) with a 10-minute warning countdown. Players see a chat announcement with the countdown.

### Restart Method

The scheduler needs a way to restart the game server:

**Docker** (recommended for containerized servers):
```env
DOCKER_CONTAINER=hzserver
```
Uses `docker exec -u linuxgsm <container> /app/hzserver restart` for graceful LinuxGSM restarts inside the container. Falls back to `docker stop && docker start` if LinuxGSM fails.

**Pterodactyl Panel API** (for hosted servers):
```env
PANEL_SERVER_URL=https://games.host.com/server/abc123
PANEL_API_KEY=your_api_key
```
Uses the panel's power endpoint to restart.

## Difficulty Profiles

Profiles let you apply different server settings on each restart. Define profiles as named JSON objects in `RESTART_PROFILES`, and the scheduler cycles through them.

### How Profiles Work

A profile is a set of GameServerSettings.ini key-value overrides. When a restart runs with a profile, the scheduler:

1. Edits `GameServerSettings.ini` via SFTP with the profile's settings
2. Announces the profile name and upcoming changes
3. Runs the countdown
4. Restarts the server

### Configuration

```env
RESTART_TIMES=06:00,14:00,22:00
RESTART_PROFILES=easy,normal,hard
RESTART_ROTATE_DAILY=true
```

Define each profile in `.env` using the pattern `RESTART_PROFILE_<NAME>` as a JSON map of INI keys:

```env
RESTART_PROFILE_EASY={"ZombieDiffHealth":"1","ZombieDiffDamage":"1","ZombieAmountMulti":"0.5"}
RESTART_PROFILE_NORMAL={"ZombieDiffHealth":"2","ZombieDiffDamage":"2","ZombieAmountMulti":"1"}
RESTART_PROFILE_HARD={"ZombieDiffHealth":"3","ZombieDiffDamage":"3","ZombieAmountMulti":"1.5"}
```

The profile names in `RESTART_PROFILES` are cycled in order. With `RESTART_ROTATE_DAILY=true`, the starting profile shifts by one each day, so the same time slot doesn't always get the same profile.

### Example: Two Profiles

With two restart times and two profiles:

```env
RESTART_TIMES=08:00,20:00
RESTART_PROFILES=relaxed,intense
```

- **Day 1:** 08:00 → relaxed, 20:00 → intense
- **Day 2:** 08:00 → intense, 20:00 → relaxed
- **Day 3:** 08:00 → relaxed, 20:00 → intense
- ...and so on

### Example: Three Profiles

With three restart times and three profiles, every 8-hour window gets a different difficulty:

```env
RESTART_TIMES=01:00,09:00,17:00
RESTART_PROFILES=calm,moderate,extreme
```

Each profile can override any GameServerSettings.ini key. Common settings to vary:

| Setting | What It Controls |
|---|---|
| `ZombieDifficulty` | Zombie health/damage multiplier |
| `ZombieSpawns` | Zombie spawn rate |
| `ZombieSpeed` | Zombie movement speed |
| `NightZombieSpeed` | Zombie speed at night |
| `ZombieAttackDamage` | Zombie attack damage |
| `ZombieHealth` | Zombie health |
| `BanditDifficulty` | Bandit health/damage |
| `VitalDrain` | How fast hunger/thirst decrease |
| `LootRespawn` | How quickly loot respawns |
| `OnDeath` | Death penalty (0=drop all, 1=drop backpack, 2=keep all) |
| `WeaponBreak` | Weapon durability rate |
| `FoodDecay` | Food decay speed |

### Discord Announcements

The scheduler posts to the chat/admin channel:
- Profile name and description when it activates
- Countdown messages (10 min, 5 min, 1 min)
- Restart notification

The server status embed shows the current difficulty schedule with times and profile names.

## Combining with PvP Scheduler

The server scheduler and PvP scheduler work independently. If both are enabled:

- Server scheduler handles restarts and difficulty profiles
- PvP scheduler handles PvP on/off windows

If a PvP transition coincides with a scheduled restart, the PvP scheduler's settings are applied alongside the profile's settings. PvP settings take priority for overlapping keys.

## Configuration Reference

| Key | Default | Description |
|---|---|---|
| `ENABLE_SERVER_SCHEDULER` | `false` | Enable the scheduler |
| `RESTART_TIMES` | — | Comma-separated HH:MM restart times in `BOT_TIMEZONE` |
| `RESTART_DELAY` | `10` | Countdown minutes before each restart |
| `RESTART_PROFILES` | — | Comma-separated profile names to cycle |
| `RESTART_ROTATE_DAILY` | `true` | Shift profile rotation each day |
| `DOCKER_CONTAINER` | — | Docker container name for restart commands |
| `PANEL_SERVER_URL` | — | Pterodactyl panel URL for restart commands |
| `PANEL_API_KEY` | — | Pterodactyl panel API key |

## Troubleshooting

### Restarts not happening
- Check `ENABLE_SERVER_SCHEDULER=true`
- Verify `RESTART_TIMES` format is `HH:MM,HH:MM`
- Check `BOT_TIMEZONE` is correct
- Ensure the bot has a restart method (Docker container or panel API)

### Wrong profile applied
- Check `RESTART_PROFILES` order matches your intent
- `RESTART_ROTATE_DAILY=true` shifts the starting index each day. Set to `false` for fixed ordering.

### Settings not changing
- Profile settings require SFTP to edit `GameServerSettings.ini`
- Verify SFTP credentials are working
- Check the bot logs for SFTP write errors
