# Settings.json

Per-category configuration: raid behavior defaults, category-branded items, and the category's default reward distribution. Located at `<config>/NovaRaids/categories/<category_id>/settings.json`.

> [!IMPORTANT]
> This file's folder was renamed from `Bosses/` to `categories/` (now lowercase), and `category_id` is a **new, required** field that must match the folder name.

<details>
<summary>📄 Full default file</summary>

```json
{
  "category_id": "common",
  "category_name": "Common",
  "no_modifier_weight": 99,
  "raid_details": {
    "require_pass": false,
    "min_player_count": 1,
    "max_player_count": -1,
    "contraband": {
      "banned_pokemon": [],
      "banned_moves": [],
      "banned_abilities": [],
      "banned_held_items": [],
      "banned_bag_items": []
    },
    "bossbars": {
      "setup": "setup_phase_example",
      "fight": "fight_phase_example",
      "pre_catch": "pre_catch_phase_example",
      "catch": "catch_phase_example"
    }
  },
  "item_settings": {
    "category_choice_voucher": {
      "voucher_item": {
        "id": "minecraft:feather",
        "count": 1
      },
      "voucher_name": "%category% Raid Voucher",
      "voucher_lore": []
    },
    "category_random_voucher": {
      "voucher_item": {
        "id": "minecraft:feather",
        "count": 1
      },
      "voucher_name": "Random %category% Raid Voucher",
      "voucher_lore": []
    },
    "category_pass": {
      "pass_item": {
        "id": "minecraft:paper",
        "count": 1
      },
      "pass_name": "%category% Raid Pass",
      "pass_lore": []
    },
    "raid_balls": {
      "common_premier": {
        "pokeball_item": {
          "id": "cobblemon:premier_ball",
          "count": 1
        },
        "pokeball_name": "<red>%category% Premier Raid Pokeball",
        "pokeball_lore": ["<gray>Use this to try and catch %category% bosses!"]
      },
      "common_ultra": {
        "pokeball_item": {
          "id": "cobblemon:ultra_ball",
          "count": 1
        },
        "pokeball_name": "<red>%category% Ultra Raid Pokeball",
        "pokeball_lore": ["<gray>Use this to try and catch %category% bosses!"]
      }
    }
  },
  "reward_distribution": [
    {
      "places": [
        {
          "place": "1",
          "require_damage": true,
          "allow_other_rewards": false
        }
      ],
      "rewards": {
        "allow_duplicates": true,
        "min_rolls": 1,
        "max_rolls": 5,
        "reward_pools": [
          {
            "type": "preset",
            "weight": 10.0,
            "pool_preset": "pool_example_2"
          },
          {
            "type": "unset",
            "weight": 5.0,
            "pool": {
              "allow_duplicates": true,
              "min_rolls": 1,
              "max_rolls": 5,
              "rewards": [
                {
                  "type": "unset",
                  "weight": 25.0,
                  "reward": {
                    "type": "item",
                    "item": {
                      "id": "minecraft:dirt",
                      "count": 1
                    },
                    "min_count": 1,
                    "max_count": 16
                  }
                },
                {
                  "type": "unset",
                  "weight": 50.0,
                  "reward": {
                    "type": "command",
                    "commands": [
                      "say Command 1: %player% won the reward!",
                      "say Command 2: Idk just for fun"
                    ]
                  }
                },
                {
                  "type": "preset",
                  "weight": 5.0,
                  "reward_preset": "pokemon_reward_example"
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```
</details>

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `category_id` | string | `"common"` | The ID of the category. **New, required** — must match the category's folder name (`<config>/NovaRaids/categories/<category_id>/`). |
| `category_name` | string | `"Common"` | The display name of the category, used where `%category%` is present. |
| `no_modifier_weight` | integer | `99` | Weight of "no modifier" being selected when a raid randomly rolls a [Category Modifier](Category_Modifier.json). Weighed against the sum of every modifier's own `modifier_weight` in this category's `modifiers/` folder. |

## Raid Details — `raid_details`

| Field | Type | Default | Description |
|---|---|---|---|
| `require_pass` | boolean | `false` | Should raids in this category require a Raid Pass to join by default? |
| `min_player_count` | integer | `1` | Minimum number of players needed for the fight phase to start. Flattened from the old `player_count: { "min": ... }` object. |
| `max_player_count` | integer | `-1` | Maximum number of players allowed to join a raid in this category. `-1` for unlimited. Flattened from the old `player_count: { "max": ... }` object. |
| `contraband` | object | — | Server-wide banned Pokémon/moves/abilities/held items/bag items for this category. Same shape as Config.json's global contraband. |
| `bossbars` | object | — | Bossbar per phase. Same shape as [Bossbars.json](Bossbars.json). |

## Item Settings — `item_settings`

> [!NOTE]
> Every item field below (vouchers, pass, raid balls) uses the [item object format](Config.json#item-object-format), not a bare item ID.

| Field | Type | Description |
|---|---|---|
| `category_choice_voucher` | object | The voucher used to start a raid against a chosen boss within this category. Fields: `voucher_item`, `voucher_name`, `voucher_lore`. |
| `category_random_voucher` | object | The voucher used to start a raid against a random boss within this category. Same fields as above. |
| `category_pass` | object | The pass used to join raids within this category. Fields: `pass_item`, `pass_name`, `pass_lore`. |
| `raid_balls` | object | Map of raid-ball ID → raid ball definition, following the same shape as Config.json's `item_settings.raid_ball_settings.raid_balls`. |

## Reward Distribution — `reward_distribution`

A list of reward distribution entries, one per group of placements.

### Places — `reward_distribution[].places[]`

| Field | Type | Description |
|---|---|---|
| `place` | string | Placement string (e.g. `"1"`, `"2"`, `"participating"`). |
| `require_damage` | boolean | Require the player to have dealt more than 0 damage to qualify for this placement's rewards. |
| `allow_other_rewards` | boolean | If `false`, a player who qualifies for this placement won't also receive rewards from other placements they'd otherwise qualify for. |

### Rewards — `reward_distribution[].rewards`

| Field | Type | Description |
|---|---|---|
| `allow_duplicates` | boolean | Can the same reward be rolled more than once for a single player? |
| `min_rolls` | integer | Minimum number of reward rolls. Flattened from the old `rolls: { "min": ... }` object. |
| `max_rolls` | integer | Maximum number of reward rolls. Flattened from the old `rolls: { "max": ... }` object. |
| `reward_pools` | list of objects | Weighted list of reward pools — see below. |

> [!NOTE]
> Each `reward_pools` entry needs a `"type"` discriminator, either `"preset"` or `"unset"`, plus a `"weight"` (`double`) for how likely it is to be picked relative to the others in the list:
> - `"preset"` — uses `"pool_preset": "<id>"` to reference a pool defined in [Reward_Pools.json](Reward_Pools.json).
> - `"unset"` — defines the pool inline via `"pool": { ... }` (same shape as a Reward_Pools.json entry).
>
> Within an inline `"pool"` object, individual reward entries also use a `"type"` discriminator of `"preset"` (with `"reward_preset": "<id>"`, referencing [Reward_Presets.json](Reward_Presets.json)) or `"unset"` (with an inline `"reward": { ... }`). See [Reward_Pools.json](Reward_Pools.json) and [Reward_Presets.json](Reward_Presets.json) for the full reward object shape — item rewards now use `min_count`/`max_count` and the new [item object format](Config.json#item-object-format).

## See Also
- [Category_Modifier.json](Category_Modifier.json) — modifiers that offset/override a category's boss settings per raid.
- [Reward_Pools.json](Reward_Pools.json) / [Reward_Presets.json](Reward_Presets.json) — the reward pool/preset definitions referenced above.
- [Your_Boss.json](Your_Boss.json) — per-boss overrides of these category-level settings.
- [Config.json](Config.json) — global raid settings and the item object format.
