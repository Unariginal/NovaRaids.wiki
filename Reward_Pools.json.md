# Reward_Pools.json

Defines weighted pools of rewards that a boss or category rolls from when a raid ends. Located at `NovaRaids/Reward_Pools.json`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "pool_example_1": {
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
  },
  "pool_example_2": {
    "allow_duplicates": false,
    "min_rolls": 1,
    "max_rolls": 1,
    "rewards": [
      {
        "type": "preset",
        "weight": 5.0,
        "reward_preset": "pokemon_reward_example"
      },
      {
        "type": "preset",
        "weight": 2.0,
        "reward_preset": "command_reward_example"
      }
    ]
  }
}
```
</details>

> [!IMPORTANT]
> Every object in a pool's `rewards` array **must** declare a `type` of either `preset` or `unset`. Configs that omit it will fail to parse.
> - `"type": "preset"` — references a reward defined in [Reward_Presets.json](Reward_Presets.json) by ID.
> - `"type": "unset"` — defines the reward inline, using the exact same schema as an entry in [Reward_Presets.json](Reward_Presets.json).

## Top Level

| Field | Type | Description |
|---|---|---|
| `<pool_id>` | object | A single reward pool, keyed by its own unique ID (e.g. `pool_example_1`). Contains the fields below. |

## Pool Fields

| Field | Type | Description |
|---|---|---|
| `allow_duplicates` | boolean | If the same reward entry can be rolled more than once for a single player from this pool. |
| `min_rolls` | integer | Minimum number of times this pool rolls a reward when it's used. |
| `max_rolls` | integer | Maximum number of times this pool rolls a reward when it's used. A random value between `min_rolls` and `max_rolls` (inclusive) is rolled each time the pool is used. |
| `rewards` | array | A weighted list of rewards this pool can roll from. See [Reward Entry Types](#reward-entry-types) below. |

## Reward Entry Types

| Field | Type | Applies To | Description |
|---|---|---|---|
| `type` | string | both | `"preset"` or `"unset"` — see the callout above. |
| `weight` | double | both | Relative weight of this entry against the others in the `rewards` array. |
| `reward_preset` | string | `preset` | ID of a reward defined in [Reward_Presets.json](Reward_Presets.json) to grant. |
| `reward` | object | `unset` | An inline reward, using the exact same schema as an entry in [Reward_Presets.json](Reward_Presets.json). |

## See Also
- [Reward_Presets.json](Reward_Presets.json) — the reward schema referenced by both `reward_preset` and inline `reward` entries.
- [Settings.json](Settings.json) / [Your_Boss.json](Your_Boss.json) — where a reward pool ID is assigned to a category or boss.
