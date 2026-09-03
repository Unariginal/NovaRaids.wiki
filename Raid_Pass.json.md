# Raid_Pass.json

The GUI that opens when a player right-clicks a Raid Pass item, letting them pick which pass-requiring raid to join. Located at `<config>/NovaRaids/Guis/Raid_Pass.json`.

> [!NOTE]
> This is the same underlying config class (`RaidItemGuiConfig`) that backs [Raid_Voucher.json](Raid_Voucher.json) and [Raid_History.json](Raid_History.json) — they share this exact structure, just with different default text and placeholders.

<details>
<summary>📄 Full default file</summary>

```json
{
  "gui_title": "Pick A Raid",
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
    "item": { "id": "cobblemon:pokemon_model" },
    "item_name": "<light_purple>%boss_name%",
    "item_lore": [
      "<gray>HP: %raid_health%/%raid_max_health%",
      "<gray>Category: %raid_category%",
      "<gray>Phase: %raid_phase%",
      "<gray>Players: %raid_player_count%/%raid_max_players%",
      "<gray>Raid Timer: %raid_timer%",
      "<green>Click to join this raid!"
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
| `gui_title` | string | `"Pick A Raid"` | Title of the menu. |
| `use_hopper_gui` | boolean | `false` | If `true`, opens as a 5-slot hopper window instead of a chest GUI; `rows`/`gui_layout`'s row count is ignored. |
| `rows` | integer | `6` | Chest rows (1-6) when not using the hopper GUI. |
| `gui_layout` | string array | 6-row grid, `P___C___N` bottom row | ASCII layout, one string per row, each character a symbol mapped to an item. |
| `raid_display_item` | GUI item | see below | The per-raid item template — one entry is generated per eligible raid using this same item/name/lore template. |
| `background_item` | GUI item | air, blank | Filler for unmapped slots. |
| `previous_item` | GUI item | arrow, "Previous" | Previous-page button. |
| `close_item` | GUI item | barrier, "Close" | Closes the menu. |
| `next_item` | GUI item | arrow, "Next" | Next-page button. |

## Raid Display Item — `raid_display_item`

| Field | Default |
|---|---|
| `symbol` | `#` |
| `item` | `cobblemon:pokemon_model` |
| `item_name` | `<light_purple>%boss_name%` |
| `item_lore` | HP / Category / Phase / Players / Raid Timer / "Click to join this raid!" |

`item` is a nested [item object](Config.json#item-object-format) — `{"id": "minecraft:...", "count": 1}`, with `count` optional (defaults to `1`) and component data available under `item.components`. The old `item_data` field no longer exists.

## Placeholders

Lore and title placeholders use the flat PlaceholderAPI names from [Placeholders](Placeholders):

| Placeholder | Description |
|---|---|
| `%boss_name%` | Boss display name. |
| `%raid_health%` / `%raid_max_health%` | Current / maximum boss HP. |
| `%raid_category%` | Category display name. |
| `%raid_phase%` | Current raid phase. |
| `%raid_player_count%` / `%raid_max_players%` | Current / maximum player count. |
| `%raid_timer%` | Time since the raid started. |

> [!IMPORTANT]
> The old dotted-style placeholders (`%boss.name%`, `%boss.currenthp%`, `%raid.category%`, etc.) no longer work.

## See Also
- [Raid_Voucher.json](Raid_Voucher.json) — same `RaidItemGuiConfig` structure, opened from a Voucher instead of a Pass.
- [Raid_History.json](Raid_History.json) — same structure again, used for browsing completed raids.
- [Raid_List.json](Raid_List.json) — the main raid-list GUI that routes players here when a raid requires a pass.
- [Config.json](Config.json) — defines the [item object format](Config.json#item-object-format) used by `item` fields here.
