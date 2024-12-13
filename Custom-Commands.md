# Custom Commands Feature

The **Custom Commands** feature allows you to create and manage custom commands for your Minecraft server. These commands can be triggered by players, and they can perform a variety of actions, such as sending messages, teleporting players, running server commands, and more.

## Getting Started

- [Command Structure](#command-structure)
- [Action Types](#action-types)
  - [Message](##message)
  - [Teleport](#teleport)
  - [Run Command](#run-command)
  - [Run Console](#run-console)
- [Permissions](#permissions)
  
## Command Structure Example

To create custom commands, you need to modify the mod's configuration files. Commands are defined in JSON format, and you can specify a variety of actions that should occur when the command is executed. You can have multiple JSON files inside the commands folder, and each file can contain different commands.

1. Ensure that the **Custom Commands** feature is enabled in the mod's configuration file (`main.toml`).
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
## Action Types

Custom commands can have multiple actions, each defining what happens when the command is executed. Each action can be of a different type, allowing you to create more complex and versatile commands. Below is a list of supported action types and their descriptions:

### `message`

The `message` action type sends one or more messages to the player who executed the command. The messages can contain placeholders like `[player]`, which will be replaced with the player's name.

### `teleport`

The `teleport` action type teleports the player to specific coordinates in the world. You must specify the `x`, `y`, and `z` coordinates where the player should be teleported.

### `run_command`

The `run_command` action type executes a list of commands as the player who invoked the custom command. This allows you to chain multiple commands together that will be run in sequence.

### `run_console`

The `run_console` action type executes a list of commands on the server's console. This is useful for server-side actions that do not require player interaction, and the commands will be executed as if they were run directly in the console.

## Permissions

Custom permissions allow you to control who can execute specific custom commands. Each custom command can be configured with its own permission requirements.

1. **Permission Check**: When a player tries to run a custom command, the system checks if the player has the required permission.
2. **Configurable Permissions**: Each command can have a custom permission associated with it. If a command requires a permission, only players who have that permission can execute it.
3. **Permission Error Message**: If a player lacks the required permission, a customizable error message is shown to inform them they do not have access to the command.

### Default Behavior:
If no specific permission is set for a command, it can be executed by any player. For commands requiring permissions, you must configure them in the command configuration file.
