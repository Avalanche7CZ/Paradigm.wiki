# Custom Commands

The **Custom Commands** feature allows you to create and manage custom commands for your Minecraft server. These commands can be triggered by players, and they can perform a variety of actions, such as sending messages, teleporting players, running server commands, and more.

## Command Structure Example

To create custom commands, you need to modify the mod's configuration files. Commands are defined in JSON format, and you can specify a variety of actions that should occur when the command is executed. You can have multiple JSON files inside the commands folder, and each file can contain different commands.

1. Ensure that the **Custom Commands** feature is enabled in the mod's configuration file (`main.json`).

2. Add custom commands to the configuration, specifying the command name, description, required permissions, and actions.

Each custom command has the following structure:

```json
[
  {
    "name": "rules",
    "description": "Displays the server rules.",
    "permission": "server.rules",
    "requirePermission": true,
    "permissionErrorMessage": "&cYou do not have permission to execute this command.",
    "actions": [
      {
        "type": "message",
        "text": [
          "&aWelcome to the server! Please follow these rules:",
          "&a1. No griefing.",
          "&a2. Be respectful to others.",
          "&a3. No cheating."
        ]
      }
    ]
  }
]
```

## Advanced Command Properties

Beyond the basic structure, custom commands offer additional properties for more granular control:

* **`cooldown_seconds`**: An integer defining the cooldown period in seconds before a player can use the command again.

* **`cooldown_message`**: A custom message displayed to the player if the command is on cooldown. Use `{remaining_time}` as a placeholder for the remaining seconds.

* **`area_restriction`**: Defines a specific area where the command can be executed. This object contains:

  * **`world`**: The name of the world where the restriction applies.

  * **`corner1`**: A list of three integers `[x, y, z]` representing the first corner of the rectangular area.

  * **`corner2`**: A list of three integers `[x, y, z]` representing the second corner of the rectangular area.

  * **`restriction_message`**: A custom message displayed if the player is outside the restricted area.

### Example with Advanced Properties

```json
[
  {
    "name": "warpnether",
    "description": "Warps you to a specific location in the Nether.",
    "permission": "customcommands.warp.nether",
    "requirePermission": true,
    "permissionErrorMessage": "&cYou are not allowed to warp to the Nether!",
    "cooldown_seconds": 120,
    "cooldown_message": "&cYou can warp to the Nether again in &e{remaining_time} &cseconds.",
    "area_restriction": {
      "world": "world",
      "corner1": [-50, 60, -50],
      "corner2": [50, 80, 50],
      "restriction_message": "&cYou must be in the main world's spawn area to use this warp."
    },
    "actions": [
      {
        "type": "message",
        "text": [
          "&aWarping you to the Nether outpost..."
        ]
      },
      {
        "type": "teleport",
        "x": 100,
        "y": 70,
        "z": 150
      }
    ]
  }
]
```

## Action Types

Custom commands can have multiple actions, each defining what happens when the command is executed. Each action can be of a different type, allowing you to create more complex and versatile commands. Below is a list of supported action types and their descriptions:

### `message`

The `message` action type sends one or more messages to the player who executed the command. The messages can contain placeholders like `{player}`, which will be replaced with the player's name. Additionally, any **tags** supported by the MOTD system can also be used within the messages.

### `teleport`

The `teleport` action type teleports the player to specific coordinates in the world. You must specify the `x`, `y`, and `z` coordinates where the player should be teleported.

### `run_command` or `runcmd`

The `run_command` (or `runcmd`) action type executes a list of commands as the player who invoked the custom command. This allows you to chain multiple commands together that will be run in sequence.

### `run_console`

The `run_console` action type executes a list of commands on the server's console. This is useful for server-side actions that do not require player interaction, and the commands will be executed as if they were run directly in the console.

### `conditional`

The `conditional` action type allows you to define actions that are executed only if a set of conditions are met. This action type includes:

* **`conditions`**: A list of conditions that must all be true for the `on_success` actions to be executed.

* **`on_success`**: A list of actions to execute if all `conditions` are met.

* **`on_failure`**: A list of actions to execute if any `condition` is not met.

#### Condition Types

Conditions within the `conditional` action allow for dynamic command execution based on various checks:

* **`has_permission`**: Checks if the player has a specified permission. The `value` field should be the permission string (e.g., `"myplugin.admin"`).

* **`has_item`**: Checks if the player has a specific item in their inventory.

  * **`value`**: The item's ID (e.g., `"minecraft:diamond"`).

  * **`item_amount`**: (Optional) The minimum amount of the item the player must have. Defaults to 1.

* **`is_op`**: Checks if the player is an operator (OP).

  * **`value`**: (Optional) An integer representing the required OP level. Defaults to 2 if not specified.

* **`negate`**: A boolean (true/false) that inverts the result of the condition. If `true`, the condition passes if the original check fails, and fails if the original check passes.

### Example with Conditional Action

```json
[
  {
    "name": "claimbonus",
    "description": "Allows players to claim a daily bonus if they haven't already.",
    "actions": [
      {
        "type": "conditional",
        "conditions": [
          {
            "type": "has_permission",
            "value": "customcommands.claimed_daily_bonus",
            "negate": true
          }
        ],
        "on_success": [
          {
            "type": "run_console",
            "commands": [
              "give {player} minecraft:gold_ingot 10",
              "eco give {player} 500"
            ]
          },
          {
            "type": "message",
            "text": [
              "&aYou have claimed your daily bonus of 10 gold ingots and $500!"
            ]
          }
        ],
        "on_failure": [
          {
            "type": "message",
            "text": [
              "&cYou have already claimed your daily bonus. Come back tomorrow!"
            ]
          }
        ]
      }
    ]
  },
  {
    "name": "craftdiamond",
    "description": "Allows players to craft a diamond if they have enough iron and coal.",
    "actions": [
      {
        "type": "conditional",
        "conditions": [
          {
            "type": "has_item",
            "value": "minecraft:iron_ingot",
            "item_amount": 9
          },
          {
            "type": "has_item",
            "value": "minecraft:coal",
            "item_amount": 4
          }
        ],
        "on_success": [
          {
            "type": "run_console",
            "commands": [
              "clear {player} minecraft:iron_ingot 9",
              "clear {player} minecraft:coal 4",
              "give {player} minecraft:diamond 1"
            ]
          },
          {
            "type": "message",
            "text": [
              "&aYou have successfully crafted a diamond!"
            ]
          }
        ],
        "on_failure": [
          {
            "type": "message",
            "text": [
              "&cYou need 9 iron ingots and 4 coal to craft a diamond."
            ]
          }
        ]
      }
    ]
  }
]
```

## Permissions

Custom permissions allow you to control who can execute specific custom commands. Each custom command can be configured with its own permission requirements.

1.  **Permission Check**: When a player tries to run a custom command, the system checks if the player has the required permission.

2.  **Configurable Permissions**: Each command can have a custom permission associated with it. If a command requires a permission, only players who have that permission can execute it.

3.  **Permission Error Message**: If a player lacks the required permission, a customizable error message is shown to inform them they do not have access to the command.

### Default Behavior:

If no specific permission is set for a command, it can be executed by any player. For commands requiring permissions, you must configure them in the command configuration file.
