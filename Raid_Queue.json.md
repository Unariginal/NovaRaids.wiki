# Raid_Queue.json

The `/raid queue` GUI — shows raids waiting for a location/slot to free up before they can start. Located at `<config>/NovaRaids/Guis/Raid_Queue.json`.

> [!IMPORTANT]
> The old single `raid_display_item` with an `item_lore` map (`default`/`cancelable`) is gone. There are now **two separate top-level items** — `raid_item` and `cancelable_raid_item` — see [Queue Items](#queue-items-raid_item--cancelable_raid_item) below.

> [!NOTE]
> Right-click-to-cancel requires the `novaraids.cancelqueue` permission node. Without it, a player sees the `raid_item` lore and right-clicking does nothing; with it, they see the `cancelable_raid_item` lore and right-clicking cancels the queued raid. This permission node is new and wasn't previously documented.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "Queued Raids",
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
  "raid_item": {
    "symbol": "#",
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>%boss_name%",
    "item_lore": []
  },
  "cancelable_raid_item": {
    "symbol": "#",
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>%boss_name%",
    "item_lore": [
      "<red>Right click to cancel this raid!"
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
| `gui_title` | string | `"Queued Raids"` | Title of the menu. |
| `use_hopper_gui` | boolean | `false` | If `true`, opens as a 5-slot hopper window instead of a chest GUI; `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `6` | Chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | 6-row grid, `P___C___N` bottom row | ASCII layout, one string per row, each character a symbol mapped to an item. |
| `background_item` | GUI item | air, blank | Filler for unmapped slots. |
| `previous_item` | GUI item | arrow, "Previous" | Previous-page button. |
| `close_item` | GUI item | barrier, "Close" | Closes the menu. |
| `next_item` | GUI item | arrow, "Next" | Next-page button. |

`item` is a nested [item object](Config.json#item-object-format) — `{"id": "minecraft:...", "count": 1}`, with `count` optional (defaults to `1`) and component data available under `item.components`. The old `item_data` field no longer exists.

## Queue Items — `raid_item` / `cancelable_raid_item`

| Field | `raid_item` | `cancelable_raid_item` |
|---|---|---|
| Shown to | Players who **cannot** cancel the queued raid. | Players who **can** right-click to cancel it (requires `novaraids.cancelqueue`). |
| `symbol` | `#` | `#` |
| `item` | `cobblemon:pokemon_model` | `cobblemon:pokemon_model` |
| `item_name` | `<light_purple>%boss_name%` | `<light_purple>%boss_name%` |
| `item_lore` | `[]` *(empty)* | `<red>Right click to cancel this raid!` |

> [!NOTE]
> The display name always comes from `raid_item.item_name` — only `cancelable_raid_item`'s **lore** is actually used from that entry.

## Placeholders

`%boss_name%` resolves to the queued raid's boss display name, using the flat PlaceholderAPI naming from [Placeholders](Placeholders).

> [!IMPORTANT]
> The old dotted-style `%boss.name%` no longer works.

## See Also
- [Raid_List.json](Raid_List.json) — the equivalent GUI for active (not queued) raids.
- [Config.json](Config.json) — `raid_settings.use_queue_system` enables the queue this GUI displays, and defines the [item object format](Config.json#item-object-format) used by `item` fields here.
