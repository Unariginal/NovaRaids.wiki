# Global_Contraband.json

The server-wide contraband menu — bans Pokémon, moves, abilities, held items, and bag items across every raid on the server. Located at `<config>/NovaRaids/Guis/Global_Contraband.json`.

> [!NOTE]
> This is the top-level contraband menu, opened from `/raid contraband global` (or the equivalent global-contraband entry point). It has no pagination, so `previous_item` and `next_item` are both `null` in the default file — that's valid, not a mistake. If you set them to a real item they simply won't be shown since there is nothing to page through.

> [!IMPORTANT]
> The old `item_data` field no longer exists on item objects — items now use the [item object format](Config.json#item-object-format) (`{"id": "minecraft:...", "count": 1, "components": {}}`) directly under `item`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "Global Raid Contraband",
  "use_hopper_gui": true,
  "rows": 0,
  "gui_layout": [
    "PMAHB"
  ],
  "banned_pokemon": {
    "symbol": "P",
    "item": { "id": "cobblemon:poke_ball" },
    "item_name": "<red>Banned Pokemon",
    "item_lore": [],
    "gui_settings": {
      "gui_title": "Global Banned Pokemon",
      "use_hopper_gui": false,
      "rows": 6,
      "gui_layout": [
        "#########", "#########", "#########", "#########", "#########",
        "P___C___N"
      ],
      "pokemon_display_item": {
        "symbol": "#",
        "item": { "id": "cobblemon:pokemon_model" },
        "item_name": "%pokemon%",
        "item_lore": []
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
  },
  "banned_moves": {
    "symbol": "M",
    "item": { "id": "cobblemon:razor_claw" },
    "item_name": "<red>Banned Moves",
    "item_lore": [],
    "gui_settings": {
      "gui_title": "Global Banned Moves",
      "use_hopper_gui": false,
      "rows": 6,
      "gui_layout": [
        "#########", "#########", "#########", "#########", "#########",
        "P___C___N"
      ],
      "move_display_item": {
        "symbol": "#",
        "item": { "id": "minecraft:paper" },
        "item_name": "%move%",
        "item_lore": []
      },
      "background_item": { "symbol": "_", "item": { "id": "minecraft:air" }, "item_name": "", "item_lore": [] },
      "previous_item": { "symbol": "P", "item": { "id": "minecraft:arrow" }, "item_name": "Previous", "item_lore": [] },
      "close_item": { "symbol": "C", "item": { "id": "minecraft:barrier" }, "item_name": "Close", "item_lore": [] },
      "next_item": { "symbol": "N", "item": { "id": "minecraft:arrow" }, "item_name": "Next", "item_lore": [] }
    }
  },
  "banned_abilities": {
    "symbol": "A",
    "item": { "id": "cobblemon:ability_patch" },
    "item_name": "<red>Banned Abilities",
    "item_lore": [],
    "gui_settings": {
      "gui_title": "Global Banned Abilities",
      "use_hopper_gui": false,
      "rows": 6,
      "gui_layout": [
        "#########", "#########", "#########", "#########", "#########",
        "P___C___N"
      ],
      "ability_display_item": {
        "symbol": "#",
        "item": { "id": "minecraft:nether_star" },
        "item_name": "%ability%",
        "item_lore": []
      },
      "background_item": { "symbol": "_", "item": { "id": "minecraft:air" }, "item_name": "", "item_lore": [] },
      "previous_item": { "symbol": "P", "item": { "id": "minecraft:arrow" }, "item_name": "Previous", "item_lore": [] },
      "close_item": { "symbol": "C", "item": { "id": "minecraft:barrier" }, "item_name": "Close", "item_lore": [] },
      "next_item": { "symbol": "N", "item": { "id": "minecraft:arrow" }, "item_name": "Next", "item_lore": [] }
    }
  },
  "banned_held_items": {
    "symbol": "H",
    "item": { "id": "cobblemon:leftovers" },
    "item_name": "<red>Banned Held Items",
    "item_lore": [],
    "gui_settings": {
      "gui_title": "Global Banned Held Items",
      "use_hopper_gui": false,
      "rows": 6,
      "gui_layout": [
        "#########", "#########", "#########", "#########", "#########",
        "P___C___N"
      ],
      "held_item_display_item": {
        "symbol": "#",
        "item": null,
        "item_name": "%item%",
        "item_lore": []
      },
      "background_item": { "symbol": "_", "item": { "id": "minecraft:air" }, "item_name": "", "item_lore": [] },
      "previous_item": { "symbol": "P", "item": { "id": "minecraft:arrow" }, "item_name": "Previous", "item_lore": [] },
      "close_item": { "symbol": "C", "item": { "id": "minecraft:barrier" }, "item_name": "Close", "item_lore": [] },
      "next_item": { "symbol": "N", "item": { "id": "minecraft:arrow" }, "item_name": "Next", "item_lore": [] }
    }
  },
  "banned_bag_items": {
    "symbol": "B",
    "item": { "id": "cobblemon:potion" },
    "item_name": "<red>Banned Bag Items",
    "item_lore": [],
    "gui_settings": {
      "gui_title": "Global Banned Bag Items",
      "use_hopper_gui": false,
      "rows": 6,
      "gui_layout": [
        "#########", "#########", "#########", "#########", "#########",
        "P___C___N"
      ],
      "bag_item_display_item": {
        "symbol": "#",
        "item": null,
        "item_name": "%item%",
        "item_lore": []
      },
      "background_item": { "symbol": "_", "item": { "id": "minecraft:air" }, "item_name": "", "item_lore": [] },
      "previous_item": { "symbol": "P", "item": { "id": "minecraft:arrow" }, "item_name": "Previous", "item_lore": [] },
      "close_item": { "symbol": "C", "item": { "id": "minecraft:barrier" }, "item_name": "Close", "item_lore": [] },
      "next_item": { "symbol": "N", "item": { "id": "minecraft:arrow" }, "item_name": "Next", "item_lore": [] }
    }
  },
  "background_item": {
    "symbol": "_",
    "item": { "id": "minecraft:air" },
    "item_name": "",
    "item_lore": []
  },
  "previous_item": null,
  "next_item": null,
  "close_item": {
    "symbol": "C",
    "item": { "id": "minecraft:barrier" },
    "item_name": "Close",
    "item_lore": []
  }
}
```
</details>

## GUI Item Format

Every clickable/decorative slot across NovaRaids's GUI configs (this file included) uses this shape:

```json
{
  "symbol": "P",
  "item": { "id": "minecraft:arrow", "count": 1 },
  "item_name": "Previous",
  "item_lore": []
}
```

| Field | Type | Description |
|---|---|---|
| `symbol` | character | The character in `gui_layout` this item is placed at. |
| `item` | [item object](Config.json#item-object-format) *(nullable)* | The icon. `null` for a display item whose icon is generated dynamically (see `held_item_display_item`/`bag_item_display_item` below). |
| `item_name` | string | Display name, MiniMessage-formatted. |
| `item_lore` | string array | Lore lines, MiniMessage-formatted. |

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `gui_title` | string | `"Global Raid Contraband"` | Title of the top-level menu. |
| `use_hopper_gui` | boolean | `true` | If `true`, opens as a 5-slot hopper window instead of a chest GUI; `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `0` | Chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | `["PMAHB"]` | ASCII layout, one string per row, each character a `symbol` mapped to an item. |
| `background_item` | GUI item | air, blank | Filler for unmapped slots. |
| `previous_item` | GUI item *(nullable)* | `null` | Previous-page button. `null` here since this menu has no pagination — see note above. |
| `next_item` | GUI item *(nullable)* | `null` | Next-page button. `null` here since this menu has no pagination — see note above. |
| `close_item` | GUI item | barrier, "Close" | Closes the menu. |

## Menu Entries — `banned_pokemon` / `banned_moves` / `banned_abilities` / `banned_held_items` / `banned_bag_items`

Each of the five keys below is a normal [GUI item](#gui-item-format) that opens its own `gui_settings` sub-menu when clicked:

| Entry | Symbol | Default Icon | Default Name |
|---|---|---|---|
| `banned_pokemon` | `P` | `cobblemon:poke_ball` | `<red>Banned Pokemon` |
| `banned_moves` | `M` | `cobblemon:razor_claw` | `<red>Banned Moves` |
| `banned_abilities` | `A` | `cobblemon:ability_patch` | `<red>Banned Abilities` |
| `banned_held_items` | `H` | `cobblemon:leftovers` | `<red>Banned Held Items` |
| `banned_bag_items` | `B` | `cobblemon:potion` | `<red>Banned Bag Items` |

None of the five ship default lore. Each also carries a `gui_settings` object — its own independent sub-GUI, documented below.

## Sub-Menu Settings — `<entry>.gui_settings`

Each entry's `gui_settings` is its own full `BaseGUI`, independent of the top-level hopper menu. All five follow the same shape, defaulting to a `use_hopper_gui: false` / `rows: 6` full-chest paginated menu:

| Field | Type | Default | Description |
|---|---|---|---|
| `gui_title` | string | varies per entry — see table below | Title of the sub-menu. |
| `use_hopper_gui` | boolean | `false` | Same meaning as top level. |
| `rows` | integer | `6` | Same meaning as top level. |
| `gui_layout` | string array | 6-row grid, `P___C___N` bottom row | Same meaning as top level. |
| `<type>_display_item` | GUI item | varies per entry — see table below | The per-entry item template; one is generated per banned Pokémon/move/ability/item. Field name and placeholder vary per entry — see table below. |
| `background_item` | GUI item | air, blank | Filler for unmapped slots. |
| `previous_item` | GUI item | arrow, "Previous" | Previous-page button. |
| `close_item` | GUI item | barrier, "Close" | Closes the menu. |
| `next_item` | GUI item | arrow, "Next" | Next-page button. |

| Entry | `gui_title` | Display Item Field | Default Icon | Placeholder |
|---|---|---|---|---|
| `banned_pokemon` | `"Global Banned Pokemon"` | `pokemon_display_item` | `cobblemon:pokemon_model` | `%pokemon%` |
| `banned_moves` | `"Global Banned Moves"` | `move_display_item` | `minecraft:paper` | `%move%` |
| `banned_abilities` | `"Global Banned Abilities"` | `ability_display_item` | `minecraft:nether_star` | `%ability%` |
| `banned_held_items` | `"Global Banned Held Items"` | `held_item_display_item` | `null` *(dynamic)* | `%item%` |
| `banned_bag_items` | `"Global Banned Bag Items"` | `bag_item_display_item` | `null` *(dynamic)* | `%item%` |

> [!NOTE]
> `held_item_display_item` and `bag_item_display_item` both default `item` to `null` since their icon is generated dynamically from the actual held/bag item being listed, rather than a fixed icon.

## Placeholders

`%pokemon%`, `%move%`, `%ability%`, and `%item%` are local placeholders specific to their respective sub-menu's display item — they are not part of the global PlaceholderAPI list in [Placeholders](Placeholders).

## See Also
- [Category_Contraband.json](Category_Contraband.json) — same menu, scoped to one category.
- [Boss_Contraband.json](Boss_Contraband.json) — same menu, scoped to one boss.
- [Config.json](Config.json) — `raid_settings.global_contraband` sets the actual banned lists this menu edits, and defines the [item object format](Config.json#item-object-format).
- [Settings.json](Settings.json) / [Your_Boss.json](Your_Boss.json) — per-category/per-boss contraband lists that layer on top of the global list.
