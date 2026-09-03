# Raid_History.json

Defines the GUI shown by `/raid history <category>`, which browses every completed raid (won, lost, or expired) for that category. Located at `NovaRaids/Guis/Raid_History.json`.

Every completed raid is automatically saved to a per-category history log. Players can browse it in-game with the `/raid history <category>` command — see [Commands](Commands#raid-management) for the full command reference. This file controls how each past raid is displayed in that browsing GUI.

> [!CAUTION]
> The default lore's last line ("Click for more details!") is aspirational — clicking an entry doesn't currently do anything further; the drill-down/details view for a single history entry hasn't been wired up yet. Only navigation (previous/next/close) and browsing the list itself works right now.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "Raid History",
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
  "raid_display_item": {
    "symbol": "#",
    "item": {
      "id": "cobblemon:pokemon_model"
    },
    "item_name": "<light_purple>%history_boss_name%",
    "item_lore": [
      "Status: %history_status%",
      "",
      "Level: %history_boss_level%",
      "Modifier: %history_modifier%",
      "Category: %history_category%",
      "",
      "Players: %history_player_count%",
      "Health: %history_health%",
      "Duration: %history_duration%",
      "",
      "<gray>Click for more details!"
    ]
  },
  "background_item": {
    "symbol": "_",
    "item": {
      "id": "minecraft:air"
    },
    "item_name": "",
    "item_lore": []
  },
  "previous_item": {
    "symbol": "P",
    "item": {
      "id": "minecraft:arrow"
    },
    "item_name": "Previous",
    "item_lore": []
  },
  "close_item": {
    "symbol": "C",
    "item": {
      "id": "minecraft:barrier"
    },
    "item_name": "Close",
    "item_lore": []
  },
  "next_item": {
    "symbol": "N",
    "item": {
      "id": "minecraft:arrow"
    },
    "item_name": "Next",
    "item_lore": []
  }
}
```
</details>

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `gui_title` | string | `"Raid History"` | Title of the GUI. |
| `use_hopper_gui` | boolean | `false` | If `true`, this GUI opens as a 5-slot hopper window instead of a chest GUI, and `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `6` | Number of chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | see above | ASCII layout of the GUI, one string per row, each character a symbol mapped to an item below. |
| `raid_display_item` | object | — | One entry generated per past raid in the category being browsed. See [GUI Items](#gui-items) below. |
| `background_item` | object | — | Filler item. Same shape as every other GUI. |
| `previous_item` | object | — | Previous-page navigation item. Same shape as every other GUI. |
| `close_item` | object | — | Close-GUI item. Same shape as every other GUI. |
| `next_item` | object | — | Next-page navigation item. Same shape as every other GUI. |

## GUI Items

Each of `raid_display_item`, `background_item`, `previous_item`, `close_item`, and `next_item` shares this shape:

| Field | Type | Description |
|---|---|---|
| `symbol` | string | The character in `gui_layout` this item maps to. |
| `item` | object | A nested item object: `{"id": "minecraft:...", "count": 1}`. `count` is optional (defaults to `1`); component data can go under `item.components` following vanilla's item component format if needed. |
| `item_name` | string | Display name of the item. |
| `item_lore` | string array | Lore lines of the item. |

> [!NOTE]
> This reuses the same `RaidItemGuiConfig` shape as [Raid_Pass.json](Raid_Pass.json) and [Raid_Voucher.json](Raid_Voucher.json) — a single display item, one entry generated per record, just with different default text and placeholders.

Requires the `novaraids.history` permission node to run `/raid history <category>` at all.

## Placeholders

`raid_display_item`'s name and lore use the History placeholder group — these are separate from the regular active-raid placeholders in [Placeholders](Placeholders) since they read from a saved history record rather than a live raid. There are roughly 35 history placeholders in total (boss stats like IVs/EVs/nature/ability/gender/shiny, timing breakdowns, location, modifier, skill level, etc.); the commonly-useful ones used by the default file are:

| Placeholder | Description |
|---|---|
| `%history_boss_name%` | Boss display name. |
| `%history_status%` | Outcome of the raid (e.g. won, lost, expired). |
| `%history_boss_level%` | Boss's level. |
| `%history_modifier%` | Category modifier name that was active, or empty. |
| `%history_category%` | Category display name. |
| `%history_player_count%` | Number of players who took part (excludes those who left early). |
| `%history_health%` | Boss's maximum health for that raid. |
| `%history_duration%` | Total time the raid took, from start to end. |

A few more that aren't in the default file but are commonly useful: `%history_boss_species%`, `%history_boss_form%`, `%history_boss_shiny%`, `%history_location%`, `%history_uuid%`. Check the `me.unariginal.novaraids.placeholders.types.history` package in source for the complete list.

## See Also
- [Commands](Commands#raid-management) — the `/raid history <category>` command.
- [Raid_Pass.json](Raid_Pass.json) / [Raid_Voucher.json](Raid_Voucher.json) — other GUIs sharing this same `RaidItemGuiConfig` shape.
- [Leaderboard.json](Leaderboard.json) — a related, but currently unreachable, per-raid results GUI.
