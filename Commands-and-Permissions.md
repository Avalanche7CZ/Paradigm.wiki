# Commands and Permissions

Complete reference for all Paradigm commands and their required permissions.

---

## 📋 Table of Contents

- [Main Commands](#main-commands)
- [Restart Commands](#restart-commands)
- [Group Chat Commands](#group-chat-commands)
- [Staff Chat Commands](#staff-chat-commands)
- [Custom Commands](#custom-commands)
- [Mention Command](#mention-command)
- [Permission Nodes](#permission-nodes)

---

## Main Commands

### `/paradigm reload`
**Permission:** OP Level 2 (or `paradigm.admin.reload`)

Reload all Paradigm configuration files without restarting the server.

**Usage:**
```
/paradigm reload
```

**What gets reloaded:**
- Main configuration (`main.json`)
- Announcements (`announcements.json`)
- MOTD (`motd.json`)
- Chat (`chat.json`)
- Mentions (`mentions.json`)
- Restart (`restart.json`)
- Custom commands (`customcommands.json`)
- Language files

---

### `/paradigm broadcast <message>`
**Permission:** OP Level 2

Manually send a broadcast message to all players.

**Usage:**
```
/paradigm broadcast <message>
```

**Example:**
```
/paradigm broadcast <color:#FFD700>Server maintenance in 10 minutes!</color>
```

---

### `/paradigm actionbar <message>`
**Permission:** OP Level 2

Send a message to all players' action bar.

**Usage:**
```
/paradigm actionbar <message>
```

**Example:**
```
/paradigm actionbar <gradient:#FF0000:#00FF00>Welcome to the server!</gradient>
```

---

### `/paradigm title <title> || <subtitle>`
**Permission:** OP Level 2

Display a title and subtitle to all players.

**Usage:**
```
/paradigm title <title> || <subtitle>
```

**Example:**
```
/paradigm title <color:#FFD700>Important! || <color:#AAAAAA>Read the rules
```

---

### `/paradigm bossbar <interval> <color> <message>`
**Permission:** OP Level 2

Show a boss bar message to all players.

**Usage:**
```
/paradigm bossbar <interval> <color> <message>
```

**Colors:** `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`

**Example:**
```
/paradigm bossbar 10 PURPLE <color:#FF00FF>Event starting soon!
```

---

### `/paradigm editor`
**Permission:** OP Level 2

Manage web editor access and apply config changes.

**Usage:**
```
/paradigm editor                    - Get editor URL
/paradigm editor trust <player>     - Trust player for editor
/paradigm editor untrust <player>   - Untrust player
/paradigm editor trusted            - List trusted players
/paradigm apply <sessionId>         - Apply config changes
```

---

## Restart Commands

### `/restart now`
**Permission:** `paradigm.restart.manage` (OP Level 2)

Immediately restart the server.

**Usage:**
```
/restart now
```

**Features:**
- Bypasses scheduled restart
- Shows countdown to all players
- Kicks players with custom message
- Server must auto-restart (use systemd or script)

---

### `/restart cancel`
**Permission:** `paradigm.restart.manage` (OP Level 2)

Cancel a scheduled restart.

**Usage:**
```
/restart cancel
```

---

## Group Chat Commands

### `/groupchat create <name>`
**Permission:** `paradigm.groupchat.create`

Create a new group chat.

**Usage:**
```
/groupchat create <name>
```

**Example:**
```
/groupchat create TeamAwesome
```

---

### `/groupchat delete`
**Permission:** `paradigm.groupchat.delete` (Owner only)

Delete your group.

**Usage:**
```
/groupchat delete
```

---

### `/groupchat invite <player>`
**Permission:** `paradigm.groupchat.invite` (Owner only)

Invite a player to your group.

**Usage:**
```
/groupchat invite <player>
```

---

### `/groupchat join <group>`
**Permission:** `paradigm.groupchat.join`

Join a group (via invite or request).

**Usage:**
```
/groupchat join <group>
```

---

### `/groupchat list`
**Permission:** `paradigm.groupchat.list`

List all available groups.

**Usage:**
```
/groupchat list
```

---

### `/groupchat info <group>`
**Permission:** `paradigm.groupchat.info`

View group information.

**Usage:**
```
/groupchat info <group>
```

---

### `/groupchat leave`
**Permission:** `paradigm.groupchat.leave`

Leave your current group.

**Usage:**
```
/groupchat leave
```

---

### `/groupchat toggle`
**Permission:** `paradigm.groupchat.toggle`

Toggle group chat mode (all messages go to group).

**Usage:**
```
/groupchat toggle
```

---

### `/groupchat send <message>`
**Permission:** `paradigm.groupchat.send`

Send a message to your group (when toggle is off).

**Usage:**
```
/groupchat send <message>
```

---

### `/groupchat kick <player>`
**Permission:** `paradigm.groupchat.kick` (Owner only)

Kick a member from your group.

**Usage:**
```
/groupchat kick <player>
```

---

### `/groupchat accept <group>`
**Permission:** `paradigm.groupchat.accept`

Accept a group invite.

**Usage:**
```
/groupchat accept <group>
```

---

### `/groupchat deny <group>`
**Permission:** `paradigm.groupchat.deny`

Deny a group invite.

**Usage:**
```
/groupchat deny <group>
```

---

### `/groupchat acceptreq <player>`
**Permission:** `paradigm.groupchat.accept` (Owner only)

Accept a join request.

**Usage:**
```
/groupchat acceptreq <player>
```

---

### `/groupchat denyreq <player>`
**Permission:** `paradigm.groupchat.deny` (Owner only)

Deny a join request.

**Usage:**
```
/groupchat denyreq <player>
```

---

### `/groupchat requests`
**Permission:** `paradigm.groupchat.requests` (Owner only)

List pending join requests.

**Usage:**
```
/groupchat requests
```

---

## Staff Chat Commands

### `/sc [message]`
**Permission:** `paradigm.staffchat.use`

Send message to staff chat or toggle staff chat mode.

**Usage:**
```
/sc                    - Get staff chat status
/sc <message>          - Send to staff chat
/sc toggle             - Toggle staff chat mode
```

**Example:**
```
/sc Player X is griefing at spawn
/sc toggle
```

---

## Custom Commands

### `/customcommandsreload`
**Permission:** OP Level 2

Reload custom commands from configuration.

**Usage:**
```
/customcommandsreload
```

**Note:** Custom commands are defined in `customcommands.json` and automatically registered.

---

## Mention Command

### `/mention <message>`
**Permission:** Default (all players)

Mention players in chat with `@playername` or `@everyone`.

**Usage:**
```
/mention <message>
```

**Features:**
- Use `@playername` to mention specific players
- Use `@everyone` to mention all online players (requires permission)
- Mentioned players get notification sound
- Respects cooldowns

**Examples:**
```
@Avalanche7CZ come to spawn
@everyone Server event starting!
```

**Permissions:**
- `paradigm.mention.everyone` - Use @everyone mention
- `paradigm.mention.bypass` - Bypass mention cooldown

---

## Permission Nodes

### Admin Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `paradigm.admin.reload` | Use `/paradigm reload` | OP 2 |
| `paradigm.admin.broadcast` | Use broadcast commands | OP 2 |
| `paradigm.admin.editor` | Access web editor | OP 2 |

---

### Restart Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `paradigm.restart.manage` | Use `/restart` commands | OP 2 |

---

### Group Chat Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `paradigm.groupchat.create` | Create groups | All players |
| `paradigm.groupchat.delete` | Delete own group | All players |
| `paradigm.groupchat.invite` | Invite players | All players |
| `paradigm.groupchat.join` | Join groups | All players |
| `paradigm.groupchat.leave` | Leave group | All players |
| `paradigm.groupchat.toggle` | Toggle group mode | All players |
| `paradigm.groupchat.send` | Send to group | All players |
| `paradigm.groupchat.kick` | Kick members | All players |
| `paradigm.groupchat.accept` | Accept invites/requests | All players |
| `paradigm.groupchat.deny` | Deny invites/requests | All players |
| `paradigm.groupchat.list` | List groups | All players |
| `paradigm.groupchat.info` | View group info | All players |
| `paradigm.groupchat.requests` | View join requests | All players |

---

### Staff Chat Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `paradigm.staffchat.use` | Use staff chat | Staff/Moderators |

---

### Mention Permissions

| Permission | Description | Default |
|-----------|-------------|---------|
| `paradigm.mention.everyone` | Use @everyone | OP 2 |
| `paradigm.mention.bypass` | Bypass cooldown | OP |

---

## Permission Examples

### LuckPerms Setup

**Grant admin permissions:**
```
/lp user Avalanche7CZ permission set paradigm.admin.reload
/lp user Avalanche7CZ permission set paradigm.restart.manage
```

**Create staff group:**
```
/lp creategroup staff
/lp group staff permission set paradigm.staffchat.use
/lp group staff permission set paradigm.mention.everyone
/lp user Avalanche7CZ parent add staff
```

**Grant all group chat permissions to default group:**
```
/lp group default permission set paradigm.groupchat.*
```

---

## Notes

- **OP Level 2:** Required for most admin commands
- **Auto-Registration:** Custom commands are automatically registered from config
- **Cooldowns:** Configurable per feature (mentions, group invites, etc.)
- **Bypass Permissions:** Most features have `.bypass` permission for cooldowns

---

## See Also

- [Custom Commands Guide](Custom-Commands-Guide.md) - Create your own commands
- [Message Parser](Message-Parser.md) - Formatting, colors, and tags
- [Configuration](Configuration.md) - Configure all features

---

**Need help?** Join our [Discord](https://discord.com/invite/qZDcQdEFqQ)

