# Message Parser - Colors, Tags & Formatting

Complete guide to Paradigm's advanced message formatting system with RGB colors, gradients, click events, and more.

---

## 📋 Table of Contents

- [Introduction](#introduction)
- [Color Formats](#color-formats)
- [Text Formatting](#text-formatting)
- [Gradients](#gradients)
- [Special Effects](#special-effects)
- [Interactive Elements](#interactive-elements)
- [Advanced Features](#advanced-features)
- [Examples](#examples)

---

## Introduction

Paradigm's message parser supports multiple formatting systems:

- ✅ **RGB Hex Colors** - `<color:#RRGGBB>`
- ✅ **Named Colors** - `<color:red>`, `<color:gold>`
- ✅ **Legacy Codes** - `&c`, `&l`, `&r`
- ✅ **Gradients** - `<gradient:#FF0000:#00FF00>`
- ✅ **Rainbow Effect** - `<rainbow>`
- ✅ **Click Events** - `<click:...>`
- ✅ **Hover Text** - `<hover:...>`
- ✅ **Emojis** - `:smile:`, `:heart:`

---

## Color Formats

### RGB Hex Colors

Use any hex color with full RGB support:

```
<color:#FF0000>Red text</color>
<color:#00FF00>Green text</color>
<color:#0000FF>Blue text</color>
<color:#FFD700>Gold text</color>
<color:#FF00FF>Magenta text</color>
```

**Result:**
- 🔴 Red text
- 🟢 Green text
- 🔵 Blue text
- 🟡 Gold text
- 🟣 Magenta text

---

### Named Colors

Convenient color names for common colors:

```
<color:red>Red</color>
<color:gold>Gold</color>
<color:aqua>Aqua</color>
<color:white>White</color>
<color:gray>Gray</color>
```

**Available named colors:**
- `red`, `dark_red`
- `green`, `dark_green`
- `blue`, `dark_blue`
- `aqua`, `dark_aqua`
- `yellow`, `gold`
- `purple`, `light_purple`, `dark_purple`
- `white`, `gray`, `dark_gray`, `black`

---

### Legacy Color Codes

Traditional Minecraft color codes with `&`:

```
&cRed
&6Gold
&bAqua
&fWhite
&7Gray
```

**Color Codes:**
- `&0` - Black
- `&1` - Dark Blue
- `&2` - Dark Green
- `&3` - Dark Aqua
- `&4` - Dark Red
- `&5` - Dark Purple
- `&6` - Gold
- `&7` - Gray
- `&8` - Dark Gray
- `&9` - Blue
- `&a` - Green
- `&b` - Aqua
- `&c` - Red
- `&d` - Light Purple
- `&e` - Yellow
- `&f` - White

---

## Text Formatting

### Bold

```
<bold>Bold text</bold>
&lBold text&r
```

---

### Italic

```
<italic>Italic text</italic>
&oItalic text&r
```

---

### Underline

```
<underline>Underlined text</underline>
&nUnderlined text&r
```

---

### Strikethrough

```
<strikethrough>Crossed out text</strikethrough>
&mCrossed out text&r
```

---

### Obfuscated

```
<obfuscated>Magic text</obfuscated>
&kMagic text&r
```

---

### Combining Formats

```
<bold><color:#FFD700>Bold Gold Text</color></bold>
<italic><underline><color:#00FFFF>Italic Underlined Aqua</color></underline></italic>
&l&6Bold Gold&r
```

---

## Gradients

### Two-Color Gradient

```
<gradient:#FF0000:#00FF00>This text fades from red to green</gradient>
```

**Result:** Each character smoothly transitions from red to green.

---

### Multi-Color Gradient

```
<gradient:#FF0000:#FFFF00:#00FF00>Red to Yellow to Green</gradient>
```

**Result:** Gradient through multiple colors.

---

### Gradient Examples

```
<gradient:#FFD700:#FFFF00>Golden Gradient</gradient>
<gradient:#FF00FF:#00FFFF>Magenta to Cyan</gradient>
<gradient:#FF0000:#FF7F00:#FFFF00:#00FF00:#0000FF:#4B0082:#9400D3>Rainbow Gradient</gradient>
```

---

## Special Effects

### Rainbow Effect

Animated rainbow colors (each character different color):

```
<rainbow>This text is rainbow colored!</rainbow>
```

**Result:** Each letter has a different color from the rainbow spectrum.

---

### Reset Formatting

```
<color:#FF0000>Red <reset>Back to normal</reset></color>
&cRed &rBack to normal
```

---

## Interactive Elements

### Click Events

#### Open URL

```
<click:open_url:https://example.com><color:#5555FF><underline>Click here</underline></color></click>
```

**Result:** Clickable link that opens URL in browser.

---

#### Run Command

```
<click:run_command:/spawn><color:#00FF00>Click to teleport to spawn</color></click>
```

**Result:** Clicking runs `/spawn` command.

---

#### Suggest Command

```
<click:suggest_command:/msg Avalanche7CZ ><color:#FFD700>Click to send message</color></click>
```

**Result:** Clicking puts `/msg Avalanche7CZ ` in chat box.

---

#### Copy to Clipboard

```
<click:copy_to_clipboard:play.example.com><color:#AAAAAA>Click to copy server IP</color></click>
```

**Result:** Clicking copies text to clipboard.

---

### Hover Text

#### Simple Hover

```
<hover:show_text:This is tooltip text><color:#FFD700>Hover over me!</color></hover>
```

**Result:** Shows tooltip when hovering.

---

#### Multi-Line Hover

```
<hover:show_text:<color:#FFD700>Line 1</color>
<color:#00FFFF>Line 2</color>
<color:#FF00FF>Line 3</color>><color:#FFFFFF>Hover for info</color></hover>
```

**Result:** Multi-line colored tooltip.

---

#### Hover with Formatting

```
<hover:show_text:<bold><color:#FF0000>Important!</color></bold>
<color:#AAAAAA>This is a warning message</color>><color:#FFFF00>⚠ Warning</color></hover>
```

---

### Combining Click and Hover

```
<click:open_url:https://discord.gg/xyz><hover:show_text:<color:#5865F2>Click to join our Discord!</color>><color:#5865F2><bold>[Discord]</bold></color></hover></click>
```

**Result:** Clickable with hover tooltip.

---

## Advanced Features

### Centering Text

```
<center><gradient:#FFD700:#FFFF00>★ Welcome to the Server! ★</gradient></center>
```

**Result:** Text centered in chat.

---

### Emojis

Use emoji shortcodes:

```
:smile: Hello! :heart:
Welcome :star: to the server :wave:
```

**Configuration:** Emojis defined in `chat.json` → `emojis` section.

**Example emoji config:**
```json
{
  "emojis": {
    "smile": "😊",
    "heart": "❤",
    "star": "⭐",
    "wave": "👋",
    "fire": "🔥",
    "diamond": "💎"
  }
}
```

---

### Placeholders

Use placeholders in messages:

#### Player Placeholders
- `{player_name}` - Player's name
- `{player_uuid}` - Player's UUID
- `{player_display_name}` - Player's display name

#### Server Placeholders
- `{online_players}` - Current online player count
- `{max_players}` - Maximum players
- `{tps}` - Server TPS (if available)

**Example:**
```
<color:#00FF00>Welcome {player_name}!</color>
<color:#AAAAAA>Players online: {online_players}/{max_players}</color>
```

---

### Announcement Prefix

Use `{Prefix}` placeholder in announcements:

```json
{
  "globalMessages": [
    "{Prefix}<color:#FFFFFF>Server maintenance in 10 minutes!</color>"
  ]
}
```

With prefix: `<bold><color:#00FFFF>[Announcement]</color></bold> `

**Result:** 
**[Announcement]** Server maintenance in 10 minutes!

---

## Examples

### Example 1: Welcome Message

```
<gradient:#FFD700:#FFFF00>✦ Welcome to the Server! ✦</gradient>
<color:#FFFFFF>Enjoy your stay, <color:#00FFFF>{player_name}</color>!</color>
<click:open_url:https://example.com/rules><hover:show_text:<color:#FFD700>Click to read server rules</color>><color:#5555FF><underline>Click here for rules</underline></color></hover></click>
```

---

### Example 2: Join Message

```
<color:#00FF00>+</color> <color:#FFFFFF>{player_name}</color> <color:#AAAAAA>joined the server</color>
<color:#AAAAAA>Players online: <color:#00FFFF>{online_players}</color>/<color:#00FFFF>{max_players}</color></color>
```

---

### Example 3: Announcement

```
<bold><color:#FF0000>⚠ IMPORTANT ⚠</color></bold>
<color:#FFFFFF>Server restart in <color:#FFD700>5 minutes</color>!</color>
<color:#AAAAAA>Please finish what you're doing and find a safe spot.</color>
```

---

### Example 4: Staff Message

```
<bold><color:#FF0000>[STAFF]</color></bold> <color:#FFFFFF>{player_name}</color><color:#AAAAAA>:</color> <color:#FFFFFF>{message}</color>
```

---

### Example 5: Group Chat

```
<color:#55FF55>[Group: {group_name}]</color> <color:#FFFFFF>{player_name}</color><color:#AAAAAA>:</color> <color:#FFFFFF>{message}</color>
```

---

### Example 6: Mention

```
<bold><color:#FFD700>@{mentioned_player}</color></bold> <click:suggest_command:/msg {mentioned_player} ><hover:show_text:<color:#00FFFF>Click to reply</color>><color:#AAAAAA>(click to reply)</color></hover></click>
```

---

### Example 7: Clickable Server Info

```
<gradient:#00FFFF:#0000FF>━━━━━━━━━━ Server Info ━━━━━━━━━━</gradient>

<click:open_url:https://example.com><hover:show_text:<color:#5555FF>Click to open website</color>><color:#FFD700>🌐 Website</color></hover></click>

<click:open_url:https://discord.gg/xyz><hover:show_text:<color:#5865F2>Join our Discord!</color>><color:#5865F2>💬 Discord</color></hover></click>

<click:copy_to_clipboard:play.example.com><hover:show_text:<color:#00FF00>Click to copy IP</color>><color:#00FF00>📋 Server IP</color></hover></click>

<gradient:#0000FF:#00FFFF>━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━</gradient>
```

---

### Example 8: Shop Menu

```
<center><gradient:#FFD700:#FFFF00>★ Server Shop ★</gradient></center>

<click:run_command:/buy diamond><hover:show_text:<color:#00FFFF>Price: $100</color>
<color:#AAAAAA>Click to buy</color>><color:#FFFFFF>💎 Diamond <color:#FFD700>$100</color></color></hover></click>

<click:run_command:/buy emerald><hover:show_text:<color:#00FF00>Price: $75</color>
<color:#AAAAAA>Click to buy</color>><color:#FFFFFF>💚 Emerald <color:#FFD700>$75</color></color></hover></click>

<click:run_command:/buy gold><hover:show_text:<color:#FFD700>Price: $50</color>
<color:#AAAAAA>Click to buy</color>><color:#FFFFFF>🟡 Gold <color:#FFD700>$50</color></color></hover></click>
```

---

## Best Practices

### 1. **Close All Tags**
```
✅ <color:#FF0000>Text</color>
❌ <color:#FF0000>Text
```

### 2. **Proper Tag Nesting**
```
✅ <bold><color:#FFD700>Text</color></bold>
❌ <bold><color:#FFD700>Text</bold></color>
```

### 3. **Use RGB for Precision**
```
✅ <color:#FFD700>   (exact gold color)
❌ <color:yellow>    (Minecraft yellow, different shade)
```

### 4. **Gradient Lengths**
Use gradients on longer text for best effect:
```
✅ <gradient:#FF0000:#00FF00>This is a long gradient text that looks great!</gradient>
❌ <gradient:#FF0000:#00FF00>Hi</gradient>  (too short)
```

### 5. **Hover Text Clarity**
Keep hover text concise and informative:
```
✅ <hover:show_text:<color:#FFD700>Click to teleport to spawn</color>>
❌ <hover:show_text:Click here to go to the spawn point where you will be teleported...>
```

---

## Troubleshooting

### Colors Not Showing?

1. **Check closing tags:** Every `<color:...>` needs `</color>`
2. **Verify hex format:** Must be 6 characters: `#RRGGBB`
3. **Check nesting:** Inner tags must close before outer tags

### Gradients Not Working?

1. **Minimum 2 colors** required
2. **Text length:** Gradients need longer text
3. **Valid hex colors:** Each color must be valid hex

### Click Events Not Working?

1. **Proper syntax:** `<click:type:value>text</click>`
2. **Valid types:** `open_url`, `run_command`, `suggest_command`, `copy_to_clipboard`
3. **URL format:** Must start with `http://` or `https://`

---

## See Also

- [Commands and Permissions](Commands-and-Permissions.md) - Available commands
- [Custom Commands Guide](Custom-Commands-Guide.md) - Create commands
- [Configuration](Configuration.md) - Configure features

---

**Need help?** Join our [Discord](https://discord.com/invite/qZDcQdEFqQ)

