# Events

The **Events** system is what replaced the old fixed `messages.json` phase-text block (`start_pre_phase`, `boss_defeated`, `catch_phase_warning`, `start_catch_phase`, `raid_end`, `out_of_time`, etc.) and the old fixed Discord embed sections (`raid_start`, `raid_running`, `raid_end`, `raid_failed`) in `discord`/`config.json`.

> [!IMPORTANT]
> Instead of one fixed message per phase, every raid phase now fires a **pre** and **post** event, and each boss picks — per phase — which event *file* to run. This is the single biggest behavior change in this update, so read this page fully before touching a boss's `raid_details.events` section.

## The Nine Event Types

A raid fires a pre/post pair of events for each of these. **pre** fires immediately before that phase/action takes effect, and **post** fires immediately after.

| Type | Fires When |
|---|---|
| `boss_damaged` | A player deals damage to the boss. |
| `boss_defeated` | The boss's health reaches 0. |
| `raid_start` | The raid begins (setup phase starts). |
| `raid_end` | The raid finishes after a successful catch phase (or immediately after defeat, if there's no catch phase). |
| `raid_lost` | The raid ends in failure (e.g. the fight phase timer runs out). |
| `setup_phase` | The setup phase starts/ends. |
| `fight_phase` | The fight phase starts/ends. |
| `catch_warning_phase` | The pre-catch warning phase starts/ends. |
| `catch_phase` | The catch phase starts/ends. |

## Directory Structure

Event files live at:
```
<config>/NovaRaids/events/<event_name>/<pre|post>/<event_id>.json
```
For example, the default files shipped with the mod are `events/raid_start/pre/default.json` and `events/raid_start/post/default.json`. You can add more files alongside `default.json` in the same `pre`/`post` folder (e.g. `events/raid_start/post/hype.json`) and a boss can select any of them by ID.

## Selecting Events Per Boss

Each boss chooses which event file to use for each phase (pre and post separately) via `raid_details.events` in its [Your_Boss.json](Your_Boss.json):
```json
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
}
```
Each `pre`/`post` value is the filename (without `.json`) of a file in that phase's `pre`/`post` folder. This lets different bosses reuse the same base text/effects (by all pointing at `default`) while a special boss points at its own custom event file for a unique announcement, sound, or Discord embed.

## Event File Shape

Every event file (regardless of phase) has the same shape:
```json
{
  "global": true,
  "no_modifier": { /* an Event Section, see below */ },
  "modifier": { /* an Event Section, see below */ }
}
```

| Field | Type | Description |
|---|---|---|
| `global` | boolean | If `true`, this event's messages/commands/effects/titles/molang are sent to every online player. If `false`, they're only sent to the raid's participating players. Sounds and particles always play at the raid's location regardless of this setting — it only affects who receives player-targeted actions. |
| `no_modifier` | object (Event Section) | Used when the raid has no [Category Modifier](Category_Modifier.json) active. |
| `modifier` | object (Event Section) | Used instead of `no_modifier` when the raid has a Category Modifier active — lets you give a modified raid different flavor text, a different embed title, extra fanfare, etc. |

> [!NOTE]
> The whole `no_modifier`/`modifier` section is picked once per raid (based on whether that raid rolled a modifier), not per-field — a raid either runs entirely with the `modifier` section or entirely with the `no_modifier` section for every event it fires.

## Event Section Fields

An Event Section (`no_modifier` or `modifier`) has these fields:
```json
{
  "messages": [],
  "player_commands": [],
  "global_commands": [],
  "sounds": [],
  "particles": [],
  "effects": [],
  "titles": [],
  "molang": [],
  "discord_webhook": null
}
```

| Field | Type | Description |
|---|---|---|
| `messages` | list of strings | Chat messages sent to the relevant players (see `global` above). Supports MiniMessage formatting and placeholders. |
| `player_commands` | list of strings | Console commands run once per relevant player (e.g. with a `%player%` placeholder). |
| `global_commands` | list of strings | Console commands run once for the whole event (not per player). |
| `sounds` | list of objects | See [Sounds](#sounds) below. |
| `particles` | list of objects | See [Particles](#particles) below. |
| `effects` | list of objects | See [Effects](#effects) below. |
| `titles` | list of objects | See [Titles](#titles) below. |
| `molang` | list of objects | See [MoLang](#molang) below. |
| `discord_webhook` | object or `null` | See [Discord Webhook](#discord-webhook) below. Set to `null` to not post a Discord message for this event. |

### Sounds

```json
{
  "sound_resource": "minecraft:entity.ender_dragon.growl",
  "sound_category": "master",
  "volume": 1.0,
  "pitch": 1.0
}
```

| Field | Type | Description |
|---|---|---|
| `sound_resource` | string | The sound event ID to play. |
| `sound_category` | string | The Minecraft sound category to play it in (e.g. `"master"`, `"hostile"`, `"record"`). Defaults to `"master"` if omitted/invalid. |
| `volume` | float | Playback volume. |
| `pitch` | float | Playback pitch. |

Sounds play at the raid's boss location, audible to players within that location's border radius.

### Particles

> [!NOTE]
> Particles use a `"type"` discriminator: `"vanilla"`, `"snowstorm"`, or `"snowstorm_entity"`. All three share `particle_resource` (string, the particle/effect ID to spawn) and `x_offset`/`y_offset`/`z_offset` (double, offset from the raid's boss location).

**`"type": "vanilla"`** — a normal Minecraft particle:
```json
{
  "type": "vanilla",
  "particle_resource": "minecraft:cloud",
  "x_offset": 0.0,
  "y_offset": 1.0,
  "z_offset": 0.0,
  "count": 20,
  "delta_x": 0.5,
  "delta_y": 0.5,
  "delta_z": 0.5,
  "speed": 0.1
}
```
Adds: `count` (integer), `delta_x`/`delta_y`/`delta_z` (double, spread), `speed` (double).

**`"type": "snowstorm"`** — a Cobblemon Bedrock/Snowstorm particle effect spawned at a fixed point:
```json
{
  "type": "snowstorm",
  "particle_resource": "cobblemon:gible_dust",
  "x_offset": 0.0,
  "y_offset": 1.0,
  "z_offset": 0.0
}
```

**`"type": "snowstorm_entity"`** — a Snowstorm particle effect attached to the boss's Pokémon entity (follows it, anchored to named locator points on its model):
```json
{
  "type": "snowstorm_entity",
  "particle_resource": "cobblemon:capture_stars",
  "x_offset": 0.0,
  "y_offset": 0.0,
  "z_offset": 0.0,
  "locators": ["face"]
}
```
Adds: `locators` (list of strings) — the Cobblemon model locator name(s) to anchor the effect to.

### Effects

Applies a status effect to each relevant player:
```json
{
  "effect_resource": "minecraft:glowing",
  "duration": 200,
  "amplifier": 0,
  "ambient": false,
  "show_particles": true,
  "show_icon": true
}
```

| Field | Type | Description |
|---|---|---|
| `effect_resource` | string | The status effect ID to apply. |
| `duration` | integer | Duration. |
| `amplifier` | integer | Effect level (`0` = level I). |
| `ambient` | boolean | Whether the effect is treated as ambient (reduces particle intensity). |
| `show_particles` | boolean | Show the effect's particles. |
| `show_icon` | boolean | Show the effect's icon in the player's HUD. |

### Titles

Shows a title/subtitle to each relevant player:
```json
{
  "title": "<gold>%boss_name%",
  "subtitle": "<gray>has been defeated!",
  "fade_in": 10,
  "stay": 40,
  "fade_out": 10
}
```

| Field | Type | Description |
|---|---|---|
| `title` | string | Title text. Supports MiniMessage formatting and placeholders. |
| `subtitle` | string | Subtitle text. Supports MiniMessage formatting and placeholders. |
| `fade_in` / `stay` / `fade_out` | integer | Timing in ticks (20 ticks = 1 second). |

### MoLang

Runs a Cobblemon MoLang expression or script, with `pokemon`, `player`, and (where relevant) `damage` query values bound:
```json
{
  "type": "expression",
  "molang": "q.pokemon.play_animation('emote')"
}
```

| Field | Type | Description |
|---|---|---|
| `type` | string | Either `"script"` (runs a registered Cobblemon script by identifier) or anything else (treated as an inline MoLang expression). |
| `molang` | string | For `"script"` type: the script's identifier. Otherwise: the MoLang expression itself. |

### Discord Webhook

```json
{
  "message": "<@&role_id_here>",
  "embed_title": "%boss_name% Raid Has Started",
  "fields": [
    {
      "inline": false,
      "name": "Players: %raid_player_count%/%raid_max_players%",
      "value": "Join Now Using `%raid_join_method%`!"
    }
  ],
  "leaderboard_field_layout": {
    "inline": false,
    "name": "%place%%ordinal%. %player%:",
    "value": "%damage% damage"
  }
}
```
*(Taken from the shipped `raid_start`/`post` and `boss_defeated`/`post` default event files.)*

| Field | Type | Description |
|---|---|---|
| `message` | string | Plain webhook message content, sent outside the embed (e.g. a role ping). Required — set to `""` if you don't want any content. |
| `embed_title` | string | The embed's title. |
| `fields` | list of objects | Embed fields, rendered in order — see below. |
| `leaderboard_field_layout` | object *(optional)* | Only needed if any field sets `insert_leaderboard_after`. Template used to render each leaderboard row as its own embed field — see below. |

**`fields[]`**

| Field | Type | Description |
|---|---|---|
| `inline` | boolean | Render this field inline. |
| `name` | string | Field name. |
| `value` | string | Field value. |
| `insert_leaderboard_after` | boolean *(optional)* | If `true`, the current damage leaderboard (top 10) is inserted as additional fields immediately after this one, formatted using `leaderboard_field_layout`. |

**`leaderboard_field_layout`**

| Field | Type | Description |
|---|---|---|
| `inline` | boolean | Render each leaderboard field inline. |
| `name` | string | Supports `%place%`, `%ordinal%`, `%player%`, `%damage%` in addition to the normal raid/boss placeholders. |
| `value` | string | Same placeholder support as `name`. |

> [!TIP]
> Set the whole `discord_webhook` value to `null` if this event shouldn't post/update a Discord message at all (most non-milestone phase events, like `catch_warning_phase`, ship with `null`).

This only fires when `discord_webhook.enabled` is `true` and the raid's category/boss isn't blacklisted in `config.json` — see [Config.json → Discord Webhook](Config.json#discord-webhook--discord_webhook).

## Full Example

<details>
<summary>📄 The shipped <code>raid_start/post/default.json</code></summary>

```json
{
  "global": true,
  "no_modifier": {
    "messages": [
      "%prefix% A raid is starting against %boss_name%!"
    ],
    "player_commands": [],
    "global_commands": [],
    "sounds": [],
    "particles": [],
    "effects": [],
    "titles": [],
    "molang": [],
    "discord_webhook": {
      "message": "<@&role_id_here>",
      "embed_title": "%boss_name% Raid Has Started",
      "fields": [
        {
          "inline": false,
          "name": "Players: %raid_player_count%/%raid_max_players%",
          "value": "Join Now Using `%raid_join_method%`!"
        }
      ]
    }
  },
  "modifier": {
    "messages": [
      "%prefix% A %modifier_name% raid is starting against %boss_name%"
    ],
    "player_commands": [],
    "global_commands": [],
    "sounds": [],
    "particles": [],
    "effects": [],
    "titles": [],
    "molang": [],
    "discord_webhook": {
      "message": "<@&role_id_here>",
      "embed_title": "%modifier_name% %boss_name% Raid Has Started",
      "fields": [
        {
          "inline": false,
          "name": "Players: %raid_player_count%/%raid_max_players%",
          "value": "Join Now Using `%raid_join_method%`!"
        }
      ]
    }
  }
}
```
</details>

## Placeholders

Use the current flat placeholder style (e.g. `%boss_name%`, `%raid_player_count%`, `%raid_max_players%`, `%raid_join_method%`, `%raid_defeated_time%`, `%raid_total_damage%`, `%raid_max_health%`, `%modifier_name%`) — see [Placeholders](Placeholders). `%damage%` is additionally available in `boss_damaged` events. Leaderboard field layouts additionally support `%place%`, `%ordinal%`, and `%player%`.

## See Also
- [Your_Boss.json](Your_Boss.json) — `raid_details.events`, where a boss selects which event file to use per phase.
- [Category_Modifier.json](Category_Modifier.json) — how a raid ends up with a modifier active, controlling whether `no_modifier` or `modifier` is used.
- [Config.json → Discord Webhook](Config.json#discord-webhook--discord_webhook) — connection settings for the Discord integration used by `discord_webhook` blocks here.
- [Messages.json](Messages.json) — command feedback/warnings/leaderboard text that's *not* tied to a raid phase and so stayed in `messages.json`.
