# User Guide

## How Notifications Work

The bot automatically sends notifications for GPRO qualification deadlines:

### Automatic Notifications
- **3d before qualifying closes** - Early reminder
- **2d before qualifying closes** - Mid-race reminder
- **1d before qualifying closes** - Final day reminder
- **2h before qualifying closes** - Urgent reminder
- **10min before qualifying closes** - Last chance reminder
- **Qualifying opens** - Notification when qualification becomes available
- **Race live** - Notification when the race goes live (6-minute window)
- **Race replay** - Notification when race replay is available
- **Race results** - Notification when official results are available
- **New season reminder** - Notification when a new season calendar is published

### Weather Forecast
When qualifying opens, the bot automatically fetches weather data for:
- Practice / Q1
- Q2 / Start
- Race quarters (RaceQ1, RaceQ2, RaceQ3, RaceQ4)

The weather data is cached to minimize API calls.

## Configuring Notifications

Use the `/settings` command to configure your notification preferences:

1. Open the bot and type `/settings`
2. Tap **"🔔 Notifications"** to see all notification types
3. Toggle individual notifications on/off
4. Use **"Back"** to return to settings menu

### Custom Notification Times
You can set up to 2 custom notification times (20m to 70h before qualifying closes):

1. Go to `/settings` → **"🔔 Notifications"**
2. Find **"Custom 1"** or **"Custom 2"**
3. Tap it and enter the number of hours before qualifying
4. Example: Enter `20m` for 20 minutes before, or `40h` for 40 hours before

## Snooze Feature

If you receive a notification but can't act on it immediately, you can snooze it:

### How to Snooze
1. When a qualifying notification arrives, tap the **"Snooze"** button
2. Choose how long to postpone:
   - +5 minutes
   - +15 minutes
   - +30 minutes
   - +1 hour
   - +2 hours
   - +4 hours
   - +8 hours

### Snooze Limits
- You can snooze up to **3 times** per notification type
- Snoozed notifications can be snoozed again
- Each snooze creates a unique reminder
- The bot checks for snooze timers more frequently when they're within 10 minutes
- Snooze tolerance window: 120 seconds (notifications won't re-fire if sent within this window)

## Stop Notifications for a Race

If you've already completed qualifying, you can stop notifications for that race:

1. Open any qualifying notification for that race
2. Tap the **"✅ Qualifying Done"** button
3. No more notifications will be sent for that race

## Website Mode

The bot can generate links in two formats:

### Classic GPRO (gpro.net)
- Traditional web interface
- Compatible with older browsers

### GPRO App (app.gpro.net)
- Modern mobile app interface
- Optimized for mobile devices

### How to Change
1. Go to `/settings`
2. Tap **"🌐 Website Mode"**
3. Select your preferred format

## Language Settings

### Bot UI Language
The bot interface is available in 12 languages:
- English (gb)
- Russian (ru)
- Brazilian Portuguese (br)
- Italian (it)
- Spanish (es)
- French (fr)
- Dutch (nl)
- Bulgarian (bg)
- Czech (cz)
- Hindi (in)
- Ukrainian (ua)
- Portuguese (pt)

### GPRO Link Language
GPRO supports 31 languages for race calendar and track pages. The bot will use your bot UI language for GPRO links by default, or you can set it independently in settings.

### How to Change
1. Go to `/settings`
2. Tap **"🌍 Bot Language"** to change UI language
3. Tap **"🏎 GPRO Language"** to change link language

## Group Settings

Set your GPRO group to get personalized race/replay links:

1. Go to `/settings`
2. Tap **"👥 Group"**
3. Enter your group in GPRO format:
   - **E** for Elite
   - **M** for Master (e.g., M1)
   - **P** for Pro/Amateur (e.g., P3, P12)
   - **A** for Amateur (e.g., A2, A45)
   - **R** for Rookie (e.g., R63, R174)
4. Links in notifications will now include your group

## Timezone Settings

Set your timezone to see race times in your local time:

1. Go to `/settings`
2. Tap **"⏰ Timezone"**
3. Enter a timezone (supports fuzzy search):
   - City name: `London`, `New York`, `Tokyo`
    - UTC offset: `UTC+3`, `UTC-4`, `+5`, `GMT-9`
   - Abbreviation: `EST`, `CET`, `IST`
4. The bot will show race times in your local time with automatic DST handling
