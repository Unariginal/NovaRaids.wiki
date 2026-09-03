# Locations.json

Defines the physical locations a raid can spawn at — where the boss stands, the world, arena size, and an optional separate join point. Located at `NovaRaids/Locations.json`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "example_location": {
    "name": "Example Location",
    "boss_location": {
      "x_pos": 0.0,
      "y_pos": 100.0,
      "z_pos": 0.0,
      "yaw": 0.0,
      "pitch": 0.0
    },
    "world": "minecraft:overworld",
    "border_radius": 30,
    "boss_pushback_radius": 5,
    "use_join_location": true,
    "join_location": {
      "x_pos": 0.0,
      "y_pos": 100.0,
      "z_pos": 7.0,
      "yaw": 0.0,
      "pitch": 0.0
    }
  },
  "another_location": {
    "name": "Another Location",
    "boss_location": {
      "x_pos": 10.0,
      "y_pos": 100.0,
      "z_pos": 0.0,
      "yaw": 0.0,
      "pitch": 0.0
    },
    "world": "minecraft:overworld",
    "border_radius": 30,
    "boss_pushback_radius": 5,
    "use_join_location": true,
    "join_location": {
      "x_pos": 10.0,
      "y_pos": 100.0,
      "z_pos": 7.0,
      "yaw": 0.0,
      "pitch": 0.0
    }
  }
}
```
</details>

## Top Level

| Field | Type | Description |
|---|---|---|
| `<location_id>` | object | A single location entry, keyed by its own unique ID (e.g. `example_location`). This is the ID referenced by a boss's `locations` list in [Your_Boss.json](Your_Boss.json). Contains the fields below. |

## Location Fields

| Field | Type | Description |
|---|---|---|
| `name` | string | Display name of the location. Supports the `%raid_location%` placeholder. |
| `boss_location` | object | Where the boss stands, including its facing direction. See [Boss Location](#boss-location) below. |
| `world` | string | The world for this raid to happen in. Use `/raid world` in-game to get the identifier for your current world — see [Commands](Commands). |
| `border_radius` | integer | External radius of this location's arena. |
| `boss_pushback_radius` | integer | Pushback radius of the boss at this location. |
| `use_join_location` | boolean | If `true`, players are teleported to `join_location` when they join a raid here instead of spawning near the boss. |
| `join_location` | object | Where players are teleported to when joining, if `use_join_location` is `true`. See [Join Location](#join-location) below. |

### Boss Location

`boss_location` — where the boss stands and which way it faces.

| Field | Type | Description |
|---|---|---|
| `x_pos` | double | X position of the boss. |
| `y_pos` | double | Y position of the boss. |
| `z_pos` | double | Z position of the boss. |
| `yaw` | double | Body rotation (left/right) of the boss, `0`-`360`. |
| `pitch` | double | Head rotation (up/down) of the boss, `0`-`360`. |

### Join Location

`join_location` — where players land when they join the raid, only used if `use_join_location` is `true`.

> [!NOTE]
> Make sure this position is within the location's `border_radius`, or players may be teleported outside the arena.

| Field | Type | Description |
|---|---|---|
| `x_pos` | double | X position of the join point. |
| `y_pos` | double | Y position of the join point. |
| `z_pos` | double | Z position of the join point. |
| `yaw` | double | Body rotation (left/right) of the player, `0`-`360`. |
| `pitch` | double | Head rotation (up/down) of the player, `0`-`360`. |

## See Also
- [Your_Boss.json](Your_Boss.json) — assigns a boss to one or more locations, each with its own selection weight.
- [Commands](Commands) — the `/raid world` command for finding a world identifier to use here.
