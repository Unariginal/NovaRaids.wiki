# Config.json

The mod's global settings: raid behavior, item/voucher/pass/raid-ball templates, and the Discord webhook connection. Located at `NovaRaids/config.json`.

> [!WARNING]
> **v1.0.0 breaking changes in this file:** `automatic_battle_delay_seconds` was renamed to `automatic_battle_delay`; `default_voucher`, `default_pass`, and `passes_enabled` were removed; every item field now uses the [item object format](#item-object-format) instead of a bare item ID; and the old `discord` block (previously in `messages.json`) was replaced by the `discord_webhook` section below, with embed content moving to the [Events](Events) system.

<details>
<summary>📄 Full default file</summary>

```json
{
  "debug": false,
  "use_experimental_shared_battles": false,
  "max_loaded_history_files": 100,
  "use_placeholder_api": false,
  "raid_settings": {
    "use_queue_system": false,
    "run_raids_with_no_players": false,
    "hide_other_catch_encounters": true,
    "hide_other_players_in_raid": false,
    "hide_other_pokemon_in_raid": false,
    "reduce_large_pokemon_size": true,
    "disable_spawns_in_arena": true,
    "bosses_have_infinite_pp": false,
    "allow_experience_gain": false,
    "automatic_battles": false,
    "automatic_battle_delay": 2,
    "disable_contraband_in_catch_phase": false,
    "global_contraband": {
      "banned_pokemon": ["weedle", "caterpie"],
      "banned_moves": ["tackle", "bite"],
      "banned_abilities": ["wonderguard", "healer"],
      "banned_held_items": ["cobblemon:leftovers"],
      "banned_bag_items": ["cobblemon:revive"]
    }
  },
  "item_settings": {
    "voucher_settings": {
      "vouchers_enabled": true,
      "vouchers_join_raids": false,
      "global_choice_voucher": {
        "voucher_item": { "id": "minecraft:feather", "count": 1 },
        "voucher_name": "<light_purple>Global Raid Voucher",
        "voucher_lore": ["<gray>Use to start a raid!"]
      },
      "global_random_voucher": {
        "voucher_item": { "id": "minecraft:feather", "count": 1 },
        "voucher_name": "<aqua>Random Raid Voucher",
        "voucher_lore": ["<gray>Use to start a random raid!"]
      }
    },
    "pass_settings": {
      "global_pass": {
        "pass_item": { "id": "minecraft:paper", "count": 1 },
        "pass_name": "<light_purple>Global Raid Pass",
        "pass_lore": ["<gray>Use to join a raid!"]
      }
    },
    "raid_ball_settings": {
      "raid_balls_enabled": true,
      "player_linked_raid_balls": true,
      "raid_balls": {
        "premier": {
          "pokeball_item": { "id": "cobblemon:premier_ball", "count": 1 },
          "pokeball_name": "<red>Raid Pokeball",
          "pokeball_lore": ["<gray>Use this to try and capture raid bosses!"]
        },
        "ultra": {
          "pokeball_item": { "id": "cobblemon:ultra_ball", "count": 1 },
          "pokeball_name": "<red>Raid Pokeball",
          "pokeball_lore": ["<gray>Use this to try and capture raid bosses!"]
        },
        "master": {
          "pokeball_item": { "id": "cobblemon:master_ball", "count": 1 },
          "pokeball_name": "<red>Raid Pokeball",
          "pokeball_lore": ["<gray>Use this to try and capture raid bosses!"]
        }
      }
    }
  },
  "discord_webhook": {
    "enabled": false,
    "url": "https://discord.com/api/webhooks/your_webhook_url",
    "username": "Raid Alert!",
    "avatar_url": "https://cdn.modrinth.com/data/MdwFAVRL/e54083a07bcd9436d1f8d2879b0d821a54588b9e.png",
    "thumbnail_database_url": "https://play.pokemonshowdown.com/sprites/%rute%/%pokemon%%form%.gif",
    "update_rate_seconds": 15,
    "delete_if_no_fight_phase": true,
    "blacklisted_categories": [],
    "blacklisted_bosses": [],
    "category_name_overrides": {},
    "boss_name_overrides": {}
  }
}
```
</details>

## Top Level

| Field | Type | Default | Description |
|---|---|---|---|
| `debug` | boolean | `false` | Prints extra debug information to console. |
| `use_experimental_shared_battles` | boolean | `false` | ⚠️ Experimental. Lets multiple players share one battle instance against the boss instead of each getting their own. Also, not implemented yet; just preparing for future updates. |
| `max_loaded_history_files` | boolean | `100` | Max raid history files kept loaded at once (oldest pruned first). |
| `use_placeholder_api` | boolean | `false` | Resolve PlaceholderAPI placeholders (`%novaraids:boss_name%` style) in addition to the built-in ones. Requires PlaceholderAPI installed. See [Placeholders](Placeholders). |

## Raid Settings — `raid_settings`

| Field | Type | Default | Description |
|---|---|---|---|
| `use_queue_system` | boolean | `false` | Queue raids instead of allowing several to run at once. |
| `run_raids_with_no_players` | boolean | `false` | Allow scheduled raids to start with nobody online. |
| `hide_other_catch_encounters` | boolean | `true` | Hide other players' catch encounters during the same raid. |
| `hide_other_players_in_raid` | boolean | `false` | Hide other players participating in the same raid. |
| `hide_other_pokemon_in_raid` | boolean | `false` | Hide other players' Pokémon in the same raid (if `false`, they're teleported to the arena edge instead). |
| `reduce_large_pokemon_size` | boolean | `true` | Shrink oversized boss scales down to a manageable render size. |
| `disable_spawns_in_arena` | boolean | `true` | Stop wild Pokémon spawning inside an active raid arena. |
| `bosses_have_infinite_pp` | boolean | `false` | Give raid bosses infinite move PP. |
| `allow_experience_gain` | boolean | `false` | Let players' Pokémon gain EXP from raid battles. |
| `automatic_battles` | boolean | `false` | Auto-enter players into a battle instead of requiring a manual challenge. |
| `automatic_battle_delay` | integer | `2` | Seconds before an automatic battle starts. **Renamed** from `automatic_battle_delay_seconds`. |
| `disable_contraband_in_catch_phase` | boolean | `false` | Skip contraband checks during the catch phase. |
| `global_contraband` | object | — | Server-wide banned Pokémon/moves/abilities/held items/bag items. Same shape as [Boss_Contraband.json](Boss_Contraband.json). |

## Item Settings — `item_settings`

> [!NOTE]
> Every item field below (vouchers, passes, raid balls) uses the [item object format](#item-object-format), not a bare item ID.

**Voucher Settings** — `item_settings.voucher_settings`

| Field | Type | Default | Description |
|---|---|---|---|
| `vouchers_enabled` | boolean | `true` | Master toggle for raid vouchers. |
| `vouchers_join_raids` | boolean | `false` | Using a voucher immediately joins the raid it started. *Not present in the shipped default — add it manually to opt in.* |
| `global_choice_voucher` | object | — | Voucher that lets a player pick which boss to fight. Fields: `voucher_item`, `voucher_name`, `voucher_lore`. |
| `global_random_voucher` | object | — | Voucher that starts a random boss. Same fields as above. |

> [!IMPORTANT]
> **Removed:** `default_voucher` no longer exists — only `global_choice_voucher`/`global_random_voucher` remain.

**Pass Settings** — `item_settings.pass_settings`

| Field | Type | Default | Description |
|---|---|---|---|
| `global_pass` | object | — | The server-wide raid pass item. Fields: `pass_item`, `pass_name`, `pass_lore`. |

> [!IMPORTANT]
> **Removed:** `passes_enabled` and `default_pass` no longer exist — only `global_pass` remains. A category or boss can still require a pass through its own settings (see [Settings.json](Settings.json), [Your_Boss.json](Your_Boss.json)).

**Raid Ball Settings** — `item_settings.raid_ball_settings`

| Field | Type | Default | Description |
|---|---|---|---|
| `raid_balls_enabled` | boolean | `true` | Require raid pokeballs instead of allowing normal ones. |
| `player_linked_raid_balls` | boolean | `true` | *(New)* Bind a raid pokeball to the player it was given to. |
| `raid_balls` | object | — | Map of raid-ball ID → `{pokeball_item, pokeball_name, pokeball_lore}`. |

## Item Object Format

Every item field across NovaRaids's configs (vouchers, passes, raid balls, boss held items, item rewards) uses this shape instead of a bare item-ID string with a separate `*_data` field:

```json
{
  "id": "minecraft:feather",
  "count": 1,
  "components": {}
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Item ID. |
| `count` | integer | Stack size. |
| `components` | object *(optional)* | Data components (enchantments, custom name, etc.), using vanilla's item component format. |

## Discord Webhook — `discord_webhook`

> [!NOTE]
> This replaces the old `discord` block from `messages.json`. Connection/behavior settings live here; the actual embed **content** per raid phase now lives in each phase's [Events](Events) file.

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `false` | Master toggle for the Discord integration. |
| `url` | string | — | The webhook URL to post to. |
| `username` | string | `"Raid Alert!"` | Username the webhook posts as. |
| `avatar_url` | string | — | Avatar image URL for the webhook. |
| `thumbnail_database_url` | string | — | Sprite URL template for the embed thumbnail. Supports `%rute%`, `%pokemon%`, `%form%`. |
| `update_rate_seconds` | integer | `15` | How often the in-progress embed refreshes. |
| `delete_if_no_fight_phase` | boolean | `true` | Delete (rather than finalize) the webhook message if the raid never reaches its fight phase. |
| `blacklisted_categories` | string array | `[]` | Categories that never post a webhook message. |
| `blacklisted_bosses` | string array | `[]` | Bosses that never post a webhook message. |
| `category_name_overrides` | object | `{}` | Category ID → display name, overrides `%category%` in webhook text. |
| `boss_name_overrides` | object | `{}` | Boss ID → display name, overrides `%boss_name%` in webhook text. |

To change what a webhook message actually *says* for `raid_start`, `boss_defeated`, `raid_lost`, etc., edit that phase's event file — see [Events](Events).

## See Also
- [Events](Events) — per-phase messages, sounds, and Discord embed content.
- [Settings.json](Settings.json) — per-category item/contraband overrides.
- [Your_Boss.json](Your_Boss.json) — per-boss item/contraband overrides.
