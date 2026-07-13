# Homes Warps and Teleports

Paradigm provides homes, `/back`, spawn, named warps, and player-to-player teleport requests. Broad command-family switches are in `main.json`; cooldowns and warmups are in `cooldowns.json`.

## Homes and back

```text
/sethome <name>
/home <name>
/delhome <name>
/homes
/back
```

Home names use command-safe characters (`A-Z`, `a-z`, `0-9`, `_`, `-`) and are limited to 32 characters.

`/back` records a previous location only after a teleport succeeds. A death location is also saved so a respawned player can return to it. Failed cross-dimension/platform teleports must not overwrite the last useful back location.

## Spawn

```text
/spawn
/setspawn
```

The configured spawn location is stored in `main.json` (`spawnWorld`, coordinates, yaw, and pitch). `/setspawn` updates it through the command workflow.

## Warps

```text
/warp <name>
/warps
/setwarp <name>
/delwarp <name>
/warpinfo <name>
```

Warp names follow the same safe naming rule as homes. Access requires either:

```text
paradigm.warp.<name>
paradigm.warp.*
```

The wildcard is intended for administrators by default. SQL-backed warp lookup is case-normalized so mixed-case stored names remain usable from lowercase commands and dashboard/list clicks.

## TPA

```text
/tpa <player>
/tpahere <player>
/tpaccept
/tpdeny
/tpcancel
```

The request is consumed only after an accepted teleport actually succeeds. A failed platform teleport does not report a false success or destroy a still-actionable request.

## Cooldowns and warmups

`config/paradigm/cooldowns.json` contains per-command cooldown and teleport warmup settings for home, back, spawn, warp, TPA, TPA-here, and TPA-accept.

- Cooldown: delay before the same player can use the command again.
- Warmup: delay before the teleport/action executes.

Use the dashboard Cooldowns page to avoid confusing numeric units. Changes should be reloaded through Paradigm so current schedulers and command state are updated together.

## Command conflicts

If another mod supplies `/home` or `/warp`, disable the corresponding Paradigm command. Disabled commands release their roots. Re-enable and reload command registration when Paradigm should own the root again.

See [[Commands and Permissions]] for ownership and permission fallback behavior.
