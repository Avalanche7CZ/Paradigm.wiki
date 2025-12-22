# Custom Commands Guide

Learn how to create powerful custom commands with Paradigm's flexible command system.

---

## 📋 Table of Contents

- [Introduction](#introduction)
- [Basic Command Structure](#basic-command-structure)
- [Command Types](#command-types)
- [Arguments](#arguments)
- [Actions](#actions)
- [Examples](#examples)
- [Best Practices](#best-practices)

---

## Introduction

Paradigm allows you to create custom commands without writing any code! Define commands in `customcommands.json` with support for:

- ✅ Multiple actions per command
- ✅ Typed arguments (string, int, player)
- ✅ Permission requirements
- ✅ Cooldowns
- ✅ Rich text formatting
- ✅ Placeholders

---

## Basic Command Structure

### Configuration File

Custom commands are defined in `config/paradigm/customcommands.json`:

```json
{
  "commands": [
    {
      "name": "heal",
      "permission": "myserver.heal",
      "permissionLevel": 2,
      "cooldown": 30,
      "description": "Heal yourself",
      "arguments": [],
      "actions": [
        {
          "type": "HEAL",
          "target": "self"
        },
        {
          "type": "MESSAGE",
          "message": "<color:#00FF00>You have been healed!</color>"
        }
      ]
    }
  ]
}
```

---

## Command Types

### Simple Command (No Arguments)

```json
{
  "name": "spawn",
  "permission": "myserver.spawn",
  "permissionLevel": 0,
  "cooldown": 0,
  "actions": [
    {
      "type": "TELEPORT",
      "x": 0,
      "y": 64,
      "z": 0
    },
    {
      "type": "MESSAGE",
      "message": "<gradient:#FFD700:#FFFF00>Teleported to spawn!</gradient>"
    }
  ]
}
```

**Usage:** `/spawn`

---

### Command with Arguments

```json
{
  "name": "givemoney",
  "permission": "myserver.givemoney",
  "permissionLevel": 2,
  "arguments": [
    {
      "name": "player",
      "type": "player",
      "required": true
    },
    {
      "name": "amount",
      "type": "int",
      "required": true
    }
  ],
  "actions": [
    {
      "type": "MESSAGE",
      "message": "<color:#FFD700>Gave {amount} coins to {player}!</color>"
    }
  ]
}
```

**Usage:** `/givemoney Avalanche7CZ 1000`

---

## Arguments

### Argument Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Any text | `Hello World` |
| `int` | Integer number | `42` |
| `player` | Player name | `Avalanche7CZ` |

### Argument Properties

```json
{
  "name": "target",           // Argument name (used in placeholders)
  "type": "player",           // Argument type
  "required": true            // Is argument required?
}
```

### Optional Arguments

```json
{
  "name": "reason",
  "type": "string",
  "required": false
}
```

**Usage:**
```
/kick Player123          (no reason)
/kick Player123 Griefing (with reason)
```

---

## Actions

### Available Action Types

#### MESSAGE
Send a message to the command executor.

```json
{
  "type": "MESSAGE",
  "message": "<color:#00FF00>Welcome to the server!</color>"
}
```

**Supports:**
- Placeholders: `{player_name}`, `{arg_name}`
- Full message parser formatting
- RGB colors and gradients

---

#### BROADCAST
Send a message to all online players.

```json
{
  "type": "BROADCAST",
  "message": "<gradient:#FF0000:#00FF00>{player_name} won the lottery!</gradient>"
}
```

---

#### COMMAND
Execute another command (as server or player).

```json
{
  "type": "COMMAND",
  "command": "give {player} diamond 64",
  "asPlayer": false
}
```

**Properties:**
- `command` - Command to execute (without `/`)
- `asPlayer` - Execute as player (true) or server (false)

---

#### TELEPORT
Teleport player to coordinates.

```json
{
  "type": "TELEPORT",
  "x": 100,
  "y": 64,
  "z": -200
}
```

**Properties:**
- `x`, `y`, `z` - Coordinates
- Target is always the command executor

---

#### HEAL
Restore player's health.

```json
{
  "type": "HEAL",
  "target": "self"
}
```

**Targets:**
- `self` - Heal command executor
- `{arg_player}` - Heal argument player

---

#### SOUND
Play a sound to the player.

```json
{
  "type": "SOUND",
  "sound": "minecraft:entity.experience_orb.pickup",
  "volume": 1.0,
  "pitch": 1.0
}
```

---

### Multiple Actions

Commands can have multiple actions that execute in order:

```json
{
  "name": "kit",
  "actions": [
    {
      "type": "COMMAND",
      "command": "give {player_name} diamond_sword 1",
      "asPlayer": false
    },
    {
      "type": "COMMAND",
      "command": "give {player_name} golden_apple 16",
      "asPlayer": false
    },
    {
      "type": "HEAL",
      "target": "self"
    },
    {
      "type": "SOUND",
      "sound": "minecraft:entity.player.levelup",
      "volume": 1.0,
      "pitch": 1.0
    },
    {
      "type": "MESSAGE",
      "message": "<color:#FFD700>Starter kit received!</color>"
    }
  ]
}
```

---

## Examples

### Example 1: Simple Heal Command

```json
{
  "name": "heal",
  "permission": "myserver.heal",
  "permissionLevel": 0,
  "cooldown": 60,
  "description": "Heal yourself",
  "arguments": [],
  "actions": [
    {
      "type": "HEAL",
      "target": "self"
    },
    {
      "type": "MESSAGE",
      "message": "<color:#00FF00>✓</color> You have been healed! <color:#AAAAAA>(60s cooldown)</color>"
    },
    {
      "type": "SOUND",
      "sound": "minecraft:entity.player.levelup",
      "volume": 0.5,
      "pitch": 1.2
    }
  ]
}
```

---

### Example 2: Spawn Command with Coordinates

```json
{
  "name": "spawn",
  "permission": "",
  "permissionLevel": 0,
  "cooldown": 10,
  "description": "Teleport to spawn",
  "arguments": [],
  "actions": [
    {
      "type": "MESSAGE",
      "message": "<gradient:#00FFFF:#0000FF>Teleporting to spawn...</gradient>"
    },
    {
      "type": "TELEPORT",
      "x": 0,
      "y": 64,
      "z": 0
    },
    {
      "type": "SOUND",
      "sound": "minecraft:entity.enderman.teleport",
      "volume": 1.0,
      "pitch": 1.0
    }
  ]
}
```

---

### Example 3: Admin Broadcast

```json
{
  "name": "announce",
  "permission": "myserver.announce",
  "permissionLevel": 2,
  "cooldown": 0,
  "description": "Make server announcement",
  "arguments": [
    {
      "name": "message",
      "type": "string",
      "required": true
    }
  ],
  "actions": [
    {
      "type": "BROADCAST",
      "message": "<bold><color:#FFD700>[Announcement]</color></bold> <color:#FFFFFF>{message}</color>"
    }
  ]
}
```

**Usage:** `/announce Server maintenance in 10 minutes!`

---

### Example 4: Give Money Command

```json
{
  "name": "givemoney",
  "permission": "myserver.economy.admin",
  "permissionLevel": 2,
  "cooldown": 0,
  "description": "Give money to a player",
  "arguments": [
    {
      "name": "target",
      "type": "player",
      "required": true
    },
    {
      "name": "amount",
      "type": "int",
      "required": true
    }
  ],
  "actions": [
    {
      "type": "COMMAND",
      "command": "eco give {target} {amount}",
      "asPlayer": false
    },
    {
      "type": "MESSAGE",
      "message": "<color:#00FF00>✓</color> Gave <color:#FFD700>${amount}</color> to <color:#00FFFF>{target}</color>"
    },
    {
      "type": "BROADCAST",
      "message": "<color:#00FFFF>{target}</color> received <color:#FFD700>${amount}</color> from an admin!"
    }
  ]
}
```

**Usage:** `/givemoney Avalanche7CZ 5000`

---

### Example 5: Starter Kit

```json
{
  "name": "starterkit",
  "permission": "myserver.kit.starter",
  "permissionLevel": 0,
  "cooldown": 86400,
  "description": "Get starter kit (once per day)",
  "arguments": [],
  "actions": [
    {
      "type": "COMMAND",
      "command": "give {player_name} diamond_sword 1",
      "asPlayer": false
    },
    {
      "type": "COMMAND",
      "command": "give {player_name} diamond_pickaxe 1",
      "asPlayer": false
    },
    {
      "type": "COMMAND",
      "command": "give {player_name} golden_apple 8",
      "asPlayer": false
    },
    {
      "type": "COMMAND",
      "command": "give {player_name} cooked_beef 64",
      "asPlayer": false
    },
    {
      "type": "HEAL",
      "target": "self"
    },
    {
      "type": "SOUND",
      "sound": "minecraft:entity.player.levelup",
      "volume": 1.0,
      "pitch": 1.0
    },
    {
      "type": "MESSAGE",
      "message": "<gradient:#FFD700:#FFFF00>★ Starter Kit Received! ★</gradient>"
    },
    {
      "type": "MESSAGE",
      "message": "<color:#AAAAAA>You can use this again in 24 hours.</color>"
    }
  ]
}
```

---

## Best Practices

### 1. **Use Descriptive Names**
```json
✅ "name": "heal"
✅ "name": "givekit"
❌ "name": "cmd1"
❌ "name": "test"
```

---

### 2. **Set Appropriate Cooldowns**
```json
{
  "name": "heal",
  "cooldown": 60      // 60 seconds = 1 minute
}

{
  "name": "daily_reward",
  "cooldown": 86400   // 86400 seconds = 24 hours
}
```

---

### 3. **Use Permissions Wisely**
```json
// Public command - anyone can use
{
  "permission": "",
  "permissionLevel": 0
}

// Moderator command
{
  "permission": "myserver.mod",
  "permissionLevel": 2
}

// Admin command
{
  "permission": "myserver.admin",
  "permissionLevel": 3
}
```

---

### 4. **Provide Feedback**
Always include a MESSAGE action to confirm the command executed:

```json
{
  "actions": [
    {
      "type": "HEAL",
      "target": "self"
    },
    {
      "type": "MESSAGE",
      "message": "<color:#00FF00>✓ You have been healed!</color>"
    }
  ]
}
```

---

### 5. **Use RGB Colors**
Take advantage of RGB colors for beautiful messages:

```json
{
  "message": "<gradient:#FF0000:#00FF00>This is a gradient!</gradient>"
}

{
  "message": "<color:#FFD700>Gold colored text</color>"
}

{
  "message": "<rainbow>Rainbow effect!</rainbow>"
}
```

---

### 6. **Validate Arguments**
Use typed arguments to prevent errors:

```json
{
  "arguments": [
    {
      "name": "amount",
      "type": "int",        // Only accepts integers
      "required": true
    }
  ]
}
```

---

## Reloading Commands

After editing `customcommands.json`, reload without restart:

```
/customcommandsreload
```

Or reload all configs:

```
/paradigm reload
```

---

## Troubleshooting

### Command Not Working?

1. **Check JSON syntax** - Use a JSON validator
2. **Reload commands** - `/customcommandsreload`
3. **Check permissions** - Ensure player has required permission
4. **Check cooldown** - Wait for cooldown to expire
5. **Check logs** - Look for errors in server console

### Common Errors

**Invalid JSON:**
```
Error: Unexpected token in JSON at position X
```
→ Check for missing commas, brackets, or quotes

**Unknown action type:**
```
Error: Unknown action type: XYZ
```
→ Use valid action types: MESSAGE, BROADCAST, COMMAND, TELEPORT, HEAL, SOUND

---

## See Also

- [Commands and Permissions](Commands-and-Permissions.md) - All available commands
- [Message Parser](Message-Parser.md) - Formatting syntax
- [Configuration](Configuration.md) - Main configuration

---

**Need help?** Join our [Discord](https://discord.com/invite/qZDcQdEFqQ)

