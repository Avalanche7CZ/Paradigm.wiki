# Server Restart

Restart configuration is stored in `config/paradigm/restarts.json`. The module is enabled by `restartEnable` in `config/paradigm/main.json` and can be edited from the dashboard Restart page.

## Scheduling modes

`restartType` selects the active schedule:

```json
{
  "restartType": "Realtime",
  "restartInterval": 6.0,
  "realTimeInterval": ["00:00", "06:00", "12:00", "18:00"]
}
```

- `Fixed` uses `restartInterval` hours between cycles. The current default is `6.0` hours.
- `Realtime` uses `realTimeInterval`, a list of `HH:mm` times. The inactive mode's values are preserved when switching modes.

The dashboard shows only the schedule controls relevant to the selected mode, but both values remain in JSON for later switching.

## Warning configuration

```json
{
  "bossbarEnabled": true,
  "bossBarMessage": "&cThe server will be restarting in {minutes}:{seconds}",
  "timerUseChat": true,
  "BroadcastMessage": "&cThe server will be restarting in &e{time}",
  "timerBroadcast": [3600, 1800, 600, 300, 120, 60, 30, 10, 5, 4, 3, 2, 1],
  "defaultRestartReason": "&6The server is restarting!",
  "playSoundEnabled": true,
  "playSoundFirstTime": 60.0,
  "titleEnabled": true,
  "titleStayTime": 2,
  "titleMessage": "&cRestarting in {minutes}:{seconds}"
}
```

`timerBroadcast` values are seconds before restart, not message intervals. The dashboard presents them as human-readable thresholds such as `1 hour`, `30 minutes`, and `10 seconds`, then persists the numeric seconds representation.

Supported restart placeholders include:

```text
{hours} {minutes} {seconds} {time}
```

## Pre-restart commands

`preRestartCommands` is a list of structured objects:

```json
[
  {
    "secondsBefore": 30,
    "command": "broadcast &e[Paradigm] Restarting in 30 seconds..."
  },
  {
    "secondsBefore": 10,
    "command": "[asPlayer] tell {player_name} &cServer restarting in {seconds}s"
  }
]
```

Without a marker, a command runs as console. `[asPlayer]`, `asplayer:`, or `each:` runs the command once per online player with per-player placeholders. Invalid legacy rows remain editable through the dashboard fallback rather than being silently discarded.

## Commands

```text
/restart now
/restart cancel
```

The restart module also reschedules on configuration reload. It does not silently restart Minecraft when a dashboard configuration is saved; only the configured restart schedule performs a restart action.
