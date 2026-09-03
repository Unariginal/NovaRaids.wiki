# Schedules.json

Defines automatic raid schedules — timers that start a raid on their own, independent of players. Located at `NovaRaids/Schedules.json`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "timezone": "EST",
  "schedules": [
    {
      "type": "random",
      "min_seconds": 1200,
      "max_seconds": 3600,
      "bosses": [
        {
          "type": "category",
          "category_id": "common",
          "weight": 5.0,
          "blacklisted_bosses": []
        },
        {
          "type": "boss",
          "boss_id": "example_eevee",
          "weight": 5.0
        }
      ]
    },
    {
      "type": "cron",
      "expression": "0 30 0 ? * * *",
      "bosses": [
        {
          "type": "category",
          "category_id": "common",
          "weight": 5.0,
          "blacklisted_bosses": []
        },
        {
          "type": "boss",
          "boss_id": "example_eevee",
          "weight": 5.0
        }
      ]
    },
    {
      "type": "cron",
      "expression": "@hourly",
      "bosses": [
        {
          "type": "category",
          "category_id": "common",
          "weight": 5.0,
          "blacklisted_bosses": []
        },
        {
          "type": "boss",
          "boss_id": "example_eevee",
          "weight": 5.0
        }
      ]
    },
    {
      "type": "specific",
      "times": [
        "00:00:00",
        "00:15:00",
        "00:30:00",
        "00:45:00",
        "01:00:00",
        "01:43:01",
        "01:54:32",
        "01:59:59"
      ],
      "bosses": [
        {
          "type": "category",
          "category_id": "common",
          "weight": 5.0,
          "blacklisted_bosses": []
        },
        {
          "type": "boss",
          "boss_id": "example_eevee",
          "weight": 5.0
        }
      ]
    }
  ]
}
```
</details>

## Top Level

| Field | Type | Description |
|---|---|---|
| `timezone` | string | Java `ZoneId`-compatible timezone/offset ID (e.g. `"EST"`, `"America/New_York"`, `"UTC"`) that all schedule times, including cron expressions, are evaluated against. |
| `schedules` | array | A list of schedule entries. Each entry starts a raid on its own timer, independent of the others. |

## Schedule Types

Every entry in `schedules` needs a `type` of `random`, `cron`, or `specific`, plus that type's own fields, plus a shared `bosses` array (see [Boss Selection](#boss-selection) below).

### random

| Field | Type | Description |
|---|---|---|
| `type` | string | `"random"` |
| `min_seconds` | integer | Minimum number of seconds to wait before the next raid from this schedule. |
| `max_seconds` | integer | Maximum number of seconds to wait before the next raid from this schedule. A random value between `min_seconds` and `max_seconds` (inclusive) is rolled each time. |

### cron

| Field | Type | Description |
|---|---|---|
| `type` | string | `"cron"` |
| `expression` | string | A cron expression, OR one of the supported nicknames: `@yearly`, `@annually`, `@monthly`, `@weekly`, `@daily`, `@midnight`, `@hourly`. |

Cron expressions here use **7 space-separated fields**, in this order:
```
second minute hour day-of-month month day-of-week year
```

> [!IMPORTANT]
> This is one field longer than the classic 5/6-field Unix cron format — the **year field is required, not optional**. Omitting it (using a 6-field expression) will silently fail to parse as expected, so a schedule copied from a typical cron generator needs a trailing year field added. `?` is supported (and required at least once between day-of-month/day-of-week, same as Quartz-style cron) to mean "no specific value", and `*` means "every value". For example, `0 30 0 ? * * *` fires at 00:30:00 every day, every year.

### specific

| Field | Type | Description |
|---|---|---|
| `type` | string | `"specific"` |
| `times` | string array | A list of local times (`"HH:mm:ss"`, 24-hour) at which this schedule fires, every day. |

## Boss Selection

Every schedule entry has a `bosses` array — a weighted pool the schedule rolls from when it's time to start a raid. Each entry needs a `type` of `category` or `boss`:

| Field | Type | Applies To | Description |
|---|---|---|---|
| `type` | string | both | `"category"` or `"boss"`. |
| `category_id` | string | `category` | ID of the category to pick a random boss from. |
| `boss_id` | string | `boss` | ID of a specific boss to start. |
| `weight` | double | both | Relative weight of this entry against the others in the `bosses` array. |
| `blacklisted_bosses` | string array *(optional)* | `category` | Boss IDs from this category that should never be picked by this schedule entry. |

## Viewing Schedules In-Game

`/raid schedule` prints every schedule's upcoming fire time(s). See [Commands](Commands) for permissions and usage.

## See Also
- [Commands](Commands) — the `/raid schedule` command.
- [Settings.json](Settings.json) / [Your_Boss.json](Your_Boss.json) — category and boss IDs referenced by `bosses` entries.
