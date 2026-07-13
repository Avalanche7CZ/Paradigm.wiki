# Custom Commands

Custom command definitions are JSON arrays stored in:

```text
config/paradigm/commands/*.json
```

The module is controlled by `commandManagerEnable` in `main.json`. The dashboard **Custom Commands** page can create, update, duplicate, rename, delete, validate, and reload definitions. `/customcommandsreload` reloads these files and refreshes player command trees.

## Complete example

```json
[
  {
    "name": "welcome",
    "description": "Shows a welcome message.",
    "permission": "paradigm.welcome",
    "requirePermission": true,
    "permissionErrorMessage": "&cYou cannot use this command.",
    "arguments": [],
    "actions": [
      {
        "type": "message",
        "text": ["<color:aqua>Welcome, {player_name}!</color>"]
      }
    ],
    "cooldown_seconds": 30,
    "cooldown_message": "&cWait {remaining_time} seconds.",
    "area_restriction": null
  }
]
```

Each file's root is an array, so one file may contain multiple commands. Keep names command-safe and unique across all loaded files and enabled built-in roots.

## Arguments

```json
{
  "name": "amount",
  "type": "integer",
  "required": true,
  "errorMessage": "&cEnter a valid amount.",
  "customCompletions": [],
  "minValue": 1,
  "maxValue": 64
}
```

| Type | Runtime value | Suggestions |
|---|---|---|
| `string` | text | none by default |
| `integer` | integer | range from min/max where present |
| `boolean` | `true` or `false` | both values |
| `player` | online player | online player names |
| `world` | world identifier | known worlds |
| `gamemode` | gamemode string | survival, creative, adventure, spectator |
| `custom` | text | `customCompletions` |

Arguments register in JSON order. Put required arguments before optional ones. Actions can reference `$1`, `$2`, and later positional values; `$*` expands all provided arguments joined by spaces. Paradigm also runs its normal player/server placeholder replacement.

## Actions

The current runtime supports these action types:

| Type | Fields | Behavior |
|---|---|---|
| `message` | `text` | parses and sends every line to the command source |
| `teleport` | `x`, `y`, `z` | teleports the executing player; console use fails cleanly |
| `run_command` | `commands` | executes as the current command source |
| `runcmd` / `command` | `commands` | aliases of `run_command` |
| `run_console` | `commands` | executes through the server console |
| `conditional` | `conditions`, `on_success`, `on_failure` | runs one nested action list after checking every condition |

Unknown types return a visible failure. Do not use action names from other command plugins or old examples unless they appear above.

```json
{
  "type": "run_console",
  "commands": ["give {player_name} minecraft:bread 4"]
}
```

Never insert arbitrary player text into a privileged console command. Prefer typed/ranged arguments and narrowly scoped commands.

## Conditions

| Type | Value |
|---|---|
| `has_permission` | permission node |
| `has_item` | item identifier; `item_amount` defaults to 1 |
| `health_above` | numeric health threshold |
| `health_below` | numeric health threshold |
| `is_op` | optional operator level, default 2 |

Every condition supports `negate`. Player-dependent checks fail for a console source. All conditions on a `conditional` action must pass.

```json
{
  "type": "conditional",
  "conditions": [
    {
      "type": "has_item",
      "value": "minecraft:diamond",
      "item_amount": 5,
      "negate": false
    }
  ],
  "on_success": [
    {"type": "message", "text": ["&aYou have enough diamonds."]}
  ],
  "on_failure": [
    {"type": "message", "text": ["&cYou need five diamonds."]}
  ]
}
```

## Cooldown and area restriction

`cooldown_seconds` is per player. `{remaining_time}` is available in `cooldown_message`.

An area restriction selects a world and an inclusive box between two integer corners:

```json
{
  "world": "minecraft:overworld",
  "corner1": [0, 60, 0],
  "corner2": [10, 70, 10],
  "restriction_message": "&cYou are not in the required area."
}
```

## Reload and troubleshooting

```text
/customcommandsreload
```

If a command is missing, verify:

1. The file ends in `.json` and its root is an array.
2. `name` is non-empty and unique.
3. Every action, condition, and argument uses a supported type.
4. `commandManagerEnable` and the command toggle are enabled.
5. No enabled built-in/other-mod command owns the same root.

The dashboard's advanced JSON view is limited to the selected command and validates replacement. Keep a backup before external file renames/deletes.
