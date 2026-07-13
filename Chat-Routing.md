# Chat Routing

Paradigm classifies player chat into `PUBLIC`, `STAFF`, or `GROUP` routes. Staff mode has priority when both private modes are enabled.

Private routes are cancelled at the earliest cancellable loader hook before the normal public chat pipeline sees them. Paradigm then delivers the formatted message only to the intended staff/group recipients. This prevents normal public chat integrations from treating staff/group text as public chat in supported hooks.

The feature is configured in `config/paradigm/chat.json`:

```text
enableStaffChat
staffChatFormat
enableStaffBossBar
enableGroupChat
enablePrivateMessages
privateMessageToFormat
privateMessageFromFormat
enableCustomChatFormat
customChatFormat
enableJoinLeaveMessages
joinMessageFormat
leaveMessageFormat
enableFirstJoinMessage
firstJoinMessageFormat
```

Useful commands include:

```text
/sc [message]
/groupchat create|delete|invite|join|leave|send|list|info ...
/msg <player> <message>
/reply <message>
/socialspy
```

Mods that intentionally inspect raw network packets or process already-cancelled events can still observe private input. Paradigm cannot guarantee isolation from integrations that bypass the normal cancellable chat pipeline.
