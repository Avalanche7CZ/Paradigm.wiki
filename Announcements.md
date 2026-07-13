# Announcements

Announcements are configured in `config/paradigm/announcements.json` and enabled by `announcementsEnable` in `main.json`.

Paradigm has four independent channels: global chat, actionbar, title/subtitle, and bossbar. Each channel has its own enabled state, interval, and message list.

## Order mode

`orderMode` accepts:

- `SEQUENTIAL` - advance through the list in order;
- `RANDOM` - choose messages randomly.

An invalid interval is rejected/normalized by the config handler instead of breaking scheduler startup.

## Global chat announcements

The relevant fields are:

```text
globalEnable
globalInterval
globalMessages
prefix
headerAndFooter
header
footer
sound
```

`globalInterval` is the channel interval in seconds. Each entry in `globalMessages` is one formatted announcement. Header/footer wrapping and sound apply to this channel according to their switches.

## Actionbar

```text
actionbarEnable
actionbarInterval
actionbarMessages
```

Use short messages; actionbar space is limited by the Minecraft client.

## Titles

```text
titleEnable
titleInterval
titleMessages
```

The current persisted list represents title and subtitle in one string separated by:

```text
Title text || Subtitle text
```

The dashboard presents these as separate structured inputs and converts back to the compatible string representation. A legacy row that cannot be parsed is kept editable rather than discarded.

## Bossbar

```text
bossbarEnable
bossbarInterval
bossbarColor
bossbarTime
bossbarMessages
```

Supported color values in the current editor/runtime are:

```text
BLUE GREEN PINK PURPLE RED WHITE YELLOW
```

`bossbarTime` is the display duration. Do not confuse it with `bossbarInterval`, which schedules the next announcement.

## Dashboard workflow

The Announcements page provides add, duplicate, delete, and reorder controls. Every message row owns its own collapsed preview; expanding one row previews that row only. Blank channels use a compact empty state rather than a large empty editor.

Formatting is shared with [[Message Parser]]. Preview output is an approximation of Minecraft components and is built from safe DOM nodes, not inserted as untrusted HTML.

## Troubleshooting

- No announcements: verify both `announcementsEnable` and the channel's `*Enable` value.
- Wrong order: verify `orderMode` spelling and reload the module.
- Title subtitle is missing: use the exact ` || ` separator when editing JSON manually.
- Bossbar does not appear: check the channel interval, duration, color, and that the player is online when it fires.
