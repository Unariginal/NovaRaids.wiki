# Reward_Presets.json

Defines reusable, named rewards — items, commands, or Pokémon — that can be referenced by ID from [Reward_Pools.json](Reward_Pools.json). Located at `NovaRaids/Reward_Presets.json`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "item_reward_example": {
    "type": "item",
    "item": {
      "id": "minecraft:dirt",
      "count": 1
    },
    "min_count": 1,
    "max_count": 16
  },
  "command_reward_example": {
    "type": "command",
    "commands": [
      "say Command 1: %player% won the reward!",
      "say Command 2: Idk just for fun"
    ]
  },
  "pokemon_reward_example": {
    "type": "pokemon",
    "pokemon": {
      "SpeciesText": "cobblemon:eevee",
      "Level": 1,
      "Shiny": false
    }
  }
}
```
</details>

## Top Level

| Field | Type | Description |
|---|---|---|
| `<preset_id>` | object | A single reward preset, keyed by its own unique ID (e.g. `item_reward_example`). Every preset needs a `type` of `item`, `command`, or `pokemon`. |

## item

| Field | Type | Description |
|---|---|---|
| `type` | string | `"item"` |
| `item` | object | A vanilla item stack, using Minecraft's own item-stack format: `{"id": "minecraft:dirt", "count": 1}`. Component data (enchantments, custom name, etc.) can be added with a `components` object using vanilla's data component format. |
| `min_count` | integer | Minimum amount of the item to give. |
| `max_count` | integer | Maximum amount of the item to give. A random amount between `min_count` and `max_count` (inclusive) is rolled and placed into the `item` stack's `count` when the reward is granted. |

## command

| Field | Type | Description |
|---|---|---|
| `type` | string | `"command"` |
| `commands` | string array | A list of commands run as the server (console) when this reward is granted. Supports placeholders, e.g. `%player%`. See [Placeholders](Placeholders) for the full list. |

## pokemon

> [!NOTE]
> Unlike `item` and `command`, the `pokemon` reward type has no fixed NovaRaids schema — `pokemon` is a raw Cobblemon **PokemonProperties** object, so any key PokemonProperties supports can be used, written with PokemonProperties' own PascalCase key names. Because the field set is open-ended, it's documented here by example rather than as a table.

```json
{
  "type": "pokemon",
  "pokemon": {
    "SpeciesText": "cobblemon:eevee",
    "Level": 1,
    "Shiny": false
  }
}
```

A few real keys pulled from the default file and Cobblemon's `PokemonProperties` class, to get you started:

- `"SpeciesText"` — species, e.g. `"cobblemon:eevee"`
- `"Level"` — Pokémon level
- `"Shiny"` — `true`/`false`
- `"Ability"` — ability name
- `"Nature"` — nature name
- `"Gender"` — `"male"`, `"female"`, or `"genderless"`
- `"HeldItem"` — held item ID
- `"IVs"` / `"EVs"` — individual/effort values
- `"Moves"` — moveset
- `"TeraType"` — tera type
- `"DmaxLevel"` / `"GmaxFactor"` — Dynamax/Gigantamax settings
- `"ScaleModifier"` — size scale
- `"Nickname"` — nickname text

This is not an exhaustive list — any key PokemonProperties supports will work. Refer to Cobblemon's PokemonProperties documentation for the full list of supported keys and value formats.

## Referencing Presets Elsewhere

When a `reward_preset` ID is referenced from [Reward_Pools.json](Reward_Pools.json) or a boss/category reward distribution section, it's parsed as a placeholder string first, so an ID containing something like `%boss_id%` can be used to dynamically pick a different preset per boss.

## See Also
- [Reward_Pools.json](Reward_Pools.json) — weighted pools that roll from these presets (or inline `unset` rewards using this same schema).
- [Settings.json](Settings.json) / [Your_Boss.json](Your_Boss.json) — where reward pools/presets ultimately get attached to a category or boss.
