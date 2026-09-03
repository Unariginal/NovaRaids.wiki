# Raid_List.json

The `/raid list` GUI — shows every active raid a player can see, with a different item template depending on whether the raid is joinable, requires a pass, or is already in progress. Located at `<config>/NovaRaids/Guis/Raid_List.json`.

> [!IMPORTANT]
> The old single `raid_display_item` with an `item_lore` map of variants (`joinable`/`requires_pass`/`in_progress`) is gone. There are now **three separate top-level items** — `joinable_raid_item`, `pass_required_raid_item`, `in_progress_raid_item` — one per raid state a player can see in the list. Each fully supports its own `symbol`/`item`/`item_name`/`item_lore`, so each state can have its own icon and name, not just different lore.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "Active Raids",
  "use_hopper_gui": false,
  "rows": 6,
  "gui_layout": [
    "#########",
    "#########",
    "#########",
    "#########",
    "#########",
    "P___C___N"
  ],
  "joinable_raid_item": {
    "symbol": "#",
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>[ID: %raid_id%] %boss_name%",
    "item_lore": [
      "<gray>HP: %raid_health%/%raid_max_health%",
      "<gray>Category: %raid_category%",
      "<gray>Phase: %raid_phase%",
      "<gray>Players: %raid_player_count%/%raid_max_players%",
      "<gray>Raid Timer: %raid_timer%",
      "<green>Click to join this raid!"
    ]
  },
  "pass_required_raid_item": {
    "symbol": "#",
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>[ID: %raid_id%] %boss_name%",
    "item_lore": [
      "<gray>HP: %raid_health%/%raid_max_health%",
      "<gray>Category: %raid_category%",
      "<gray>Phase: %raid_phase%",
      "<gray>Players: %raid_player_count%/%raid_max_players%",
      "<gray>Raid Timer: %raid_timer%",
      "<red>This raid requires a pass!"
    ]
  },
  "in_progress_raid_item": {
    "symbol": "#",
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>[ID: %raid_id%] %boss_name%",
    "item_lore": [
      "<gray>HP: %raid_health%/%raid_max_health%",
      "<gray>Category: %raid_category%",
      "<gray>Phase: %raid_phase%",
      "<gray>Players: %raid_player_count%/%raid_max_players%",
      "<gray>Raid Timer: %raid_timer%",
      "<red>This raid has already begun!"
    ]
  },
  "background_item": {
    "symbol": "_",
    "item": { "id": "minecraft:air" },
    "item_name": "",
    "item_lore": []
  },
  "previous_item": {
    "symbol": "P",
    "item": { "id": "minecraft:arrow" },
    "item_name": "Previous",
    "item_lore": []
  },
  "close_item": {
    "symbol": "C",
    "item": { "id": "minecraft:barrier" },
    "item_name": "Close",
    "item_lore": []
  },
  "next_item": {
    "symbol": "N",
    "item": { "id": "minecraft:arrow" },
    "item_name": "Next",
    "item_lore": []
  }
}
```
</details>

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `gui_title` | string | `"Active Raids"` | Title of the menu. |
| `use_hopper_gui` | boolean | `false` | If `true`, opens as a 5-slot hopper window instead of a chest GUI; `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `6` | Chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | 6-row grid, `P___C___N` bottom row | ASCII layout, one string per row, each character a symbol mapped to an item. |
| `background_item` | GUI item | air, blank | Filler for unmapped slots. |
| `previous_item` | GUI item | arrow, "Previous" | Previous-page button. |
| `close_item` | GUI item | barrier, "Close" | Closes the menu. |
| `next_item` | GUI item | arrow, "Next" | Next-page button. |

Every item field (`item`) is a nested [item object](Config.json#item-object-format) — `{"id": "minecraft:...", "count": 1}`, with `count` optional (defaults to `1`) and component data available under `item.components`. The old `item_data` field no longer exists.

## Raid State Items

One entry is generated per active raid the player can see, using whichever of the three templates below matches that raid's state. All three share the identical `symbol`/`item`/`item_name`/`item_lore` shape and only differ in their defaults:

| Field | `joinable_raid_item` | `pass_required_raid_item` | `in_progress_raid_item` |
|---|---|---|---|
| Shown for | A raid the player can freely walk up and join. | A raid that needs a [Raid Pass](Raid_Pass.json) (or [Voucher](Raid_Voucher.json)) to join. | A raid that has already left the setup phase. |
| `symbol` | `#` | `#` | `#` |
| `item` | `cobblemon:pokemon_model` | `cobblemon:pokemon_model` | `cobblemon:pokemon_model` |
| `item_name` | `<light_purple>[ID: %raid_id%] %boss_name%` | `<light_purple>[ID: %raid_id%] %boss_name%` | `<light_purple>[ID: %raid_id%] %boss_name%` |
| `item_lore` (last line) | `<green>Click to join this raid!` | `<red>This raid requires a pass!` | `<red>This raid has already begun!` |

The first five lore lines (HP, Category, Phase, Players, Raid Timer) are identical across all three by default. Since each item supports the full GUI item shape independently, you can give each state its own icon and name too — the defaults above just vary the lore's last line and reuse the same icon/name.

## Placeholders

Lore and title placeholders use the flat PlaceholderAPI names from [Placeholders](Placeholders):

| Placeholder | Description |
|---|---|
| `%raid_id%` | ID of the raid, used for commands like `/raid join`. |
| `%boss_name%` | Boss display name. |
| `%raid_health%` / `%raid_max_health%` | Current / maximum boss HP. |
| `%raid_category%` | Category display name. |
| `%raid_phase%` | Current raid phase. |
| `%raid_player_count%` / `%raid_max_players%` | Current / maximum player count. |
| `%raid_timer%` | Time since the raid started. |

> [!IMPORTANT]
> The old dotted-style placeholders (`%raid.id%`, `%boss.name%`, `%boss.currenthp%`, etc.) no longer work.

## See Also
- [Raid_Pass.json](Raid_Pass.json) — the pass-pick GUI a `pass_required_raid_item` raid routes into.
- [Raid_Voucher.json](Raid_Voucher.json) — the voucher-pick GUI, same underlying structure.
- [Raid_Queue.json](Raid_Queue.json) — the equivalent GUI for queued (not-yet-running) raids.
- [Config.json](Config.json) — defines the [item object format](Config.json#item-object-format) used by `item` fields here.
