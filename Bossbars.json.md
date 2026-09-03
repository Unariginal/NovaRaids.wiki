# Bossbars.json

Defines the boss bar (and optional action bar) shown to players during each raid phase. Located at `NovaRaids/Bossbars.json`.

<details>
<summary>📄 Full default file</summary>

```json
{
  "setup_phase_example": {
    "bar_color": "blue",
    "bar_style": "progress",
    "bar_text": "<blue>Prepare for battle against %boss_name%!",
    "use_actionbar": true,
    "actionbar_text": "<gold>Raid starts in %raid_phase_timer%"
  },
  "fight_phase_example": {
    "bar_color": "red",
    "bar_style": "notched_20",
    "bar_text": "<red>Boss %boss_name%",
    "use_actionbar": true,
    "actionbar_text": "<red>Raid ends in %raid_phase_timer% <dark_gray>| <red>HP %raid_health%/%raid_max_health%"
  },
  "pre_catch_phase_example": {
    "bar_color": "red",
    "bar_style": "progress",
    "bar_text": "<red>Catching event starts soon, get to a safe place!",
    "use_actionbar": true,
    "actionbar_text": "<red>Catching event starts in %raid_phase_timer%"
  },
  "catch_phase_example": {
    "bar_color": "yellow",
    "bar_style": "progress",
    "bar_text": "<yellow>Time to catch %boss_name%",
    "use_actionbar": true,
    "actionbar_text": "<yellow>Catching event ends in %raid_phase_timer%"
  }
}
```
</details>

> [!NOTE]
> The default file ships one example bar per raid phase (setup, fight, pre-catch, catch), but the key itself (`setup_phase_example`, etc.) is just an ID — which bar applies to which phase is configured elsewhere (per-category/boss settings), not by this key's name.

## Top Level

| Field | Type | Description |
|---|---|---|
| `<bossbar_id>` | object | A single boss bar definition, keyed by its own unique ID. Contains the fields below. |

## Bossbar Fields

| Field | Type | Description |
|---|---|---|
| `bar_color` | string | The color of the boss bar. Only default Minecraft colors are available. |
| `bar_style` | string | The style of the boss bar. See the [list of styles](https://minecraft.wiki/w/Bossbar) on the Minecraft Wiki. |
| `bar_text` | string | The text to show on the boss bar. |
| `use_actionbar` | boolean | Toggle the action bar (text above the player's hotbar). |
| `actionbar_text` | string | The text to show above the player's hotbar during this phase. |

## See Also
- [Settings.json](Settings.json) / [Your_Boss.json](Your_Boss.json) — where a bossbar ID is assigned to a category or boss phase.
- [Events](Events) — per-phase messages and sounds shown alongside the bossbar.
