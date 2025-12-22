# Server Restart System

Automatic scheduled restarts with countdowns, warnings, and graceful shutdowns.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Configuration](#configuration)
- [Commands](#commands)
- [How It Works](#how-it-works)
- [Setup Guide](#setup-guide)
- [Best Practices](#best-practices)

---

## Overview

Paradigm's Restart module provides:

- ✅ **Scheduled Restarts** - Automatic daily restarts
- ✅ **Countdown System** - Warn players before restart
- ✅ **Configurable Times** - Set restart time in HH:MM format
- ✅ **Custom Messages** - Fully customizable warning messages
- ✅ **Manual Control** - `/restart now` and `/restart cancel`
- ✅ **Timezone Support** - Configure server timezone

---

## Configuration

### File Location

`config/paradigm/restart.json`

### Full Configuration Example

```json
{
  "enable": true,
  "timezone": "Europe/Prague",
  "restartTimes": [
    "03:00"
  ],
  "countdownIntervals": [
    3600,
    1800,
    600,
    300,
    60,
    30,
    10,
    5,
    4,
    3,
    2,
    1
  ],
  "messages": {
    "restart_scheduled": "<bold><color:#FF0000>⚠ SERVER RESTART ⚠</color></bold>\n<color:#FFFFFF>Server will restart in <color:#FFD700>{time}</color></color>",
    "restart_now": "<bold><color:#FF0000>⚠ RESTARTING NOW ⚠</color></bold>\n<color:#AAAAAA>Server is restarting...</color>",
    "restart_cancelled": "<color:#00FF00>✓</color> <color:#FFFFFF>Scheduled restart has been cancelled.</color>"
  }
}
```

---

## Configuration Options

### `enable`
**Type:** Boolean  
**Default:** `true`

Enable or disable the restart module.

```json
{
  "enable": true
}
```

---

### `timezone`
**Type:** String  
**Default:** `"Europe/Prague"`

Server timezone for restart scheduling.

**Common Timezones:**
- `"America/New_York"` - Eastern Time (US)
- `"America/Chicago"` - Central Time (US)
- `"America/Los_Angeles"` - Pacific Time (US)
- `"Europe/London"` - UK
- `"Europe/Paris"` - Central European Time
- `"Europe/Prague"` - Czech Republic
- `"Asia/Tokyo"` - Japan
- `"Australia/Sydney"` - Australia

**Find your timezone:**
https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

```json
{
  "timezone": "America/New_York"
}
```

---

### `restartTimes`
**Type:** Array of Strings  
**Format:** `"HH:MM"` (24-hour format)

Times when server should restart automatically.

**Single daily restart:**
```json
{
  "restartTimes": [
    "03:00"
  ]
}
```

**Multiple restarts per day:**
```json
{
  "restartTimes": [
    "03:00",
    "09:00",
    "15:00",
    "21:00"
  ]
}
```

**No automatic restarts:**
```json
{
  "restartTimes": []
}
```

---

### `countdownIntervals`
**Type:** Array of Integers  
**Unit:** Seconds

When to show warnings before restart.

**Default intervals:**
```json
{
  "countdownIntervals": [
    3600,  // 1 hour
    1800,  // 30 minutes
    600,   // 10 minutes
    300,   // 5 minutes
    60,    // 1 minute
    30,    // 30 seconds
    10,    // 10 seconds
    5, 4, 3, 2, 1  // Final countdown
  ]
}
```

**Minimal warnings:**
```json
{
  "countdownIntervals": [
    600,  // 10 minutes
    300,  // 5 minutes
    60,   // 1 minute
    10, 5  // Final countdown
  ]
}
```

**Spam warnings (not recommended):**
```json
{
  "countdownIntervals": [
    3600, 3000, 2400, 1800, 1200, 600, 300, 180, 60, 30, 15, 10, 5, 4, 3, 2, 1
  ]
}
```

---

### `messages`
**Type:** Object

Customizable restart messages with full formatting support.

#### Available Messages

##### `restart_scheduled`
Shown at each countdown interval.

**Placeholders:**
- `{time}` - Time remaining (e.g., "10 minutes", "30 seconds")

**Example:**
```json
{
  "restart_scheduled": "<bold><color:#FF0000>⚠ SERVER RESTART ⚠</color></bold>\n<color:#FFFFFF>Server will restart in <color:#FFD700>{time}</color></color>\n<color:#AAAAAA>Please finish what you're doing!</color>"
}
```

##### `restart_now`
Shown when server is restarting.

**Example:**
```json
{
  "restart_now": "<bold><color:#FF0000>⚠ RESTARTING NOW ⚠</color></bold>\n<color:#AAAAAA>Server is restarting...</color>\n<color:#00FFFF>Reconnect in a moment!</color>"
}
```

##### `restart_cancelled`
Shown when restart is cancelled.

**Example:**
```json
{
  "restart_cancelled": "<color:#00FF00>✓</color> <color:#FFFFFF>Restart cancelled by administrator.</color>"
}
```

---

## Commands

### `/restart now`
**Permission:** `paradigm.restart.manage` (OP Level 2)

Immediately restart the server with countdown.

**Usage:**
```
/restart now
```

**What happens:**
1. Cancels any scheduled restart
2. Starts countdown (using configured intervals)
3. Shows warnings to all players
4. Kicks all players
5. Stops server

---

### `/restart cancel`
**Permission:** `paradigm.restart.manage` (OP Level 2)

Cancel a running restart countdown.

**Usage:**
```
/restart cancel
```

**Note:** Only works if a restart is in progress.

---

## How It Works

### Scheduled Restart Flow

1. **Schedule Check** - Every minute, checks if current time matches `restartTimes`
2. **Countdown Start** - When match found, countdown begins
3. **Warnings** - Messages sent at intervals from `countdownIntervals`
4. **Final Countdown** - Last 10 seconds shown individually
5. **Kick Players** - All players kicked with restart message
6. **Server Stop** - Server stops gracefully

### Time Formatting

Countdown automatically formats time remaining:

- `3600 seconds` → `"1 hour"`
- `1800 seconds` → `"30 minutes"`
- `600 seconds` → `"10 minutes"`
- `60 seconds` → `"1 minute"`
- `30 seconds` → `"30 seconds"`
- `1 second` → `"1 second"`

---

## Setup Guide

### Step 1: Enable Auto-Restart

⚠ **IMPORTANT:** Server must automatically restart after stop!

#### Linux (Systemd)

Use the provided systemd service file:

**Copy service file:**
```bash
sudo cp scripts/minecraft-server.service /etc/systemd/system/
```

**Edit service file:**
```bash
sudo nano /etc/systemd/system/minecraft-server.service
```

**Update paths:**
```ini
[Service]
WorkingDirectory=/path/to/your/server
ExecStart=/path/to/java -Xmx4G -jar forge-server.jar nogui
```

**Enable and start:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable minecraft-server
sudo systemctl start minecraft-server
```

**Restart policy in service:**
```ini
Restart=always
RestartSec=10
```

---

#### Linux (Screen/Tmux Script)

Use the provided start script:

**Copy script:**
```bash
cp scripts/start-server.sh /path/to/server/
chmod +x /path/to/server/start-server.sh
```

**Edit script:**
```bash
nano /path/to/server/start-server.sh
```

**Configure:**
```bash
SERVER_JAR="forge-server.jar"
MIN_RAM="2G"
MAX_RAM="4G"
```

**Run:**
```bash
./start-server.sh
```

Script includes auto-restart loop!

---

#### Windows

Use the provided batch file:

**Copy script:**
```
copy scripts\start-server.bat C:\path\to\server\
```

**Edit script:**
```batch
set SERVER_JAR=forge-server.jar
set MIN_RAM=2G
set MAX_RAM=4G
```

**Run:**
```
start-server.bat
```

---

### Step 2: Configure Restart Times

Edit `config/paradigm/restart.json`:

```json
{
  "enable": true,
  "timezone": "YOUR_TIMEZONE",
  "restartTimes": [
    "03:00"  // 3:00 AM in your timezone
  ]
}
```

---

### Step 3: Test Restart

**Test manual restart:**
```
/restart now
```

**Verify:**
- Countdown messages appear
- Server stops after countdown
- Server automatically restarts

---

### Step 4: Adjust Countdown

If countdown is too spammy or too quiet:

```json
{
  "countdownIntervals": [
    1800,  // 30 min
    600,   // 10 min
    300,   // 5 min
    60,    // 1 min
    10, 5  // Final
  ]
}
```

---

## Best Practices

### 1. **Choose Off-Peak Times**

Restart when fewest players are online:

```json
{
  "restartTimes": [
    "04:00"  // 4 AM - typically lowest player count
  ]
}
```

---

### 2. **Adequate Warning Time**

Give players enough time to finish:

```json
{
  "countdownIntervals": [
    3600,  // 1 hour warning - players can plan
    1800,  // 30 min
    600,   // 10 min
    300,   // 5 min - get to safe spot
    60,    // 1 min - wrap up
    30, 10, 5, 4, 3, 2, 1  // Final countdown
  ]
}
```

---

### 3. **Clear Messages**

Make restart messages obvious:

```json
{
  "restart_scheduled": "<bold><color:#FF0000>⚠⚠⚠ SERVER RESTART ⚠⚠⚠</color></bold>\n<color:#FFFFFF>Restarting in <color:#FFD700>{time}</color></color>\n<color:#FFFF00>Save your progress now!</color>"
}
```

---

### 4. **Multiple Restarts**

For busy servers, consider multiple restarts:

```json
{
  "restartTimes": [
    "03:00",  // Nighttime
    "15:00"   // Afternoon
  ]
}
```

---

### 5. **Timezone Accuracy**

Use correct timezone to match your location:

```json
{
  "timezone": "America/New_York"  // NOT "EST" or "UTC-5"
}
```

---

## Troubleshooting

### Server Doesn't Restart Automatically

**Problem:** Server stops but doesn't start again.

**Solution:**
1. Check auto-restart script/service is configured
2. Verify systemd service has `Restart=always`
3. Check script loop is running
4. Review server logs for errors

---

### Restart Happens at Wrong Time

**Problem:** Restart occurs at unexpected time.

**Solution:**
1. Check `timezone` in config matches server timezone
2. Verify `restartTimes` format is `"HH:MM"` (24-hour)
3. Check server system time: `date`

---

### Countdown Messages Spamming

**Problem:** Too many warning messages.

**Solution:**
Reduce countdown intervals:
```json
{
  "countdownIntervals": [
    600, 300, 60, 10, 5
  ]
}
```

---

### Restart Cancelled Unexpectedly

**Problem:** Restart stops mid-countdown.

**Solution:**
1. Check logs for errors
2. Verify no admin ran `/restart cancel`
3. Check for server crashes

---

## Advanced Configuration

### Custom Time Formatting

Messages support `{time}` placeholder which auto-formats:

```json
{
  "restart_scheduled": "<gradient:#FF0000:#FFFF00>Server restart in {time}!</gradient>\n<color:#AAAAAA>Reason: Daily maintenance</color>"
}
```

### Multiple Message Formats

Use different messages at different times:

```json
{
  "restart_scheduled": "<bold><color:#FF0000>⚠ RESTART IN {time} ⚠</color></bold>"
}
```

When `{time}` is:
- "1 hour" → Shows 1 hour warning
- "30 seconds" → Shows urgent warning
- "1 second" → Final second

---

## See Also

- [Commands and Permissions](Commands-and-Permissions.md) - All commands
- [Message Parser](Message-Parser.md) - Message formatting
- [Configuration](Configuration.md) - Main configuration

---

**Need help?** Join our [Discord](https://discord.com/invite/qZDcQdEFqQ)

