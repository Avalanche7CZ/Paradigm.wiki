# Message Parser

Paradigm uses one formatting/parser pipeline for chat, MOTD, announcements, restart messages, permissions panels, moderation screens, and the dashboard preview. Do not introduce a second formatting language.

## Colors

Named colors and hex colors:

```text
<color:red>Red</color>
<color:light_purple>Named color</color>
<color:#55FFFF>Hex color</color>
&#55FFFFHex shorthand
```

Legacy ampersand/section codes are converted before tag parsing:

```text
&aGreen &lBold &oItalic &nUnderline &mStrike &rReset
```

## Formatting tags

```text
<bold>Bold</bold>
<italic>Italic</italic>
<underline>Underline</underline>
<strikethrough>Strike</strikethrough>
<obfuscated>Obfuscated</obfuscated>
<reset>Reset</reset>
```

Tags can be nested. Close them in the reverse order in which they were opened.

## Gradients and effects

```text
<gradient:#22D3EE:#A78BFA>Gradient</gradient>
<gradient:red:green:blue>Named gradient</gradient>
<rainbow>Rainbow text</rainbow>
<center>Centered line</center>
```

`gradient` accepts at least two colors and also matches `gr`. The parser recognizes `hard_gradient` and `hgr` tag names as well. Verify unusual combinations in game because the browser preview is only an approximation.

## Click and hover

```text
<click:open_url:https://example.com>Open URL</click>
<click:execute:spawn>Run command</click>
<click:run_command:spawn>Run command (alternate action)</click>
<click:suggest_command:/msg >Suggest command</click>
<click:copy:some text>Copy text</click>
<hover:'Tooltip text'>Hover me</hover>
```

Supported action names are `open_url`, `run_cmd`, `run_command`, `execute`, `exec`, `suggest_command`, `cmd`, `suggest`, `copy_to_clipboard`, `copy`, `change_page`, and `page`. `run_cmd`/`run_command` strip leading slashes; `execute`/`exec` add one when missing.

Hover content can contain formatting. Click actions should only use trusted values; do not concatenate player-provided text into an execute action.

## Emojis and placeholders

```text
<emoji:star>
Welcome, {player_name}
{online_players}/{max_players}
{server_name} {server_id} {network_id}
```

Emoji names are resolved from `config/paradigm/emojis.json`. Placeholder availability depends on the module and render context. Common player placeholders include `{player_name}`, `{player_uuid}`, `{player_level}`, `{player_health}`, `{max_player_health}`, `{prefix}`, `{suffix}`, `{group}`, and `{message}` where chat is being formatted.

## Safe usage

- Keep user-facing formatting in JSON/config fields rather than hardcoding it in commands.
- Use the dashboard preview for long messages.
- Literal `<`, `>`, and `&` are not HTML. The dashboard preview preserves them without unsafe insertion or partial entity decoding.
- Close tags explicitly; malformed markup is not a replacement for validation.
