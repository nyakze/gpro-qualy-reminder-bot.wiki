# Development

## Architecture

The bot uses Aiogram 3.x with a notification checker running in the background:

### Components

**Main Process:**
- Telegram bot handlers and API polling
- Command and callback routing
- FSM state management for onboarding flows
- Middleware for user profile auto-update

**Checker Loop (Background Task):**
- Monitors race times and sends notifications
- Adaptive check intervals based on race proximity
- Weather data fetching and caching
- Error recovery and retry logic

**FSM (Finite State Machine):**
- In-memory state storage (no Redis required)
- Handles onboarding flow (language → group → timezone)
- Cleans up state after flow completion

### Key Modules

```
bot.py                  → Main application entry point
config.py               → Environment configuration and validation
i18n_setup.py           → Internationalization setup with Fluent
utils.py                → Shared utility functions

gpro_calendar.py        → GPRO API integration and calendar management
  → Fetches race calendar, office data, and weather
  → Caches data in JSON files
  → Handles API authentication and error recovery

timezone_utils.py       → Timezone conversion and fuzzy search
  → Supports city names, abbreviations, and UTC offsets
  → Handles automatic DST changes
  → Uses Geoapify timezone metadata

infra/                  → Infrastructure components
  └── __init__.py
  └── runner.py         → Notification checker with error recovery
  └── signals.py        → Graceful shutdown signal handlers
  └── logging.py        → Structured logging (console + JSON)

middleware/             → Aiogram middleware
  └── user_profile.py   → Auto-update user profile on interactions
  └── rate_limit.py     → Rate limiting with progressive penalties
  └── rate_limit.py     → Rate limiting with progressive penalties

handlers/               → Command and callback handlers
  └── __init__.py       → Router setup and module imports
  └── commands.py       → User commands (/start, /status, /calendar, /next, /settings)
  └── admin_commands.py → Admin commands (/update, /users, /weather, /updatetz, etc.)
  └── onboarding.py     → New user onboarding flow
  └── states.py         → FSM states for onboarding
  └── callbacks/        → Callback query handlers
      └── __init__.py
      └── main_menu.py      → Main menu interactions
      └── notifications.py  → Notification preferences management
      └── race_status.py    → Race status and weather interactions
      └── settings.py       → Settings management

notifications/          → Notification system
  └── __init__.py       → Main module exports
  └── checker.py        → Main notification checking loop
  └── history.py        → Notification history management
  └── timing.py         → Check intervals and timing utilities
  └── validation.py     → Input validation for custom notifications
  └── users/           → User data management
  └── checks/          → Individual notification check functions
  └── senders/         → Notification sending functions
  └── utils/           → Notification utilities

locales/                → i18n translations (12 languages)
  └── gb/              → English (GB)
  └── ru/              → Russian
  └── br/              → Brazilian Portuguese
  └── it/              → Italian
  └── es/              → Spanish
  └── fr/              → French
  └── nl/              → Dutch
  └── bg/              → Bulgarian
  └── cz/              → Czech
  └── in/              → Hindi
  └── ua/              → Ukrainian
  └── pt/              → Portuguese

tests/                 → Pytest test suite (217 tests)
  └── conftest.py      → Shared fixtures and configuration
  └── test_calendar.py  → Calendar parsing and API handling tests
  └── test_timezone_utils.py → Timezone and DST handling tests
  └── test_timing.py   → Notification timing calculation tests
  └── test_utils.py    → Utility function tests
  └── test_validation.py → Input validation tests
```

### Data Flow

```
GPRO API → gpro_calendar.py → race_calendar (in-memory)
                                    ↓
                           gpro_calendar.json (cache)

Telegram → Handlers → Middleware → FSM/Database
                                    ↓
                           users_data.json (persistent)

Checker Loop → Sender → Bot API → Notifications
```

## API Integration

The bot uses GPRO's backend APIs to fetch calendar, office, and practice data:

### GPRO Calendar API

Fetches race calendar data including race dates, track information, and qualifying close times.

```http
GET https://gpro.net/gb/backend/api/v2/Calendar
Authorization: YOUR_GPRO_API_TOKEN
```

**Response format:**

See: https://api.gpro.net/#tag/Season/operation/GetCalendar

**Usage in code:**
```python
from gpro_calendar import fetch_calendar_from_api

calendar_data = await fetch_calendar_from_api()
```

### GPRO Office API

Used for detecting when qualification opens (runs after race completes).

```http
GET https://gpro.net/gb/backend/api/v2/office
Authorization: YOUR_GPRO_API_TOKEN
```

**Response format:**

See: https://api.gpro.net/#tag/Manager-Resources/operation/Office

**Usage in code:**
```python
from gpro_calendar import fetch_office_from_api

office_data = await fetch_office_from_api()
# Check if quali is open for current race
```

### GPRO Practice API

Fetches weather forecast data for upcoming race.

```http
GET https://gpro.net/gb/backend/api/v2/Practice
Authorization: YOUR_GPRO_API_TOKEN
```

**Response format:**

See: https://api.gpro.net/#tag/Race-Preparation/operation/GetPracticeQ1

**Usage in code:**
```python
from gpro_calendar import fetch_weather_from_api

weather_data = await fetch_weather_from_api(race_id)
if weather_data:
    # Store in race_calendar for later use
    race_calendar[race_id]["weather"] = weather_data
```

### GPRO RaceReplay API

Checks if a race has been calculated and replay is available (critical for season finale).

```http
GET https://gpro.net/gb/backend/api/v2/RaceReplay
Authorization: YOUR_GPRO_API_TOKEN
```

**Response format:**

See: https://api.gpro.net/#tag/Race/operation/GetRaceReplay

**Usage in code:**
```python
from gpro_calendar import check_race_replay_api

race_is_calculated = await check_race_replay_api(race_id)
if race_is_calculated:
    # Race replay is now available
```

### Caching

- **Calendar data**: Cached in `gpro_calendar.json` and `next_season_calendar.json`
- **Weather data**: Cached in memory within `race_calendar` dict
- **Cache invalidation**: Manual via `/update` and `/updatetz` commands

### API Token Configuration

Required in `.env` file:
```env
GPRO_API_TOKEN=your_token_here
```

Get your token at: https://app.gpro.net/apiaccess

## Adding Features

### Add New Command

1. Open `handlers/commands.py`
2. Create handler with decorator:
```python
@router.message(Command("mycommand"))
async def cmd_mycommand(message: Message, state: FSMContext, i18n: I18nContext):
    await state.clear()
    # Your logic here
    await message.answer("Response message", parse_mode="HTML")
```
3. Router is already registered in `bot.py`

### Add New Callback Handler

1. Open `handlers/callbacks.py`
2. Create handler with filter:
```python
@router.callback_query(F.data.startswith("myprefix_"))
async def callback_myaction(callback_query: CallbackQuery, state: FSMContext, i18n: I18nContext):
    await callback_query.answer()
    # Your logic here
    await callback_query.message.edit_text("Updated message")
```

### Add New Notification Type

1. Update `notifications/checker.py`:
   - Add timing logic for when to trigger
   - Add to check loop

2. Update `notifications/sender.py`:
   - Create message formatting function
   - Add send logic

3. Update `locales/*/messages.ftl`:
   - Add translation keys for notification text

### Add New Settings Option

1. Open `handlers/callbacks/settings.py`
2. Add button to settings keyboard
3. Create callback handler
4. Update user data schema if needed

## Code Style Guidelines

### Imports
```python
# Stdlib
import logging
from datetime import datetime

# Third-party
from aiogram.types import Message
from aiogram_i18n import I18nContext

# Local
from gpro_calendar import race_calendar
from handlers import router
```

### Type Hints
```python
def format_user_link(user_id: int, username: str | None, first_name: str | None) -> str:
    ...

async def cmd_status(message: Message, bot, state: FSMContext, i18n: I18nContext) -> None:
    ...
```

### Error Handling
```python
try:
    result = await some_api_call()
except SpecificError as e:
    logger.error(f"API error: {e}")
    await message.answer("Error message")
```

### Logging
```python
# Structured logging
log_structured(logging.INFO, "notification sent", user_id=user_id, race_id=race_id)

# Simple logging
logger.info(f"User {user_id} registered")
logger.error(f"Failed to send notification: {e}")
```

## Testing

The project includes a comprehensive pytest test suite with **217+ tests** covering all major functionality.

### Test Organization

```
tests/
├── conftest.py              # Pytest fixtures and configuration
├── test_calendar.py         # Calendar parsing and API handling (30+ tests)
├── test_timezone_utils.py  # Timezone and DST handling (30+ tests)
├── test_timing.py          # Notification timing calculations (20+ tests)
├── test_utils.py           # Utility functions (35+ tests)
└── test_validation.py       # Input validation (35+ tests)
```

### Test Coverage

| Module | Tests | Coverage |
|--------|-------|----------|
| `gpro_calendar.py` | 30+ | Date parsing, race time conversion, calendar serialization, season transitions |
| `timezone_utils.py` | 30+ | Timezone validation, DST transitions, UTC offset parsing, fuzzy search |
| `notifications/timing.py` | 20+ | Check intervals, API check timing, race calendar timing |
| `utils.py` | 35+ | Country/flag formatting, group display, language mapping, user data serialization |
| `notifications/validation.py` | 35+ | Group validation, time input parsing, custom notification validation |
| `test_history.py` | 15+ | Notification history, deduplication, 30-day retention |
| `test_quali_checks.py` | 25+ | Qualification notification checks |
| `test_race_checks.py` | 25+ | Race status and replay checks |
| `test_user_notifications.py` | 25+ | User notification preferences and sending |

### Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run single test file
python -m pytest tests/test_timezone_utils.py -v

# Run single test class
python -m pytest tests/test_validation.py::TestGroupValidation -v

# Run single test
python -m pytest tests/test_validation.py::TestGroupValidation::test_valid_elite_group -v

# Run with coverage
python -m pytest tests/ --cov=.

# Run in background and watch
python -m pytest tests/ -v --tb=short
```

### Test Fixtures

The `conftest.py` provides shared fixtures:

- `sample_race_calendar` - Mock race calendar with 2 races
- `sample_user_data` - Mock user data with 2 users
- `mock_api_response_races` - Mock GPRO API response
- `summer_datetime` / `winter_datetime` - Datetimes for DST testing
- `mock_timezone_search_index` - Mock timezone search data
- `mock_i18n` - Mock i18n context

### Test Categories

#### Calendar Tests (`test_calendar.py`)
- Date parsing (standard, ISO, month names, ordinals, placeholders)
- Race time conversion (CET/CEST to UTC)
- Calendar API response parsing
- Season transition logic
- JSON serialization

#### Timezone Tests (`test_timezone_utils.py`)
- Timezone name validation
- DST transition handling (Northern/Southern hemisphere)
- UTC offset parsing (positive, negative, half-hour)
- Fuzzy timezone search (city names, abbreviations, translated names)
- User timezone conversion

#### Timing Tests (`test_timing.py`)
- Normal/fast check intervals
- API check timing constants
- Time formatting until qualifying
- Race calendar timing functions

#### Utility Tests (`test_utils.py`)
- Country code to flag emoji conversion
- Track name flag formatting
- Group display formatting
- Language code mapping
- User data serialization
- DateTime formatting

#### Validation Tests (`test_validation.py`)
- Group validation (Elite, Master, Pro, Amateur, Rookie with number ranges)
- Time input parsing (hours, minutes, days, combined, Russian, Portuguese, Spanish formats)
- Custom notification hour validation

### Writing New Tests

```python
"""Tests for new module"""

import pytest
import sys
import os

sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

class TestNewFeature:
    """Test class for new feature"""

    def test_feature_behavior(self):
        """Test specific behavior"""
        from module import function

        result = function(input)
        assert result == expected
```

### Manual Testing

```bash
# Run bot in verbose mode
python bot.py -v

# Test notification (admin only)
/weather

# Test calendar update (admin only)
/update
```

### Test Notification Timing

```bash
# Check checker activity
tail -f gpro_bot.log | grep "check\|notification"

# Force specific race test
# Edit gpro_calendar.json to set test times
# Restart bot to load changes
```

### Test Timezone Search

```python
# In Python REPL
from timezone_utils import search_timezone
search_timezone("london")
search_timezone("UTC+3")
search_timezone("EST")
```

## Debugging

### Inspect User Data
```bash
# View specific user
cat users_data.json | jq 'to_entries | .[] | select(.key == "USER_ID")'

# View all users
cat users_data.json | jq '. | length'
cat users_data.json | jq 'keys'

# Count by timezone
cat users_data.json | jq '. | group_by(.timezone) | map({tz: .[0].timezone, count: length})'
```

### Inspect Calendar Data
```bash
# View all races
cat gpro_calendar.json | jq

# View specific race
cat gpro_calendar.json | jq '."1"'

# View race with weather
cat gpro_calendar.json | jq '."1" | .weather'
```

### Check Notification History
```bash
# View notification history (if saved)
cat notify_history.json | jq
```

## Common Patterns

### Build Inline Keyboard
```python
keyboard = InlineKeyboardMarkup(
    inline_keyboard=[
        [InlineKeyboardButton(text="Option 1", callback_data="opt1")],
        [InlineKeyboardButton(text="Option 2", callback_data="opt2")],
    ]
)
await message.answer("Choose:", reply_markup=keyboard)
```

### Send Notification to User
```python
from notifications import send_quali_notification
await send_quali_notification(bot, user_id, race_id, race_data, "48h", i18n)
```

### Get User Data
```python
from notifications import get_user_status
status, was_new = get_user_status(user_id)
```

### Update User Data
```python
from notifications import save_users_data, users_data
users_data[user_id]["setting"] = value
save_users_data()
```

### Format Race Time
```python
from utils import format_race_time
local_time = format_race_time(race_data["quali_close"], user_timezone)
```

## Deployment Notes

### Environment Variables
Required `.env` variables:
- `TELEGRAM_BOT_TOKEN` - From @botfather
- `GPRO_API_TOKEN` - From https://app.gpro.net/apiaccess
- `ADMIN_USER_ID` - Your Telegram ID (comma-separated for multiple)

### Systemd Service
See Self-hosting Guide for systemd service configuration.

### Log Rotation
Settings in `infra/logging.py`:
- `LOG_MAX_BYTES = 1 * 1024 * 1024` (1 MB per file)
- `LOG_BACKUP_COUNT = 5` (5 rotating files)

### No Redis Required
The bot uses in-memory FSM storage. No Redis installation needed.

## Contributing

1. Follow code style guidelines (use `black` and `ruff`)
2. Add type hints to new functions
3. Log appropriately (INFO for normal ops, ERROR for failures)
4. Test changes thoroughly
5. Update translations if UI changes
