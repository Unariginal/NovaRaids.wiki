# Messages.json

Command feedback, warnings, and the leaderboard text format — the pieces of plugin text that aren't tied to a specific raid-phase event. Located at `<config>/NovaRaids/messages.json`.

> [!WARNING]
> **Major restructuring in this update.** The old flat `messages: { ... }` object (raid-phase text like `start_pre_phase`, `boss_defeated`, `catch_phase_warning`, `start_catch_phase`, `catch_phase_end`, `raid_end`, `out_of_time`, `player_damage_report`, leaderboard text, etc.) and the entire `discord: { ... }` block are both **gone** from this file.

> [!NOTE]
> - Raid-phase text (what used to live under `messages`) is now configured **per event**, per raid phase, through the new Events system — see [Events](Events). This is what lets different text/sounds/titles/webhooks fire for `raid_start`, `boss_defeated`, `raid_lost`, etc., and lets a Category Modifier swap in different text entirely.
> - Discord connection settings moved to `config.json`'s new `discord_webhook` block — see [Config.json → Discord Webhook](Config.json#discord-webhook--discord_webhook). Embed content (title/fields) moved into each event's `discord_webhook` section — see [Events](Events).
>
> `messages.json` now only holds command feedback, warnings, and the leaderboard text format — the pieces that aren't tied to a specific raid-phase event.

<details>
<summary>📄 Full default file</summary>

```json
{
  "prefix": "<dark_gray>[</dark_gray><color:#ffbf00>RAID<dark_gray>]</dark_gray>",
  "not_enough_players": "%prefix% There wasn't enough players to start the raid!",
  "no_available_locations": "%prefix% Failed to start raid. All possible locations are busy.",
  "commands": {
    "reload": "%prefix% Reloaded!",
    "raid_stopped": "%prefix% You've stopped the raid against %boss_name%!",
    "give_invalid_category": "%prefix% Category %category% does not exist!",
    "give_invalid_boss": "%prefix% Boss %boss% does not exist!",
    "give_invalid_pokeball": "%prefix% Pokeball %pokeball% does not exist!",
    "give_failed_to_give": "%prefix% Failed to give the item!",
    "give_received_item": "%prefix% You received %amount% raid %item%!",
    "give_feedback": "%prefix% Successfully gave %target% %amount% raid %item%",
    "checkbanned_no_banned_pokemon": "%prefix% There are no banned pokemon!",
    "checkbanned_no_banned_moves": "%prefix% There are no banned moves!",
    "checkbanned_no_banned_abilities": "%prefix% There are no banned abilities!",
    "checkbanned_no_banned_held_items": "%prefix% There are no banned held items!",
    "checkbanned_no_banned_bag_items": "%prefix% There are no banned bag items!"
  },
  "feedback": {
    "joined_raid": "%prefix% You've successfully joined the %boss_name% raid!",
    "no_active_raids": "%prefix% There are no active raids!",
    "no_queued_raids": "%prefix% There are no queued raids!",
    "used_voucher": "%prefix% You've successfully started a raid for %boss_name%!",
    "queue_item_cancelled": "%prefix% You've cancelled the queue for %boss_name%!",
    "added_to_queue": "%prefix% %boss_name% has been added to the queue!",
    "warnings": {
      "no_pass": "%prefix% This raid requires a pass to join!",
      "already_in_raid": "%prefix% You're already participating in a raid!",
      "no_pass_needed": "%prefix% This raid does not require a pass!",
      "not_joinable": "%prefix% This raid is no longer joinable!",
      "not_enough_pokemon": "%prefix% You need at least %raid_min_party_size% pokemon to join this raid!",
      "too_many_pokemon": "%prefix% You can only have up to %raid_max_party_size% pokemon in this raid!",
      "max_players": "%prefix% This raid is full!",
      "minimum_level": "%prefix% Your pokemon must be above level %raid_min_level%!",
      "maximum_level": "%prefix% Your pokemon must be below level %raid_max_level%!",
      "banned_pokemon": "%prefix% %banned% is banned from raids!",
      "banned_move": "%prefix% %banned% is banned from raids!",
      "banned_ability": "%prefix% %banned% is banned from raids!",
      "banned_held_item": "%prefix% %banned% is banned from raids!",
      "banned_bag_item": "%prefix% %banned% is banned from raids!",
      "cooldown": "%prefix% You're on cooldown!",
      "battle_during_raid": "%prefix% You can't battle wild pokemon during a raid!",
      "not_your_encounter": "%prefix% This isn't your catch encounter!",
      "not_your_raid_pokeball": "%prefix% That isn't your raid pokeball!",
      "raid_pokeball_outside_raid": "%prefix% You can't use raid pokeballs outside of a raid!",
      "not_catch_phase": "%prefix% You can only use this during the catch phase!",
      "normal_pokeball": "%prefix% You can only use raid pokeballs in a raid!",
      "no_bosses_available": "%prefix% There are no bosses available!",
      "boss_doesnt_exist": "%prefix% This boss doesn't exist!",
      "category_doesnt_exist": "%prefix% This category doesn't exist!"
    }
  },
  "leaderboard": {
    "header": "------- Raid Results -------",
    "placement": " - [%place%%ordinal%] %player% : %damage% damage",
    "individual": "You placed %place%%ordinal% with %damage% damage!"
  }
}
```
</details>

## Top Level

| Key | Default Text |
|---|---|
| `prefix` | `<dark_gray>[</dark_gray><color:#ffbf00>RAID<dark_gray>]</dark_gray>` |
| `not_enough_players` | `%prefix% There wasn't enough players to start the raid!` |
| `no_available_locations` | `%prefix% Failed to start raid. All possible locations are busy.` |

`prefix` is used in most plugin messages, referenced as `%prefix%`, and supports MiniMessage formatting.

## Commands — `commands`

> [!NOTE]
> Renamed from the old `*_command`/`*_command_*` key style — the `command`/`_command` infix has been dropped from every key (e.g. `give_command_invalid_category` → `give_invalid_category`).

| Key | Default Text |
|---|---|
| `reload` | `%prefix% Reloaded!` |
| `raid_stopped` | `%prefix% You've stopped the raid against %boss_name%!` |
| `give_invalid_category` | `%prefix% Category %category% does not exist!` |
| `give_invalid_boss` | `%prefix% Boss %boss% does not exist!` |
| `give_invalid_pokeball` | `%prefix% Pokeball %pokeball% does not exist!` |
| `give_failed_to_give` | `%prefix% Failed to give the item!` |
| `give_received_item` | `%prefix% You received %amount% raid %item%!` |
| `give_feedback` | `%prefix% Successfully gave %target% %amount% raid %item%` |
| `checkbanned_no_banned_pokemon` | `%prefix% There are no banned pokemon!` |
| `checkbanned_no_banned_moves` | `%prefix% There are no banned moves!` |
| `checkbanned_no_banned_abilities` | `%prefix% There are no banned abilities!` |
| `checkbanned_no_banned_held_items` | `%prefix% There are no banned held items!` |
| `checkbanned_no_banned_bag_items` | `%prefix% There are no banned bag items!` |

## Feedback — `feedback`

| Key | Default Text |
|---|---|
| `joined_raid` | `%prefix% You've successfully joined the %boss_name% raid!` |
| `no_active_raids` | `%prefix% There are no active raids!` |
| `no_queued_raids` | `%prefix% There are no queued raids!` |
| `used_voucher` | `%prefix% You've successfully started a raid for %boss_name%!` |
| `queue_item_cancelled` | `%prefix% You've cancelled the queue for %boss_name%!` |
| `added_to_queue` | `%prefix% %boss_name% has been added to the queue!` |

### Feedback → Warnings — `feedback.warnings`

> [!NOTE]
> Nested under a new `warnings` object. Entries marked *(new)* didn't exist before this update.

| Key | Default Text |
|---|---|
| `no_pass` | `%prefix% This raid requires a pass to join!` |
| `already_in_raid` | `%prefix% You're already participating in a raid!` |
| `no_pass_needed` | `%prefix% This raid does not require a pass!` |
| `not_joinable` | `%prefix% This raid is no longer joinable!` |
| `not_enough_pokemon` | `%prefix% You need at least %raid_min_party_size% pokemon to join this raid!` |
| `too_many_pokemon` *(new)* | `%prefix% You can only have up to %raid_max_party_size% pokemon in this raid!` |
| `max_players` | `%prefix% This raid is full!` |
| `minimum_level` | `%prefix% Your pokemon must be above level %raid_min_level%!` |
| `maximum_level` | `%prefix% Your pokemon must be below level %raid_max_level%!` |
| `banned_pokemon` | `%prefix% %banned% is banned from raids!` |
| `banned_move` | `%prefix% %banned% is banned from raids!` |
| `banned_ability` | `%prefix% %banned% is banned from raids!` |
| `banned_held_item` | `%prefix% %banned% is banned from raids!` |
| `banned_bag_item` | `%prefix% %banned% is banned from raids!` |
| `cooldown` | `%prefix% You're on cooldown!` |
| `battle_during_raid` | `%prefix% You can't battle wild pokemon during a raid!` |
| `not_your_encounter` | `%prefix% This isn't your catch encounter!` |
| `not_your_raid_pokeball` | `%prefix% That isn't your raid pokeball!` |
| `raid_pokeball_outside_raid` | `%prefix% You can't use raid pokeballs outside of a raid!` |
| `not_catch_phase` | `%prefix% You can only use this during the catch phase!` |
| `normal_pokeball` | `%prefix% You can only use raid pokeballs in a raid!` |
| `no_bosses_available` *(new)* | `%prefix% There are no bosses available!` |
| `boss_doesnt_exist` *(new)* | `%prefix% This boss doesn't exist!` |
| `category_doesnt_exist` *(new)* | `%prefix% This category doesn't exist!` |

## Leaderboard — `leaderboard`

| Key | Default Text |
|---|---|
| `header` | `------- Raid Results -------` |
| `placement` | ` - [%place%%ordinal%] %player% : %damage% damage` |
| `individual` | `You placed %place%%ordinal% with %damage% damage!` |

`placement` formats each row of the leaderboard listing; `individual` is the personal placement message sent to a player after a raid ends.

## Placeholders

Placeholder syntax has changed — always use the current flat style (e.g. `%boss_name%`, `%raid_min_level%`, `%place%`, `%ordinal%`, `%player%`, `%damage%`, `%category%`, `%boss%`, `%pokeball%`, `%amount%`, `%item%`, `%target%`), never the old dotted style (`%boss.name%`, `%raid.player%`). See [Placeholders](Placeholders) for the full reference of built-in and PlaceholderAPI placeholders.

## See Also
- [Events](Events) — old fixed raid-phase text (raid started, boss defeated, catch phase, out of time, etc.) now lives per-event here.
- [Config.json → Discord Webhook](Config.json#discord-webhook--discord_webhook) — Discord webhook connection settings, moved out of this file.
