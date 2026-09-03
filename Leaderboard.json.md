# Leaderboard.json

Defines a GUI that would rank players by damage dealt in a raid. Located at `NovaRaids/Guis/Leaderboard.json`.

> [!CAUTION]
> As of this writing, this GUI config is loaded on startup but **nothing in the mod actually opens it** — there's no command or button wired up to it yet. If you edit this file and don't see your changes reflected in-game, that's why; it isn't that your edits aren't working, the GUI just isn't reachable yet. Per-raid results are still viewable through [Raid_History.json](Raid_History.json) (`/raid history <category>`) in the meantime.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "%boss_name% Raid Results",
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
  "placement_item": {
    "symbol": "#",
    "item": {
      "id": "minecraft:player_head"
    },
    "item_name": "<gold>[%place%%ordinal%] %player%",
    "item_lore": [
      "<gray>Damage: %damage%"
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
| `gui_title` | string | `"%boss_name% Raid Results"` | Title of the GUI. Supports `%boss_name%` along with the rest of the global PlaceholderAPI placeholders in [Placeholders](Placeholders). |
| `use_hopper_gui` | boolean | `false` | If `true`, this GUI opens as a 5-slot hopper window instead of a chest GUI, and `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `6` | Number of chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | see above | ASCII layout of the GUI, one string per row, each character a symbol mapped to an item below. |
| `placement_item` | object | — | The per-player leaderboard entry, one generated per ranked player. See [GUI Items](#gui-items) below. |
| `background_item` | object | — | Filler item. Same shape as every other GUI. |
| `previous_item` | object | — | Previous-page navigation item. Same shape as every other GUI. |
| `close_item` | object | — | Close-GUI item. Same shape as every other GUI. |
| `next_item` | object | — | Next-page navigation item. Same shape as every other GUI. |

## GUI Items

Each of `placement_item`, `background_item`, `previous_item`, `close_item`, and `next_item` shares this shape:

| Field | Type | Description |
|---|---|---|
| `symbol` | string | The character in `gui_layout` this item maps to. |
| `item` | object | A nested item object: `{"id": "minecraft:...", "count": 1}`. `count` is optional (defaults to `1`); component data can go under `item.components` following vanilla's item component format if needed. |
| `item_name` | string | Display name of the item. |
| `item_lore` | string array | Lore lines of the item. |

## Placeholders

`placement_item`'s name and lore use a small set of leaderboard-only placeholders (not part of the global PlaceholderAPI list):

| Placeholder | Description |
|---|---|
| `%place%` | The player's numeric rank (1, 2, 3, ...). |
| `%ordinal%` | The ordinal suffix for `%place%` (`st`, `nd`, `rd`, `th`). |
| `%player%` | The player's name. |
| `%damage%` | Total damage this player dealt to the boss. |

`gui_title` also supports `%boss_name%` and the rest of the global PlaceholderAPI placeholders from [Placeholders](Placeholders).

## See Also
- [Raid_History.json](Raid_History.json) — the currently-reachable way to view past raid results in-game.
- [Commands](Commands#raid-management) — the `/raid history <category>` command.
