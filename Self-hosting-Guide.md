# Self-hosting Guide

## Quick Start

```bash
git clone https://github.com/nyakze/gpro-qualy-reminder-bot.git
cd gpro-qualy-reminder-bot
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
cp .env.example .env
# Edit .env with TELEGRAM_BOT_TOKEN, GPRO_API_TOKEN, and ADMIN_USER_ID
python bot.py
```

## Tech Stack

- Python 3.12+ with Aiogram 3.x
- GPRO API (authentication required)
- `python-dotenv` for `TELEGRAM_BOT_TOKEN`
- `zoneinfo` (built-in) for timezone handling with automatic DST
- `rapidfuzz` for fuzzy timezone search
- `asyncio` for concurrent notifications

## Configuration

**.env** (create from `.env.example`):
```env
TELEGRAM_BOT_TOKEN=your_bot_token_here # get it from @botfather
GPRO_API_TOKEN=your_gpro_api_token # get it here https://app.gpro.net/apiaccess
ADMIN_USER_ID=your_telegram_id # to use admin commands
```

## File Structure

```
gpro-qualy-reminder-bot/
├── bot.py                      # Main Aiogram bot entry point
├── config.py                   # Environment configuration
├── i18n_setup.py               # i18n middleware setup
├── utils.py                    # Shared utilities (flags, formatting)
├── gpro_calendar.py            # GPRO API integration & caching
├── timezone_utils.py           # Timezone conversion & search
├── AGENTS.md                   # Architecture docs for AI assistance
├── infra/                      # Bot infrastructure (logging, signals, runner)
│   ├── __init__.py
│   ├── logging.py              # JSON logging setup
│   ├── signals.py              # Shutdown & signal handlers
│   └── runner.py               # Notification checker with recovery
├── middleware/                 # Aiogram middleware
│   ├── user_profile.py         # Auto-update user profile on interactions
│   └── rate_limit.py           # Rate limiting with progressive penalties
├── handlers/                   # Command & callback handlers
│   ├── __init__.py            # Router initialization
│   ├── commands.py            # User commands (/start, /status, /calendar, /notify)
│   ├── admin_commands.py      # Admin commands (/update, /users, /weather, etc.)
│   ├── callbacks.py           # Button interaction handlers
│   ├── states.py              # FSM state handlers
│   └── onboarding.py          # New user onboarding flow
├── notifications/              # Notification system
│   ├── __init__.py            # Module exports
│   ├── user_data.py           # User data persistence
│   ├── validation.py          # Custom notification validation
│   ├── sender.py              # Notification sending functions
│   ├── checker.py             # Main notification loop
│   ├── history.py             # Notification history management
│   ├── timing.py              # Check intervals and timing utilities
│   ├── users/                 # User data management
│   ├── checks/                # Individual notification check functions
│   ├── senders/               # Notification sending functions
│   └── utils/                 # Notification utilities
├── locales/                    # i18n translations (12 languages)
│   └── {gb,ru,br,it,es,fr,nl,bg,cz,in,ua,pt}/messages.ftl
├── requirements.txt            # Python dependencies
├── .env.example               # Rename to .env and fill in your data
├── timezone-info.json         # Timezone metadata (auto-downloaded)
├── users_data.json            # User settings (auto-generated)
├── gpro_calendar.json         # Current season calendar cache (auto-generated)
├── next_season_calendar.json  # Next season calendar cache (auto-generated)
├── notify_history.json        # Notification history (auto-generated)
└── .gitignore                 # Git ignore rules
```

## Deployment (Ubuntu/Systemd)

```bash
sudo tee /etc/systemd/system/gpro.service > /dev/null <<EOF
[Unit]
Description=GPRO Telegram Bot
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/gpro-qualy-reminder-bot
Environment=PATH=/home/ubuntu/gpro-qualy-reminder-bot/venv/bin
ExecStart=/home/ubuntu/gpro/venv/bin/python bot.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable gpro
sudo systemctl start gpro
sudo journalctl -u gpro -f --output=cat
```

## Development

### Environment Setup

```bash
python -m venv venv
source venv/bin/activate
cp .env.example .env
pip install -r requirements.txt
```

### Running the Bot

```bash
# Run bot (main entry point)
python bot.py

# Run with debug logging
python bot.py -v

# Kill existing process
pkill -f bot.py

# Check if bot is running
pgrep -f bot.py
ps aux | grep bot.py

# Format and lint
black .
ruff check --fix .

# View logs
tail -f gpro_bot.log
journalctl -u gpro -f --output=cat  # if deployed
```

### Admin Commands (in Telegram bot)

```bash
/update        # Update calendar
/update soft   # Soft update (preserve user quali status)
/updatetz      # Update timezone data
/weather       # Fetch weather
/weather force # Force weather refresh
/users         # List users
/user USER_ID  # View user details
/userstats     # User statistics
/deleteuser ID # Delete user
/welcomealert  # Toggle new user notifications
/backup        # Backup settings
```

### Testing Commands

```bash
/notify        # Send test notification (any user can use for testing)
```

**Note:** The project includes 217+ pytest tests covering all major functionality.

## Data Files

The bot creates several JSON files for storing data:

### `users_data.json`
Contains all user settings and preferences:
- User ID (key)
- Language settings (ui_lang, gpro_lang)
- Timezone
- Group number
- Website mode (classic/app)
- Notification preferences
- Custom notification times
- Active snoozes
- Qualification completion status

**File format:**
```json
{
  "123456789": {
    "ui_lang": "gb",
    "gpro_lang": "pi",
    "timezone": "Europe/London",
    "group": "R42",
    "website_mode": "classic",
    "notifications": {
      "72h": true,
      "48h": true,
      "24h": true,
      "2h": true,
      "10min": true,
      "opens_soon": true,
      "quali_results": true,
      "race_replay": true,
      "race_live": true,
      "race_results": true,
      "new_season_reminder": true

    },
    "custom_notifications": [
      {"hours_before": 20, "enabled": true}
    ],
    "active_snoozes": {...},
    "completed_quali": 5
  }
   }
```

### `gpro_calendar.json`
Current season race calendar cache:
- Race data for all 17 races
- Qualifying close times
- Weather forecasts (when available)
- Track information

**File format:**
```json
{
 "1": {
    "quali_close": "2026-01-17T17:30:00",
    "track": "Barcelona GP (Spain)",
    "date": "2026-01-17T19:00:00",
    "group": "Pro",
    "weather": {
      "q1Weather": "Cloudy",
      "q1WeatherTransl": "Cloudy",
      "q1Temp": 44,
      "q1Hum": 71,
      "q2Weather": "Partially Cloudy",
      "q2WeatherTransl": "Partially cloudy",
      "q2Temp": 44,
      "q2Hum": 62,
      "raceQ1TempLow": 44,
      "raceQ1TempHigh": 49,
      "raceQ1HumLow": 61,
      "raceQ1HumHigh": 70,
      "raceQ1RainPLow": 0,
      "raceQ1RainPHigh": 0,
      "raceQ2TempLow": 45,
      "raceQ2TempHigh": 48,
      "raceQ2HumLow": 59,
      "raceQ2HumHigh": 66,
      "raceQ2RainPLow": 10,
      "raceQ2RainPHigh": 20,
      "raceQ3TempLow": 44,
      "raceQ3TempHigh": 48,
      "raceQ3HumLow": 56,
      "raceQ3HumHigh": 64,
      "raceQ3RainPLow": 0,
      "raceQ3RainPHigh": 0,
      "raceQ4TempLow": 43,
      "raceQ4TempHigh": 47,
      "raceQ4HumLow": 55,
      "raceQ4HumHigh": 62,
      "raceQ4RainPLow": 20,
      "raceQ4RainPHigh": 40
    }
}
```

### `next_season_calendar.json`
Next season calendar (when published by GPRO) - same format as `gpro_calendar.json`

### `timezone-info.json`
Timezone metadata for fuzzy search (downloaded from Geoapify)
- IANA timezone identifiers
- City names in multiple languages
- UTC offset rules

**Note:** This file should be committed to the repository for offline functionality.

## Backup Recommendations

The bot includes an automatic dual backup system. Internal backups can be disabled via `CLASSIC_BACKUP_ENABLED=false` in config.py to prevent redundancy if you use external cron-based backups.

### Dual Backup System

The bot includes an automatic dual backup system:
- **Telegram Backup**: Sends `users_data.json` to admins who enabled it (Sunday 2AM UTC)
- **Classic Backup**: Creates local backup files in `backup/` folder (Thursday 2AM UTC)

Both backups only handle `users_data.json` (other files can be restored from API).

### Backup Configuration

#### Telegram Backup (Per-Admin)
Each admin can enable/disable Telegram backups independently via `/backup` menu:
- Default: OFF for each admin
- Enable with the "Telegram Backup: Enable" button in `/backup` menu
- Backup is sent Sunday 2AM UTC to enabled admins

#### Classic Backup Configuration
Edit `config.py` to change backup parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `CLASSIC_BACKUP_ENABLED` | `true` | Enable/disable classic backups |
| `CLASSIC_BACKUP_DAY` | `3` (Thursday) | Day of week (0=Monday, 6=Sunday) or `None` for daily |
| `BACKUP_HOUR` | `2` AM | Hour of day in UTC (0-23) |
| `CLASSIC_BACKUP_RETENTION_COUNT` | `4` | Number of backups to keep |

To change classic backup to daily, set `CLASSIC_BACKUP_DAY=None` in your `.env` file:
```bash
# In .env file - for DAILY classic backups:
CLASSIC_BACKUP_DAY=None  # Run every day
# Or set to specific day: 0=Monday, 1=Tuesday, ..., 6=Sunday
```

For daily Telegram backups, set `TELEGRAM_BACKUP_DAY=None` in your `.env` file:
```bash
# In .env file:
TELEGRAM_BACKUP_DAY=None  # Daily telegram backups
CLASSIC_BACKUP_ENABLED=true # Enable/disable classic backup
```

Note: Both `CLASSIC_BACKUP_DAY` and `TELEGRAM_BACKUP_DAY` can be set in `.env` file. Set to `None` for daily backups, or 0-6 for specific days.

### External Cron-Based Backups (Alternative)

Set up cron to backup data files externally instead of using internal backups:

```bash
# Backup daily at 2 AM
0 2 * * * tar -czf /backups/gpro-bot-$(date +\%Y\%m\%d).tar.gz /home/ubuntu/gpro-qualy-reminder-bot/*.json
```

To disable internal backups when using cron:
```bash
# Add to .env file:
CLASSIC_BACKUP_ENABLED=false
```

This prevents redundancy with cron-based backups.

### Manual Backup
```bash
# Backup all data files
cp users_data.json users_data.json.backup
cp gpro_calendar.json gpro_calendar.json.backup
cp next_season_calendar.json next_season_calendar.json.backup
```

### Cloud Backup
Consider syncing backup files to cloud storage:
- AWS S3 / Backblaze B2
- Google Drive / Dropbox
- Your backup server

## Troubleshooting

### Bot Won't Start

**Error: `ModuleNotFoundError` or `ImportError`**
```bash
# Solution: Install dependencies
source venv/bin/activate
pip install -r requirements.txt
```

**Error: `TELEGRAM_BOT_TOKEN not found`**
```bash
# Solution: Create .env file
cp .env.example .env
# Edit .env with your tokens
nano .env
```

**Error: Bot doesn't respond**
```bash
# Check if bot is running
ps aux | grep bot.py

# Check logs
tail -f gpro_bot.log

# Restart bot
pkill -f bot.py
python bot.py
```

### Notifications Not Sending

**Check if notification checker is running:**
```bash
# Look for checker activity in logs
tail -f gpro_bot.log | grep -i "check\|notification"
```

**Verify user notification settings:**
```bash
# Check user data
cat users_data.json | jq 'to_entries | .[] | select(.key == "USER_ID")'
```

**Check race calendar:**
```bash
# Verify calendar data exists
cat gpro_calendar.json | jq '. | length'
```

### Weather Not Fetching

**Test weather fetch:**
```bash
# Send /weather command in Telegram (admin only)
# Or check logs for weather errors
tail -f gpro_bot.log | grep -i "weather"
```

**Verify GPRO API token:**
```bash
# Check .env file
cat .env | grep GPRO_API_TOKEN
```

### Timezone Search Not Working

**Update timezone data:**
```bash
# Send /updatetz command in Telegram (admin only)
# Or manually run
python -c "from timezone_utils import download_timezone_data, load_timezone_search_index; import asyncio; asyncio.run(download_timezone_data()); load_timezone_search_index()"
```

### High Memory Usage

**Restart bot:**
```bash
pkill -f bot.py
python bot.py
```

**Check user count:**
```bash
cat users_data.json | jq '. | length'
```

### Race Calendar Outdated

**Update calendar:**
```bash
# Send /update command in Telegram (admin only)
# Or check if API token is valid
curl -H "Authorization: YOUR_TOKEN" https://gpro.net/gb/backend/api/v2/Calendar
```

## Updating Calendar and Timezone Data

### Calendar Updates
```bash
# Via Telegram (recommended)
/update          # Update calendar
/update soft     # Soft update (preserve user quali status)
```

### Timezone Data
```bash
# Via Telegram
/updatetz        # Download and rebuild timezone search index
```

### Manual Updates
```python
# In Python REPL
import asyncio
from gpro_calendar import update_calendar
asyncio.run(update_calendar())

from timezone_utils import download_timezone_data, load_timezone_search_index
asyncio.run(download_timezone_data())
load_timezone_search_index()
```

## Monitoring

### Health Check Script
```bash
#!/bin/bash
# gpro-healthcheck.sh

# Check if bot process is running
if pgrep -f "bot.py" > /dev/null; then
    echo "✅ Bot process running"
else
    echo "❌ Bot process NOT running"
    exit 1
fi

# Check log file
if [ -f "gpro_bot.log" ]; then
    echo "✅ Log file exists"
    echo "📊 Log size: $(du -h gpro_bot.log | cut -f1)"
else
    echo "❌ Log file missing"
fi

# Check data files
for file in users_data.json gpro_calendar.json; do
    if [ -f "$file" ]; then
        echo "✅ $file exists ($(du -h $file | cut -f1))"
    else
        echo "❌ $file missing"
    fi
done
```

### View Recent Activity
```bash
# Recent notifications
tail -f gpro_bot.log | grep "notification sent"

# New users
tail -f gpro_bot.log | grep "NEW user"

# Errors
tail -f gpro_bot.log | grep "\[ERR\]"
```

The bot uses dual logging:
- **Console**: Human-readable colored output with timestamps
- **File**: JSON format for parsing/analysis

### Rate Limiting
The bot includes rate limiting middleware to prevent Telegram API rate limits:
- Initial tier: 15 requests per minute
- After exceeding: 10 requests per minute
- After second violation: 5 requests per minute
- State is persisted in `users_data.json`

```bash
python bot.py           # INFO level and above in console
python bot.py -v        # DEBUG level and above in console
```

Console output example:
```
╔════════════════════════════════════════════════════════╗
║                 GPRO Bot - Starting...                 ║
╠════════════════════════════════════════════════════════╣
║           Users:   4 │ Races: 17 │ Admins:  2          ║
║            Timezones:598 │ i18n: 12 languages          ║
╚════════════════════════════════════════════════════════╝

📊 Log file: /home/ubuntu/gproa/gpro_bot.log (0.1 MB)
📊 Log rotation: 1 MB per file, 5 backups

[18:10:00] [INF] Starting GPRO Bot
[18:10:00] [WRN] Timezone search index not available
[18:10:00] [ERR] Failed to send notification to user 12345: timeout
```

Log rotation settings are defined in `infra/logging.py`:
- `LOG_MAX_BYTES`: 1 MB
- `LOG_BACKUP_COUNT`: 5 files
