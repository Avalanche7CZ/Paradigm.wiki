## Motd Tags

- **Link Tag**
  - **Format:** `[link=URL]`
  - **Functionality:** Displays clickable links in the chat message.

- **Command Tag**
  - **Format:** `[command=command]`
  - **Functionality:** Executes commands when clicked in the chat message.

- **Hover Tag**
  - **Format:** `[hover=hover text]`
  - **Functionality:** Displays additional information when hovering over text in the chat message.

- **Divider Tag**
  - **Format:** `[divider]`
  - **Functionality:** Inserts a visual divider line (`--------------------`) in the chat message.

- **Title Tag**
  - **Format:** `[title=title text]`
  - **Functionality:** Display a title

- **Subtitle Tag**
  - **Format:** `[subtitle=subtitle text]`
  - **Functionality:** Display a subtitle

### Example config:
```json
{
  "motdLines": [
    "&6====================================================",
    "&a[center]&bWelcome to &dOur Awesome Server!&b[/center]",
    "&a[title=Welcome Message]",
    "&a[subtitle=Welcome Message]",
    "&aHello &b{player}&a, and welcome!",
    "&7This is the Message of the Day to inform you about server features.",
    "&3",
    "&9[divider]",
    "&bServer Website: &c[link=http://example.com]&b (Click to visit!)",
    "&bJoin our Discord: &c[link=https://discord.gg/yourdiscord]&b (For community & support)",
    "&9[divider]",
    "&3",
    "&eCommands to get started:",
    "&7- &bType &3[command=rules] &7to see server rules.",
    "&7- &bType &3[command=shop] &7to visit our webshop.",
    "&3",
    "&e[hover=&aServer Info]Hover over me to see server information![/hover]",
    "&dYour current health is: &f{player_health}&d/&f{max_player_health}",
    "&dYour level is: &f{player_level}",
    "&3",
    "&6===================================================="
  ]
}
```
