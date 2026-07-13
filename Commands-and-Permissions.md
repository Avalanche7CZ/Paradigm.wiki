# Commands and Permissions

Paradigm registers commands through one command catalog. A command toggle controls both registration and conflicting-root ownership: an enabled Paradigm command may own its root, while a disabled command leaves that root available to vanilla or another mod.

## Main command families

### Navigation and utility

```text
/sethome /home /delhome /homes /back
/spawn /setspawn
/warp /warps /setwarp /delwarp /warpinfo
/tpa /tpahere /tpaccept /tpdeny /tpcancel
/seen /ignore /unignore
/gamemode /gmc /creative /gms /survival /gma /adventure /gmsp /spectator
/fly /clearinv /ci /speed /feed /heal
/day /night /sun /rain /thunder
```

### Chat and social

```text
/msg /tell /w /whisper
/reply /r
/sc
/groupchat
/mention
/socialspy
```

### Moderation

```text
/kick
/ban /tempban /unban /pardon
/ipban /tempipban /unipban
/mute /tempmute /unmute
/warn
/setjail /jail /unjail
/history
/paradigm punishment info <id>
/paradigm punishment revoke <id> [reason]
/paradigm punishment history <player>
```

### Admin utilities

```text
/vanish /god
/invsee /endersee
/repair /enchant
/sudo /near /whois /top /jump
```

### Paradigm administration

```text
/paradigm help
/paradigm reload [config]
/paradigm command list|search|status|enable|disable|reload
/paradigm storage status|test|migrate ...
/paradigm dashboard open|status|start|stop|reload|token
/paradigm audit recent|player <name>|type <type>
/paradigm perms
/paradigm permission check|explain|nodes|migrate ...
/paradigm group ...
/customcommandsreload
/editor
```

Exact argument completion depends on the loader's command builder and the target command. Use `/paradigm help` in-game for the registered tree.

## Command toggles

Command state is persisted in `config/paradigm/commands.json`. High-level module switches live in `config/paradigm/main.json`, including:

- `homeCommandsEnable`
- `tpaCommandsEnable`
- `warpCommandsEnable`
- `spawnCommandsEnable`
- `moderationCommandsEnable`
- `adminUtilityCommandsEnable`
- `gamemodeCommandsEnable`
- `flyCommandEnable`
- `clearInventoryCommandEnable`
- `timeWeatherCommandsEnable`
- `speedCommandEnable`
- `feedCommandEnable`
- `healCommandEnable`

Disable a command through `/paradigm command disable <id>` or the dashboard Command Settings page. The root is then released; Paradigm does not reserve or remove a replacement command while disabled.

`forceCommandPriorityEnable` controls whether enabled Paradigm roots are allowed to override conflicting roots. It does not turn disabled commands back on.

## Permission fallback order

For an online player, a normal permission check uses the following sources:

1. LuckPerms cached metadata when a defined result exists.
2. Paradigm's internal cache/API when `internalPermissionsEnable` is enabled.
3. The platform/vanilla operator fallback for commands that define one.

If internal permissions are disabled, Paradigm skips its internal groups and continues with the external/platform path. Permission checks do not query SQL on demand.

## Permission administration

When internal permissions are enabled:

```text
/paradigm perms
/paradigm group list
/paradigm group add <group>
/paradigm group remove <group>
/paradigm group info <group>
/paradigm group parent add <group> <parent>
/paradigm group parent remove <group> <parent>
/paradigm group perm add <group> <node> [flags]
/paradigm group perm deny <group> <node> [flags]
/paradigm group perm remove <group> <node> [flags]
/paradigm group perm remove-id <group> <assignment-id>
/paradigm group user add <player> <group> [flags]
/paradigm group user remove <player> <group> [flags]
/paradigm group user perm add <player> <node> [flags]
/paradigm group user perm deny <player> <node> [flags]
/paradigm group user perm remove <player> <node> [flags]
/paradigm group user perm remove-id <player> <assignment-id>
```

Permission mutations support repeatable context flags and expiry:

```text
--context server=current
--context server=<server-id>
--context network=current
--context network=<network-id>
--context world=<world-id>
--context dimension=<dimension-id>
--expires 30d
--permanent
```

No flags means a global permanent assignment. Group parents are intentionally global and permanent; context/expiry flags are not supported for parent relationships.

Assignments have stable IDs. Removing a node without a context targets only the global assignment. If a node/context match is ambiguous, Paradigm refuses to delete silently and shows IDs for exact removal.

## External command permissions

With `externalCommandPermissionsEnable=true`, Paradigm discovers command permission nodes from Minecraft and supported mod/loader APIs. Nodes are stored in `config/paradigm/discovered_permissions.json`.

`externalCommandPermissionMode` defaults to `deny_only`: explicit denies block a command while existing behavior remains allowed. `strict` requires an explicit allow or operator fallback.

## Configuration files

```text
config/paradigm/main.json
config/paradigm/commands.json
config/paradigm/cooldowns.json
config/paradigm/permissions.json
config/paradigm/discovered_permissions.json
```

Use the dashboard or reload commands where possible so validation, cache refresh, root ownership, and audit behavior remain consistent.
