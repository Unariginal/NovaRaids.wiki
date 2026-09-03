# Category Modifier

A **Category Modifier** is a randomly-selected (or explicitly chosen) variant applied to a boss when a raid starts — for example a "hard mode" variant that boosts the boss's level/health, or a "shiny guaranteed" variant. A modifier is scoped to a category, and offsets or overrides the pieces of a boss's Pokémon, boss details, raid details, and catch settings for that one raid. Located at `<config>/NovaRaids/categories/<category_id>/modifiers/<modifier_id>.json`.

> [!NOTE]
> Any field an offset/override applies to that isn't otherwise mentioned is left as the boss's own value.

## How Selection Works

When a raid is started without an explicit modifier, NovaRaids rolls a weighted random choice between "no modifier" and every modifier defined in that boss's category:
- The category's `no_modifier_weight` (from [Settings.json](Settings.json)) is weighed against the sum of every modifier file's own `modifier_weight` in that category's `modifiers/` folder.
- If the roll lands on "no modifier," the raid starts with no modifier applied at all.
- Otherwise, the corresponding modifier is applied.

> [!TIP]
> A modifier can also be picked explicitly (bypassing the random roll):
> ```
> /raid start <boss> <modifier> <require_pass>
> /raid start random [category] <modifier> <require_pass>
> ```
> Pass `no_modifier` as the modifier argument to explicitly force no modifier. See [Commands](Commands) for the full command list.

<details>
<summary>📄 Full default file</summary>

```json
{
  "modifier_id": "example",
  "modifier_name": "Example",
  "modifier_weight": 1,
  "boss_pokemon_modifiers": {
    "level_offset": 10,
    "shiny_override": false,
    "dynamax_level_offset": 0,
    "scale_offset": 1.0,
    "ivs_override_toggle": false,
    "ivs_modifier": {
      "Base": {
        "cobblemon:hp": 0,
        "cobblemon:attack": 0,
        "cobblemon:defence": 0,
        "cobblemon:special_attack": 0,
        "cobblemon:special_defence": 0,
        "cobblemon:speed": 0
      },
      "HyperTrained": {}
    },
    "evs_override_toggle": false,
    "evs_modifier": {
      "cobblemon:hp": 0,
      "cobblemon:attack": 0,
      "cobblemon:defence": 0,
      "cobblemon:special_attack": 0,
      "cobblemon:special_defence": 0,
      "cobblemon:speed": 0
    }
  },
  "boss_detail_modifiers": {
    "base_health_offset": 1000,
    "health_increase_offset": 500,
    "glowing_override": false,
    "glow_color_override_toggle": false,
    "glow_color_override": "yellow",
    "skill_level_offset": 0
  },
  "raid_detail_modifiers": {
    "minimum_level_offset": 0,
    "maximum_level_offset": 0,
    "setup_phase_time_offset": 0,
    "fight_phase_time_offset": 0,
    "catch_phase_override_toggle": false,
    "do_catch_phase_override": false,
    "pre_catch_phase_time_offset": 0,
    "catch_phase_time_offset": 0,
    "minimum_party_size_offset": 0,
    "maximum_party_size_offset": 0,
    "override_category_distribution": false,
    "reward_distribution": []
  },
  "catch_setting_modifiers": {
    "level_override_offset": 0,
    "place_modifiers": [
      {
        "place": "participating",
        "override_shiny_chance": false,
        "shiny_chance": 0.0,
        "override_min_perfect_ivs": false,
        "min_perfect_ivs": 0
      }
    ]
  }
}
```
</details>

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `modifier_id` | string | `"example"` | The ID of the modifier, used in commands (e.g. `/raid start <boss> <modifier_id> <require_pass>`) and must match its filename. |
| `modifier_name` | string | `"Example"` | The display name of the modifier, used where `%modifier_name%` is present. |
| `modifier_weight` | integer | `1` | The weight of this modifier being randomly selected, weighed against the category's `no_modifier_weight` and every other modifier in the category. See [How Selection Works](#how-selection-works) above. |

## Boss Pokémon Modifiers — `boss_pokemon_modifiers`

Offsets/overrides applied to the boss's rolled Pokémon (see [Your_Boss.json → Pokémon Details](Your_Boss.json)).

| Field | Type | Default | Description |
|---|---|---|---|
| `level_offset` | integer | `10` | Added to the boss's level. |
| `shiny_override` | boolean | `false` | If `true`, forces the boss to be shiny regardless of its own `shiny` setting. |
| `dynamax_level_offset` | integer | `0` | Added to the boss's dynamax level (clamped `0`-`10`). |
| `scale_offset` | float | `1.0` | Added to the boss's scale. |
| `ivs_override_toggle` | boolean | `false` | If `true`, `ivs_modifier` entirely replaces the boss's IVs instead of being added to them. |
| `ivs_modifier` | object | — | IVs to add to (or, with the toggle above, replace) the boss's IVs. Uses the same Cobblemon IV codec format as a boss file's `ivs` — see [Your_Boss.json](Your_Boss.json). |
| `evs_override_toggle` | boolean | `false` | If `true`, `evs_modifier` entirely replaces the boss's EVs instead of being added to them. |
| `evs_modifier` | object | — | EVs to add to (or, with the toggle above, replace) the boss's EVs. Uses the same Cobblemon EV codec format as a boss file's `evs`. |

## Boss Detail Modifiers — `boss_detail_modifiers`

Offsets/overrides applied to the boss's details (see [Your_Boss.json → Boss Details](Your_Boss.json#boss-details--boss_details)).

| Field | Type | Default | Description |
|---|---|---|---|
| `base_health_offset` | integer | `1000` | Added to the boss's base health. |
| `health_increase_offset` | integer | `500` | Added to the boss's per-player health increase. |
| `glowing_override` | boolean | `false` | If `true`, forces the boss to glow regardless of its own `apply_glowing` setting. |
| `glow_color_override_toggle` | boolean | `false` | If `true`, `glow_color_override` replaces the boss's glow color. |
| `glow_color_override` | string | `"yellow"` | The glow color to use when the toggle above is `true`. |
| `skill_level_offset` | integer | `0` | Added to the boss's AI skill level. |

## Raid Detail Modifiers — `raid_detail_modifiers`

Offsets/overrides applied to the boss's raid details (see [Your_Boss.json → Raid Details](Your_Boss.json#raid-details--raid_details)).

| Field | Type | Default | Description |
|---|---|---|---|
| `minimum_level_offset` | integer | `0` | Added to the raid's minimum allowed party Pokémon level. |
| `maximum_level_offset` | integer | `0` | Added to the raid's maximum allowed party Pokémon level. |
| `setup_phase_time_offset` | integer | `0` | Added to the setup phase duration, in seconds. |
| `fight_phase_time_offset` | integer | `0` | Added to the fight phase duration, in seconds. |
| `catch_phase_override_toggle` | boolean | `false` | If `true`, `do_catch_phase_override` replaces whether this raid has a catch phase. |
| `do_catch_phase_override` | boolean | `false` | The value to use when the toggle above is `true`. |
| `pre_catch_phase_time_offset` | integer | `0` | Added to the pre-catch phase duration, in seconds. |
| `catch_phase_time_offset` | integer | `0` | Added to the catch phase duration, in seconds. |
| `minimum_party_size_offset` | integer | `0` | Added to the raid's minimum required party size. |
| `maximum_party_size_offset` | integer | `0` | Added to the raid's maximum allowed party size. |
| `override_category_distribution` | boolean | `false` | Same meaning as the boss-level field of the same name — if `true`, this modifier's own `reward_distribution` replaces the category's instead of merging with it. |
| `reward_distribution` | list of objects | `[]` | Additional reward distribution entries applied on top of the boss/category's when this modifier is active. Same format as [Settings.json → Reward Distribution](Settings.json#reward-distribution--reward_distribution). |

## Catch Setting Modifiers — `catch_setting_modifiers`

Offsets/overrides applied to the boss's catch settings (see [Your_Boss.json → Catch Settings](Your_Boss.json#catch-settings--catch_settings)).

| Field | Type | Default | Description |
|---|---|---|---|
| `level_override_offset` | integer | `0` | Added to the catch encounter's level override. |
| `place_modifiers` | list of objects | — | Per-placement overrides for the catch encounter's shiny chance and minimum perfect IVs, matched against the boss's `catch_settings.places` by `place` string — see below. |

**`place_modifiers[]`**

| Field | Type | Default | Description |
|---|---|---|---|
| `place` | string | `"participating"` | Placement string to match (e.g. `"participating"`). |
| `override_shiny_chance` | boolean | `false` | If `true`, `shiny_chance` replaces the shiny chance for this placement. |
| `shiny_chance` | float | `0.0` | The shiny chance to use when the toggle above is `true` (`1/shiny_chance`, `0` to disable). |
| `override_min_perfect_ivs` | boolean | `false` | If `true`, `min_perfect_ivs` replaces the minimum perfect IVs for this placement. |
| `min_perfect_ivs` | integer | `0` | The minimum perfect IVs to use when the toggle above is `true`. |

## See Also
- [Settings.json](Settings.json) — `no_modifier_weight`, which this modifier's `modifier_weight` is weighed against.
- [Your_Boss.json](Your_Boss.json) — the boss fields these modifiers offset/override.
- [Commands](Commands) — `/raid start` syntax for explicitly picking a modifier.
- [Placeholders](Placeholders) — `%modifier_name%`, `%modifier_id%`, and other Category Modifier placeholders usable in messages/events while a modifier is active.
