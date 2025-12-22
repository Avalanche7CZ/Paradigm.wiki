# MOTD - Message of the Day

Customize your server list appearance with advanced MOTD formatting, hover text, and player count manipulation.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Configuration](#configuration)
- [MOTD Formatting](#motd-formatting)
- [Player Count Tricks](#player-count-tricks)
- [Examples](#examples)
- [Best Practices](#best-practices)

---

## Overview

Paradigm's MOTD module allows you to:

- ✅ **Custom Server Description** - Rich formatted MOTD
- ✅ **Hover Text** - Additional info on hover
- ✅ **RGB Colors** - Full hex color support
- ✅ **Gradients** - Smooth color transitions
- ✅ **Player Count Override** - Show custom player counts
- ✅ **Protocol Name** - Custom version text
- ✅ **Multiple Lines** - Two-line MOTD support

---

## Configuration

### File Location

`config/paradigm/motd.json`

### Full Configuration Example

```json
{
  "enable": true,
  "motd": {
    "line1": "<gradient:#FFD700:#FFFF00>★ Amazing Minecraft Server ★</gradient>",
    "line2": "<color:#00FFFF>Survival • Creative • Minigames</color> <color:#AAAAAA>| 1.21.1</color>"
  },
  "hoverText": [
    "<bold><gradient:#FFD700:#FFFF00>Welcome to our server!</gradient></bold>",
    "",
    "<color:#00FFFF>✦ Features:</color>",
    "<color:#FFFFFF>• Custom plugins</color>",
    "<color:#FFFFFF>• Active community</color>",
    "<color:#FFFFFF>• Regular events</color>",
    "",
    "<color:#AAAAAA>Click to join!</color>"
  ],
  "playerCount": {
    "override": false,
    "current": 0,
    "max": 0
  },
  "protocol": {
    "override": false,
    "name": "Paradigm Server"
  }
}
```

---

## Configuration Options

### `enable`
**Type:** Boolean  
**Default:** `true`

Enable or disable custom MOTD.

```json
{
  "enable": true
}
```

When `false`, Minecraft's default MOTD is used.

---

### `motd`
**Type:** Object

The main MOTD text shown in server list.

#### `line1`
**Type:** String

First line of MOTD (up to ~59 characters recommended).

```json
{
  "line1": "<gradient:#FFD700:#FFFF00>★ My Awesome Server ★</gradient>"
}
```

#### `line2`
**Type:** String

Second line of MOTD (up to ~59 characters recommended).

```json
{
  "line2": "<color:#00FFFF>Survival • Creative • Skyblock</color>"
}
```

**Note:** Use `\n` or separate lines for multi-line MOTD.

---

### `hoverText`
**Type:** Array of Strings

Text shown when hovering over player count.

```json
{
  "hoverText": [
    "<bold><color:#FFD700>Server Information</color></bold>",
    "",
    "<color:#00FFFF>Version:</color> <color:#FFFFFF>1.21.1</color>",
    "<color:#00FFFF>Players:</color> <color:#FFFFFF>{online}/{max}</color>",
    "",
    "<color:#AAAAAA>Click to join!</color>"
  ]
}
```

**Features:**
- Full message parser support
- Multi-line with `""` for blank lines
- RGB colors and gradients
- Placeholders: `{online}`, `{max}`

---

### `playerCount`
**Type:** Object

Override displayed player count.

#### `override`
**Type:** Boolean  
**Default:** `false`

Enable player count override.

```json
{
  "playerCount": {
    "override": true
  }
}
```

#### `current`
**Type:** Integer

Fake online player count.

```json
{
  "playerCount": {
    "override": true,
    "current": 42
  }
}
```

**Result:** Shows `42/100` (or whatever max is)

#### `max`
**Type:** Integer

Fake maximum player count.

```json
{
  "playerCount": {
    "override": true,
    "current": 42,
    "max": 100
  }
}
```

**Result:** Shows `42/100`

**Warning:** Use responsibly - fake counts can mislead players!

---

### `protocol`
**Type:** Object

Override protocol version name.

#### `override`
**Type:** Boolean  
**Default:** `false`

Enable protocol override.

```json
{
  "protocol": {
    "override": true
  }
}
```

#### `name`
**Type:** String

Custom version text shown in server list.

```json
{
  "protocol": {
    "override": true,
    "name": "Paradigm 1.21.1"
  }
}
```

**Result:** Instead of "1.21.1", shows "Paradigm 1.21.1"

**Use cases:**
- Branding: `"MyServer Network"`
- Season info: `"Season 5"`
- Event info: `"Holiday Event!"`

---

## MOTD Formatting

### Basic Colors

```json
{
  "line1": "<color:#FFD700>Golden text</color>"
}
```

### Gradients

```json
{
  "line1": "<gradient:#FF0000:#00FF00>Red to Green gradient</gradient>"
}
```

### Bold & Formatting

```json
{
  "line1": "<bold><color:#FFD700>BOLD GOLD</color></bold>"
}
```

### Multiple Colors

```json
{
  "line1": "<color:#FFD700>Gold</color> <color:#00FFFF>Aqua</color> <color:#FF00FF>Magenta</color>"
}
```

### Symbols

```json
{
  "line1": "<gradient:#FFD700:#FFFF00>★ ✦ ◆ My Server ◆ ✦ ★</gradient>"
}
```

**Common symbols:**
- Stars: `★ ☆ ✦ ✧`
- Shapes: `◆ ◇ ● ○ ■ □`
- Arrows: `» « › ‹ → ←`
- Special: `• · ‣ ✓ ✗`

---

## Player Count Tricks

### Show Slightly Higher Count

Make server look busier:

```json
{
  "playerCount": {
    "override": true,
    "current": 15,
    "max": 100
  }
}
```

Actual: 10 players  
Shown: 15/100

**Note:** Misleading - use ethically!

---

### "Almost Full" Effect

Create urgency to join:

```json
{
  "playerCount": {
    "override": true,
    "current": 98,
    "max": 100
  }
}
```

Shown: 98/100 (looks almost full)

---

### Unlimited Server

Show no limit:

```json
{
  "playerCount": {
    "override": true,
    "current": 50,
    "max": 999
  }
}
```

Shown: 50/999

---

### Hidden Count

Don't override, use real count:

```json
{
  "playerCount": {
    "override": false
  }
}
```

Shows actual player count.

---

## Examples

### Example 1: Simple & Clean

```json
{
  "enable": true,
  "motd": {
    "line1": "<gradient:#00FFFF:#0000FF>Welcome to My Server</gradient>",
    "line2": "<color:#FFFFFF>Survival • Creative • Skyblock</color>"
  },
  "hoverText": [
    "<color:#00FFFF>Join us for a great time!</color>"
  ],
  "playerCount": {
    "override": false
  },
  "protocol": {
    "override": false
  }
}
```

---

### Example 2: Feature-Rich

```json
{
  "enable": true,
  "motd": {
    "line1": "<bold><gradient:#FFD700:#FFFF00>★★★ EPIC MC SERVER ★★★</gradient></bold>",
    "line2": "<color:#00FFFF>» Survival</color> <color:#FF00FF>» Creative</color> <color:#00FF00>» Minigames</color>"
  },
  "hoverText": [
    "<bold><gradient:#FFD700:#FFFF00>╔═══════════════════╗</gradient></bold>",
    "<bold><color:#FFD700>    Epic MC Server    </color></bold>",
    "<bold><gradient:#FFFF00:#FFD700>╚═══════════════════╝</gradient></bold>",
    "",
    "<color:#00FFFF>✦ Features:</color>",
    "<color:#FFFFFF>  • Custom plugins & mods</color>",
    "<color:#FFFFFF>  • Active staff team</color>",
    "<color:#FFFFFF>  • Weekly events</color>",
    "<color:#FFFFFF>  • Player economy</color>",
    "",
    "<color:#00FF00>✓ Online:</color> <color:#FFFFFF>{online}/{max}</color>",
    "",
    "<gradient:#00FFFF:#0000FF>Click to join the adventure!</gradient>"
  ],
  "playerCount": {
    "override": true,
    "current": 50,
    "max": 100
  },
  "protocol": {
    "override": true,
    "name": "Epic Server v2.0"
  }
}
```

---

### Example 3: Seasonal (Holiday)

```json
{
  "enable": true,
  "motd": {
    "line1": "<gradient:#FF0000:#FFFFFF>❄ Winter Holiday Event! ❄</gradient>",
    "line2": "<color:#FFD700>Special rewards • Festive builds • Snow fights!</color>"
  },
  "hoverText": [
    "<bold><gradient:#FF0000:#00FF00>╔═══ HOLIDAY EVENT ═══╗</gradient></bold>",
    "",
    "<color:#FFFFFF>  🎄 Christmas gifts every day!</color>",
    "<color:#FFFFFF>  ❄️  Snow-covered spawn</color>",
    "<color:#FFFFFF>  🎁 Special holiday shop</color>",
    "",
    "<gradient:#FF0000:#FFFFFF>Join the celebration!</gradient>"
  ]
}
```

---

### Example 4: Network Server

```json
{
  "enable": true,
  "motd": {
    "line1": "<bold><gradient:#5555FF:#FF55FF>MEGA NETWORK</gradient></bold> <color:#AAAAAA>| 1.21.1</color>",
    "line2": "<color:#FFD700>» Lobby</color> <color:#00FFFF>» Survival</color> <color:#FF00FF>» Creative</color> <color:#00FF00>» Minigames</color>"
  },
  "hoverText": [
    "<bold><gradient:#5555FF:#FF55FF>╔════════════════════╗</gradient></bold>",
    "<bold><gradient:#5555FF:#FF55FF>║   MEGA NETWORK   ║</gradient></bold>",
    "<bold><gradient:#FF55FF:#5555FF>╚════════════════════╝</gradient></bold>",
    "",
    "<color:#FFD700>⚡ Available Servers:</color>",
    "<color:#FFFFFF>  • Lobby</color>",
    "<color:#FFFFFF>  • Survival</color>",
    "<color:#FFFFFF>  • Creative</color>",
    "<color:#FFFFFF>  • Skyblock</color>",
    "<color:#FFFFFF>  • Minigames</color>",
    "",
    "<color:#00FF00>{online}</color> <color:#AAAAAA>players online</color>"
  ],
  "protocol": {
    "override": true,
    "name": "MEGA Network"
  }
}
```

---

### Example 5: Modded Server

```json
{
  "enable": true,
  "motd": {
    "line1": "<gradient:#FF0000:#FF7F00>⚙ Modded Survival Server ⚙</gradient>",
    "line2": "<color:#FFFFFF>Create • Tech • Magic</color> <color:#AAAAAA>| Forge 1.21.1</color>"
  },
  "hoverText": [
    "<bold><color:#FF7F00>⚙ Modded Server ⚙</color></bold>",
    "",
    "<color:#00FFFF>Mod Packs:</color>",
    "<color:#FFFFFF>  • Create</color>",
    "<color:#FFFFFF>  • Tech Reborn</color>",
    "<color:#FFFFFF>  • Botania</color>",
    "<color:#FFFFFF>  • Applied Energistics</color>",
    "",
    "<color:#FFFF00>⚠ Requires mod pack!</color>",
    "<color:#AAAAAA>Download: example.com/modpack</color>"
  ],
  "protocol": {
    "override": true,
    "name": "Modded 1.21.1"
  }
}
```

---

## Best Practices

### 1. **Keep It Concise**

MOTD lines have limited space (~59 chars per line):

```
✅ <gradient:#FFD700:#FFFF00>Epic Server</gradient>
❌ <gradient:#FFD700:#FFFF00>This is the most amazing epic super cool server ever!</gradient>
```

---

### 2. **Use Contrasting Colors**

Make text readable:

```
✅ <color:#FFD700>Gold</color> on dark background
❌ <color:#FFFFFF>White</color> on light background (hard to read)
```

---

### 3. **Test Colors**

Some clients render colors differently:

```
✅ Standard colors: #FFD700 (gold), #00FFFF (aqua)
⚠ Dark colors: #000000 (black) - might be invisible
```

---

### 4. **Informative Hover**

Use hover text to provide useful info:

```json
{
  "hoverText": [
    "<color:#00FFFF>Version:</color> <color:#FFFFFF>1.21.1 Forge</color>",
    "<color:#00FFFF>Game modes:</color> <color:#FFFFFF>Survival, Creative</color>",
    "<color:#00FFFF>Players:</color> <color:#FFFFFF>{online}/{max}</color>"
  ]
}
```

---

### 5. **Update for Events**

Change MOTD for special occasions:

```json
// Normal
{
  "line1": "<gradient:#00FFFF:#0000FF>My Server</gradient>"
}

// Event
{
  "line1": "<gradient:#FF0000:#00FF00>🎄 CHRISTMAS EVENT! 🎄</gradient>"
}
```

---

### 6. **Be Honest with Player Count**

Fake counts can backfire:

```
✅ override: false (show real count)
⚠ override: true with realistic boost (+5-10)
❌ override: true with huge fake count (loses trust)
```

---

## Troubleshooting

### MOTD Not Showing

1. **Check `enable` is `true`**
2. **Reload config:** `/paradigm reload`
3. **Restart server** (MOTD loads on startup)
4. **Refresh server list** (F5 in Minecraft)

---

### Colors Not Working

1. **Check hex format:** `#RRGGBB` (6 characters)
2. **Close tags:** Every `<color:...>` needs `</color>`
3. **Test in-game first** with `/paradigm broadcast`

---

### Text Cut Off

MOTD has character limits:
- Line 1: ~59 characters
- Line 2: ~59 characters

**Solution:** Shorten text or use abbreviations.

---

### Hover Text Not Showing

1. **Check array format** in JSON
2. **Verify JSON syntax** (commas, brackets)
3. **Test hover in game** - some clients don't support hover

---

## See Also

- [Message Parser](Message-Parser.md) - Formatting syntax
- [Commands and Permissions](Commands-and-Permissions.md) - All commands
- [Configuration](Configuration.md) - Main configuration

---

**Need help?** Join our [Discord](https://discord.com/invite/qZDcQdEFqQ)

