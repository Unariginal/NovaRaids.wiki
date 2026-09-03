# Your_Boss.json

Per-boss configuration: the Pokémon rolled, its boss stats, its items, raid timing/rewards, and catch-phase behavior. Located at `<config>/NovaRaids/categories/<category_id>/bosses/<boss_id>.json`.

> [!WARNING]
> **Breaking format changes in this file:** `ivs` and `evs` now use Cobblemon's native IV/EV codecs instead of the old flat `{"hp":31,...}` shape — see [IVs & EVs — format change](#ivs--evs--format-change) below.

> [!IMPORTANT]
> **Removed:** the old standalone `"form"` field is gone — form is now fully derived from the selected `feature`. The separate `"held_item_data"` field is also gone — `held_item` is now a full [item object](Config.json#item-object-format).

<details>
<summary>📄 Full default file</summary>

```json
{
  "boss_id": "example_eevee",
  "global_weight": 15.0,
  "category_weight": 10.0,
  "pokemon_details": {
    "species": "eevee",
    "level": 50,
    "features": [
      {
        "feature": "",
        "weight": 1.0
      }
    ],
    "abilities": [
      {
        "ability": "adaptability",
        "weight": 4.5
      },
      {
        "ability": "runaway",
        "weight": 13.0
      }
    ],
    "natures": [
      {
        "nature": "calm",
        "weight": 5.0
      },
      {
        "nature": "jolly",
        "weight": 1.2
      }
    ],
    "genders": [
      {
        "gender": "FEMALE",
        "weight": 12.5
      },
      {
        "gender": "MALE",
        "weight": 87.5
      }
    ],
    "gimmicks": [],
    "shiny": false,
    "tera_type": "random",
    "gmax_factor": false,
    "dynamax_level": 0,
    "scale": 5.0,
    "held_item": {
      "id": "cobblemon:leftovers",
      "count": 1
    },
    "moves": [
      "bite",
      "tackle",
      "endure",
      "doubleedge"
    ],
    "friendship": 50,
    "ivs": {
      "Base": {
        "cobblemon:hp": 31,
        "cobblemon:attack": 31,
        "cobblemon:defence": 31,
        "cobblemon:special_attack": 31,
        "cobblemon:special_defence": 31,
        "cobblemon:speed": 31
      },
      "HyperTrained": {}
    },
    "evs": {
      "cobblemon:hp": 0,
      "cobblemon:attack": 0,
      "cobblemon:defence": 0,
      "cobblemon:special_attack": 0,
      "cobblemon:special_defence": 0,
      "cobblemon:speed": 0
    }
  },
  "boss_details": {
    "display_name": "Really Big Eevee",
    "base_health": 1000,
    "health_increase_per_player": 500,
    "apply_glowing": true,
    "glow_color": "white",
    "ai_skill_level": 3,
    "reroll_features_each_battle": false,
    "reroll_gimmick_each_battle": true,
    "locations": [
      {
        "location": "example_location",
        "weight": 50.0
      }
    ]
  },
  "item_settings": {
    "allow_global_pokeballs": true,
    "allow_category_pokeballs": true,
    "boss_voucher": {
      "voucher_item": {
        "id": "minecraft:feather",
        "count": 1
      },
      "voucher_name": "%boss_name% Raid Voucher",
      "voucher_lore": []
    },
    "boss_pass": {
      "pass_item": {
        "id": "minecraft:paper",
        "count": 1
      },
      "pass_name": "%boss_name% Raid Pass",
      "pass_lore": []
    },
    "raid_balls": {
      "eevee_premier": {
        "pokeball_item": {
          "id": "cobblemon:premier_ball",
          "count": 1
        },
        "pokeball_name": "<red>Eevee Premier Raid Pokeball",
        "pokeball_lore": [
          "<gray>Use this to try and catch %boss_name%!"
        ]
      },
      "eevee_ultra": {
        "pokeball_item": {
          "id": "cobblemon:ultra_ball",
          "count": 1
        },
        "pokeball_name": "<red>Eevee Ultra Raid Pokeball",
        "pokeball_lore": [
          "<gray>Use this to try and catch %boss_name%!"
        ]
      }
    }
  },
  "raid_details": {
    "minimum_level": 25,
    "maximum_level": 100,
    "setup_phase_time": 30,
    "fight_phase_time": 600,
    "do_catch_phase": true,
    "pre_catch_phase_time": 30,
    "catch_phase_time": 180,
    "minimum_party_size": 1,
    "maximum_party_size": 6,
    "heal_party_on_challenge": false,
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
    },
    "events": {
      "boss_damaged": { "pre": "default", "post": "default" },
      "boss_defeated": { "pre": "default", "post": "default" },
      "raid_start": { "pre": "default", "post": "default" },
      "raid_end": { "pre": "default", "post": "default" },
      "raid_lost": { "pre": "default", "post": "default" },
      "setup_phase": { "pre": "default", "post": "default" },
      "fight_phase": { "pre": "default", "post": "default" },
      "catch_warning_phase": { "pre": "default", "post": "default" },
      "catch_phase": { "pre": "default", "post": "default" }
    },
    "override_category_distribution": false,
    "reward_distribution": [
      {
        "places": [
          {
            "place": "1",
            "require_damage": true,
            "allow_other_rewards": false,
            "override_category_reward": true
          }
        ],
        "rewards": {
          "allow_duplicates": true,
          "min_rolls": 1,
          "max_rolls": 5,
          "reward_pools": [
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
                  }
                ]
              }
            }
          ]
        }
      }
    ]
  },
  "catch_settings": {
    "species_override": "eevee",
    "level_override": 1,
    "keep_features": false,
    "features_override": "",
    "keep_scale": false,
    "keep_held_item": false,
    "randomize_ivs": true,
    "keep_evs": false,
    "randomize_gender": true,
    "randomize_nature": true,
    "randomize_ability": true,
    "reset_moves": true,
    "moves_override": [],
    "friendship_override": 50,
    "randomize_tera_type": true,
    "reset_gmax_factor": true,
    "dynamax_level_override": 0,
    "places": [
      {
        "place": "participating",
        "require_damage": true,
        "shiny_chance": 8192.0,
        "min_perfect_ivs": 0
      }
    ]
  }
}
```
</details>

## Top Level

| Field | Type | Description |
|---|---|---|
| `boss_id` | string | The ID of the boss, used in commands and such. |
| `global_weight` | double | The weight of this boss in global random selection. |
| `category_weight` | double | The weight of this boss within its category in category random selection. |

## Pokémon Details — `pokemon_details`

| Field | Type | Default | Description |
|---|---|---|---|
| `species` | string | `"eevee"` | The species of the boss. Same format as `/pokegive`. |
| `level` | integer | `50` | The level of the boss. Can be over 100. |
| `shiny` | boolean | `false` | Is the boss shiny? |
| `tera_type` | string *(new)* | `"random"` | The boss's Tera type (e.g. a type name, or `"random"`). |
| `gmax_factor` | boolean *(new)* | `false` | Whether the boss has its Gigantamax factor enabled. |
| `dynamax_level` | integer *(new)* | `0` | The boss's Dynamax level (`0`-`10`). |
| `scale` | double | `5.0` | The scale of the boss. |
| `held_item` | item object | — | The held item of the boss. Full [item object](Config.json#item-object-format); the old separate `held_item_data` field is gone. |
| `moves` | list of strings | — | The move set of the boss. At most 4 moves, at least 1. |
| `friendship` | integer | `50` | The boss's friendship value. |

### Weighted Roll Lists

`features`, `abilities`, `natures`, `genders`, and `gimmicks` are each a weighted list of `{ <key>: <value>, "weight": <double> }` entries — one entry rolled per raid.

| Field | Entry Shape | Description |
|---|---|---|
| `features` | `{ "feature": string, "weight": double }` | Possible Features of the boss — this is what changes the Pokémon's form (formatted the same as in `/pokegive`, after the species argument). The old standalone `"form"` field is gone; form is now fully derived from the selected feature. |
| `abilities` | `{ "ability": string, "weight": double }` | Possible abilities. |
| `natures` | `{ "nature": string, "weight": double }` | Possible natures. |
| `genders` | `{ "gender": string, "weight": double }` | Possible genders. |
| `gimmicks` *(new)* | `{ "gimmick": string, "weight": double }` | Weighted list of gimmicks this boss can roll. Valid values: `"tera"`, `"mega"`, `"dynamax"`. |

### IVs & EVs — format change

> [!WARNING]
> Both fields changed shape in this update — a boss file carried over from before must be updated to the new codecs shown below.

**`ivs`** now uses Cobblemon's native IV codec instead of the old flat `{"hp":31,"atk":31,...}` shape:

```json
"ivs": {
  "Base": {
    "cobblemon:hp": 31,
    "cobblemon:attack": 31,
    "cobblemon:defence": 31,
    "cobblemon:special_attack": 31,
    "cobblemon:special_defence": 31,
    "cobblemon:speed": 31
  },
  "HyperTrained": {}
}
```

`"Base"` holds the base IV per stat (`cobblemon:hp`, `cobblemon:attack`, `cobblemon:defence`, `cobblemon:special_attack`, `cobblemon:special_defence`, `cobblemon:speed`); `"HyperTrained"` can list stats that are hyper-trained (bottle-capped) to 31, keyed the same way — leave it `{}` for none.

**`evs`** now uses Cobblemon's native EV codec, a flat map keyed by the full stat ID instead of the old short keys (`{"hp":0,"atk":0,...}`):

```json
"evs": {
  "cobblemon:hp": 0,
  "cobblemon:attack": 0,
  "cobblemon:defence": 0,
  "cobblemon:special_attack": 0,
  "cobblemon:special_defence": 0,
  "cobblemon:speed": 0
}
```

## Boss Details — `boss_details`

| Field | Type | Default | Description |
|---|---|---|---|
| `display_name` | string | — | Shown wherever `%boss_name%` is present. |
| `base_health` | integer | `1000` | The base health of the boss before per-player health increase begins. |
| `health_increase_per_player` | integer | `500` | How much health the boss gains for each player that joins the raid. |
| `apply_glowing` | boolean | `true` | Should this boss glow? |
| `glow_color` | string *(new)* | `"white"` | The color of the boss's glow outline (e.g. `"white"`, `"yellow"`, `"red"`) when `apply_glowing` is `true`. |
| `ai_skill_level` | integer | `3` | The AI skill level used for the boss's battle AI. |
| `reroll_features_each_battle` | boolean *(new)* | `false` | If `true`, the boss re-rolls its feature (form) every time a new battle against it starts, instead of keeping the one rolled when the raid began. |
| `reroll_gimmick_each_battle` | boolean *(new)* | `true` | If `true`, the boss re-rolls its gimmick (tera/mega/dynamax) every time a new battle against it starts. |
| `locations` | list of `{ "location": string, "weight": double }` | — | Possible spawn locations for this boss, weighted. `location` refers to a [Locations.json](Locations.json) entry. |

## Item Settings — `item_settings`

> [!NOTE]
> `boss_voucher`, `boss_pass`, and `raid_balls` all use the item-object format — see [Item Object Format](Config.json#item-object-format).

| Field | Type | Default | Description |
|---|---|---|---|
| `allow_global_pokeballs` | boolean | `true` | Can global raid balls be used on this boss? |
| `allow_category_pokeballs` | boolean | `true` | Can category raid balls be used on this boss? |
| `boss_voucher` | object | — | The voucher used to start a raid against this specific boss. Fields: `voucher_item`, `voucher_name`, `voucher_lore`. |
| `boss_pass` | object | — | The pass used to join raids against this boss. Fields: `pass_item`, `pass_name`, `pass_lore`. |
| `raid_balls` | object | — | Map of raid-ball ID → raid ball definition. |

## Raid Details — `raid_details`

| Field | Type | Default | Description |
|---|---|---|---|
| `minimum_level` | integer | `25` | Minimum Pokémon level allowed in a player's party. |
| `maximum_level` | integer | `100` | Maximum Pokémon level allowed in a player's party. |
| `setup_phase_time` | integer | `30` | Time in seconds for this boss's setup phase. |
| `fight_phase_time` | integer | `600` | Time in seconds for this boss's fight phase. |
| `do_catch_phase` | boolean | `true` | Should this boss have a catch phase? |
| `pre_catch_phase_time` | integer | `30` | Time in seconds for this boss's pre-catch phase. |
| `catch_phase_time` | integer | `180` | Time in seconds for this boss's catch phase. |
| `minimum_party_size` | integer *(new)* | `1` | Minimum number of Pokémon a player's party must have to join this raid. |
| `maximum_party_size` | integer *(new)* | `6` | Maximum number of Pokémon a player's party can have to join this raid. |
| `heal_party_on_challenge` | boolean | `false` | Heal the player's party when they initiate a battle with the boss. |
| `contraband` | object | — | Same format as Config.json's global contraband; overrides the category's for this boss. |
| `bossbars` | object | — | Same format as [Bossbars.json](Bossbars.json); overrides the category setting for this boss. |
| `events` | object *(new)* | — | Selects which [Events](Events) file (pre and post) is used for each raid phase on this boss — see below. |
| `override_category_distribution` | boolean | `false` | If `true`, this boss's `reward_distribution` entirely replaces the category's instead of merging with it. |
| `reward_distribution` | list of objects | — | Same format as [Settings.json → Reward Distribution](Settings.json#reward-distribution--reward_distribution), plus the additional per-place `override_category_reward` field — see below. |

### Events — `raid_details.events`

> [!NOTE]
> This replaced the old fixed message/Discord-embed text for each raid phase. Full breakdown of event files, sections, and effect types: see [Events](Events).

Each key is one of the nine raid-phase event types, mapped to `{ "pre": "<event_id>", "post": "<event_id>" }`, referencing files under `<config>/NovaRaids/events/<phase>/pre/` and `.../post/`:

| Key |
|---|
| `boss_damaged` |
| `boss_defeated` |
| `raid_start` |
| `raid_end` |
| `raid_lost` |
| `setup_phase` |
| `fight_phase` |
| `catch_warning_phase` |
| `catch_phase` |

### Reward Distribution — `raid_details.reward_distribution`

Same shape as [Settings.json → Reward Distribution](Settings.json#reward-distribution--reward_distribution) (including the `"type": "preset"`/`"unset"` discriminator and `min_rolls`/`max_rolls`), with one addition on each entry in `places`:

| Field | Type | Description |
|---|---|---|
| `override_category_reward` | boolean | If `true` on a place, overrides the category's reward for the same placement string instead of adding to it. |

## Catch Settings — `catch_settings`

| Field | Type | Default | Description |
|---|---|---|---|
| `species_override` | string | `"eevee"` | The species of the catch encounter. Same as the boss if empty. |
| `level_override` | integer | `1` | The level of the catch phase Pokémon. |
| `keep_features` | boolean | `false` | Should the catch encounter keep the boss's rolled feature/form? |
| `features_override` | string | `""` | The features of the catch encounter, used when `keep_features` is `false`. Same as the boss if empty. |
| `keep_scale` | boolean | `false` | Should the catch encounter keep the scale of the boss? |
| `keep_held_item` | boolean | `false` | Should the catch encounter keep the held item of the boss? |
| `randomize_ivs` | boolean | `true` | Randomize the IVs of the boss, or keep them the same? |
| `keep_evs` | boolean | `false` | Keep the EVs from the boss, or reset them back to 0? |
| `randomize_gender` | boolean | `true` | Randomize the gender from the possible genders for this Pokémon? |
| `randomize_nature` | boolean | `true` | Randomize the nature? |
| `randomize_ability` | boolean | `true` | Randomize the ability from the possible abilities for this Pokémon? |
| `reset_moves` | boolean | `true` | Reset the moves to the default move set of this Pokémon? Useful to ensure players don't get illegal moves. |
| `moves_override` | list of strings *(new)* | `[]` | If non-empty, forces the catch encounter's moves to this list instead of resetting to its default move set (used with `reset_moves`). |
| `friendship_override` | integer | `50` | The friendship value of the catch encounter Pokémon. |
| `randomize_tera_type` | boolean *(new)* | `true` | Randomize the Tera type of the catch encounter? |
| `reset_gmax_factor` | boolean *(new)* | `true` | Reset the Gigantamax factor on the catch encounter? |
| `dynamax_level_override` | integer *(new)* | `0` | The Dynamax level applied to the catch encounter Pokémon. |
| `places` | list of objects | — | Per-placement catch rules — see below. |

### Places — `catch_settings.places[]`

| Field | Type | Description |
|---|---|---|
| `place` | string | Placement string. |
| `require_damage` | boolean | Require more than 0 damage to qualify. |
| `shiny_chance` | float | The chance for this Pokémon to be shiny — `1/shiny_chance`. Set to `0` to disable. |
| `min_perfect_ivs` | integer | The minimum perfect IVs for this Pokémon. |

## See Also
- [Category_Modifier.json](Category_Modifier.json) — offsets/overrides many of the fields above, per-raid.
- [Events](Events) — per-phase messages, sounds, effects, and Discord embeds selected by `raid_details.events`.
- [Settings.json](Settings.json) — the category-level defaults this file overrides.
- [Config.json](Config.json) — the item object format used throughout this file.
