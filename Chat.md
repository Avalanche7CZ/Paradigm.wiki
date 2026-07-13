# Chat

Chat configuration is stored in `config/paradigm/chat.json`. Mentions use `config/paradigm/mentions.json`. The broad module switches are in `main.json`.

## Public chat format

Enable `enableCustomChatFormat` and edit `customChatFormat`. The default model supports player metadata and message placeholders such as:

```text
{prefix} {player_name} {suffix} {group} {message}
```

Example:

```text
{prefix}<color:white>{player_name}</color><color:dark_gray> » </color><color:gray>{message}</color>
```

The prefix/suffix/group values come from Paradigm internal group metadata when that system is enabled. When internal permissions are disabled, integrations such as LuckPerms may supply metadata where supported.

## Private messages

`enablePrivateMessages` controls `/msg`, `/tell`, `/w`, `/whisper`, `/reply`, and `/r`. Separate sender and recipient formats are configured by:

```text
privateMessageToFormat
privateMessageFromFormat
```

Players can use `/ignore <player>` and `/unignore <player>`. Authorized staff can use `/socialspy` for the supported private-message workflow.

## Staff and group chat

- `/sc` uses the staff-chat route and `staffChatFormat`.
- `/groupchat` uses the group-chat route.
- `enableStaffChat`, `enableStaffBossBar`, and `enableGroupChat` control these paths.

Paradigm classifies a player message as `PUBLIC`, `STAFF`, or `GROUP` at an early cancellable platform hook. Staff/group messages are cancelled from the normal public pipeline and delivered only by Paradigm. This prevents ordinary Discord/public-chat integrations from relaying them.

A mod that intentionally reads raw packets or consumes cancelled events can still observe traffic; Paradigm cannot guarantee compatibility with that behavior. See [[Chat Routing]] for implementation details.

## Join and leave messages

The real chat model includes:

```text
enableJoinLeaveMessages
joinMessageFormat
leaveMessageFormat
enableFirstJoinMessage
firstJoinMessageFormat
```

These fields use the shared formatting parser. The dashboard gives each formatted field its own collapsible preview so editing one field does not accidentally preview another.

## Mentions

The mention config controls:

- mention symbol;
- individual and everyone messages;
- individual/everyone title messages;
- chat/title/subtitle notification switches;
- sender feedback;
- separate rate limits;
- appended chat prefix.

Use the dashboard Chat page for a searchable placeholder list and field-local previews. Placeholders are contextual: a private-message field should not be assumed to support every placeholder from MOTD or tablist.

## Formatting

All fields use [[Message Parser]]. Example:

```text
<hover:'Player profile'><color:aqua>{player_name}</color></hover><color:gray>: {message}</color>
```

Do not add untrusted player text inside click-command tags. Normal `{message}` output should remain normal message content, not become part of a command action.
