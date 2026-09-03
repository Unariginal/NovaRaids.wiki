# Placeholders

The full reference of every placeholder NovaRaids resolves in messages, GUI item names/lore, bossbars, events, and Discord embeds. Located throughout the mod's config files — this page exists so you don't have to hunt through each one individually.

> [!TIP]
> There are two ways to use a NovaRaids placeholder:
> - **Internal flat form** — `%boss_name%`, `%raid_health%`, etc. Works everywhere NovaRaids itself parses text: messages, GUI item names/lore, bossbars, [Events](Events), Discord embed content. No extra setup required.
> - **PlaceholderAPI form** — `%novaraids:boss_name%` (the same ID, prefixed with `novaraids:`). Works anywhere [PlaceholderAPI](https://modrinth.com/mod/placeholder-api) placeholders are supported by *another* plugin/mod (holograms, scoreboards, chat plugins, etc.), and additionally inside NovaRaids's own text **only if** [Config.json](Config.json)'s `use_placeholder_api` is `true` and PlaceholderAPI is installed. Requires the PlaceholderAPI mod to be present regardless.
>
> Every placeholder below is registered under both forms unless noted otherwise. A small number of placeholders (Category, Leaderboard, and a couple of GUI-local ones on other pages) are simple text substitutions done outside this registry and only exist in the internal flat form — see the notes on each section.

## Optional Raid-Slot Argument

Several groups below (Active Raid, Boss) resolve against "the current raid." Outside of a context where a specific raid is already bound (an active raid's own messages/events/bossbar), you can pick which concurrently-running raid to read from by passing a 1-indexed slot number as the first argument, e.g. `%raid_health 2%` reads the 2nd active raid. If omitted, it defaults to the 1st active raid. If no raid exists at that slot, the placeholder resolves to a short fallback string (e.g. `No Active Raid`) instead of blank.

## General / Server

| Placeholder | Description |
|---|---|
| `%prefix%` / `%novaraids_prefix%` | The `prefix` value from [Messages.json](Messages.json). Both IDs resolve to the same thing. |

## Active Raid

Resolve against a currently-running raid — see [Optional Raid-Slot Argument](#optional-raid-slot-argument) above for picking which one outside a bound context.

| Placeholder | Description |
|---|---|
| `%raid_id%` | The raid's 1-indexed slot number, used in commands like `/raid join`. |
| `%raid_uuid%` | The raid's unique ID. |
| `%raid_category%` | Category display name. |
| `%raid_category_id%` | Category ID. |
| `%raid_location%` | Location display name. |
| `%raid_location_id%` | Location ID. |
| `%raid_phase%` | Current raid phase name. |
| `%raid_phase_timer%` | Time remaining in the current phase (`h m s` format). |
| `%raid_timer%` | Time elapsed since the raid started (`h m s` format). |
| `%raid_health%` | The boss's current HP. |
| `%raid_maximum_health%` / `%raid_max_health%` | The boss's maximum HP for this raid. |
| `%raid_total_damage%` | Total damage dealt to the boss so far (`max_health - health`). |
| `%raid_player_count%` | Number of players currently participating. |
| `%raid_minimum_players%` / `%raid_min_players%` | Minimum players required to start the fight phase. |
| `%raid_maximum_players%` / `%raid_max_players%` | Maximum players allowed to join (`∞` if unlimited). |
| `%raid_minimum_level%` / `%raid_min_level%` | Minimum Pokémon level allowed to join. |
| `%raid_maximum_level%` / `%raid_max_level%` | Maximum Pokémon level allowed to join. |
| `%raid_minimum_party_size%` / `%raid_min_party_size%` | Minimum party size required to join. |
| `%raid_maximum_party_size%` / `%raid_max_party_size%` | Maximum party size allowed to join. |
| `%raid_join_method%` | `"A Raid Pass"` or `"/raid list"`, depending on whether the raid requires a pass. |
| `%raid_modifier%` | Active [Category Modifier](Category_Modifier.json) name, or an empty string if none rolled. |
| `%raid_modifier_id%` | Active Category Modifier ID, or an empty string if none rolled. |
| `%raid_defeated_time%` | Time taken to defeat the boss (`h m s`). Only valid once the boss has actually been defeated. |
| `%raid_completion_time%` | Time taken to complete the whole raid, setup to win/loss (`h m s`). Only valid once the raid has fully ended. |

## Boss

Resolve against a boss's rolled Pokémon. **Every placeholder in this group shares the same source-selection rule:**

> [!NOTE]
> If an active raid is bound (directly, or resolved via the [raid-slot argument](#optional-raid-slot-argument)) **and** the context doesn't explicitly force config-only mode, the value comes from the boss's *live raid entity* — its actual rolled ability, nature, gender, moveset, etc. for that specific raid. If there's no active raid to read from, it falls back to the boss's [Your_Boss.json](Your_Boss.json) config instead. For fields that are a straight config value (name, ID, level, scale, shiny, species, tera type, held item, friendship, Gmax factor, Dynamax level, form, moves), the fallback reads that value directly. For `boss_ability`, `boss_gender`, and `boss_nature` specifically, the fallback **rolls** a random pick from that boss's weighted ability/gender/nature list in config (since a raid that hasn't started yet hasn't rolled one). One context — item names/lore for `/raid give pokeball|pass|voucher` — always forces config-only mode, ignoring any active raid entirely, since a given item isn't tied to a specific running raid.

| Placeholder | Description |
|---|---|
| `%boss_name%` | Boss's display name. |
| `%boss_id%` | Boss's config ID. |
| `%boss_species%` | Boss's species name. |
| `%boss_level%` | Boss's level. |
| `%boss_form%` | Boss's form/feature name. |
| `%boss_ability%` | Boss's ability display name. |
| `%boss_nature%` | Boss's nature display name. |
| `%boss_gender%` | Boss's gender. |
| `%boss_shiny%` | Whether the boss is shiny (`true`/`false`). |
| `%boss_tera_type%` | Boss's Tera type. |
| `%boss_gmax_factor%` | Whether the boss's Gigantamax factor is enabled (`true`/`false`). |
| `%boss_dynamax_level%` / `%boss_dmax_level%` | Boss's Dynamax level. |
| `%boss_scale%` | Boss's scale. |
| `%boss_held_item%` | Boss's held item name. |
| `%boss_friendship%` | Boss's friendship value. |
| `%boss_moves <slot>%` | Boss's move in the given move slot (`0`-indexed). |
| `%boss_evs <stat>%` | Boss's EV in the given stat (Showdown stat ID, e.g. `hp`, `atk`, `spa`). |
| `%boss_ivs <stat>%` | Boss's IV in the given stat (same stat-key format as `boss_evs`). |

> [!NOTE]
> When a raid slot must also be specified (i.e. no raid is already bound), `boss_evs`/`boss_ivs`/`boss_moves` take the raid slot *first*: `%boss_evs 2 atk%`, `%boss_moves 2 0%`. Where a raid is already bound to the context, only the stat/slot argument is needed: `%boss_evs atk%`.

## Category

A small, older set of substitutions available whenever a category is in scope (directly, or derived from an active raid/boss). These predate the flat-ID placeholder system above and keep their original dotted-suffix style — they still work, but aren't part of the PlaceholderAPI-registered set (internal flat form only).

| Placeholder | Description |
|---|---|
| `%category%` | Category display name. |
| `%category.id%` | Category ID. |
| `%category.pass_required%` | Whether the category requires a raid pass (`true`/`false`). |
| `%category.min_players%` | Category's minimum player count. |
| `%category.max_players%` | Category's maximum player count. |

## Category Modifier

Resolve against a raid's active [Category Modifier](Category_Modifier.json), if one rolled.

| Placeholder | Description |
|---|---|
| `%modifier_id%` | Modifier's ID. |
| `%modifier_name%` | Modifier's display name. |
| `%modifier_weight%` | Modifier's raw selection weight. |
| `%modifier_chance%` | Percentage chance of this modifier being picked among all of its category's modifiers (e.g. `12.34%`). |
| `%modifier_level_offset%` | Offset applied to the boss's level. |
| `%modifier_scale_offset%` | Offset applied to the boss's scale. |
| `%modifier_health_offset%` | Offset applied to the boss's base health. |
| `%modifier_health_increase_offset%` | Offset applied to the boss's per-player health increase. |
| `%modifier_dynamax_level_offset%` / `%modifier_dmax_level_offset%` | Offset applied to the boss's Dynamax level. |
| `%modifier_shiny_override%` | Shiny override applied by this modifier. |
| `%modifier_skill_level_offset%` | Offset applied to the boss's AI skill level. |
| `%modifier_maximum_level_offset%` / `%modifier_max_level_offset%` | Offset applied to the raid's maximum allowed party level. |
| `%modifier_minimum_level_offset%` / `%modifier_min_level_offset%` | Offset applied to the raid's minimum allowed party level. |
| `%modifier_maximum_party_size_offset%` / `%modifier_max_party_size_offset%` | Offset applied to the raid's maximum allowed party size. |
| `%modifier_minimum_party_size_offset%` / `%modifier_min_party_size_offset%` | Offset applied to the raid's minimum allowed party size. |
| `%modifier_catch_level_offset%` | Offset applied to the catch encounter's level. |
| `%modifier_evs <stat>%` | Offset applied to the boss's EV in the given stat. |
| `%modifier_ivs <stat>%` | Offset applied to the boss's IV in the given stat. |

## Raid History

Resolve against a saved [Raid_History.json](Raid_History.json) record (`/raid history <category>`) rather than a live raid — a frozen snapshot of how that raid ended, not something that changes afterward. There are 39 History placeholders in total, listed in full below.

### Boss History Information

| Placeholder | Description |
|---|---|
| `%history_boss_id%` | Boss's config ID at the time. |
| `%history_boss_name%` | Boss's display name. |
| `%history_boss_species%` | Boss's species name. |
| `%history_boss_level%` | Boss's level. |
| `%history_boss_form%` | Boss's form/feature name. |
| `%history_boss_ability%` | Boss's ability. |
| `%history_boss_nature%` | Boss's nature. |
| `%history_boss_gender%` | Boss's gender. |
| `%history_boss_shiny%` | Whether the boss was shiny (`true`/`false`). |
| `%history_boss_gimmick%` | Boss's gimmick (`tera`/`mega`/`dynamax`), if any. |
| `%history_boss_tera_type%` | Boss's Tera type. |
| `%history_boss_gmax_factor%` | Whether the boss's Gigantamax factor was enabled. |
| `%history_boss_dynamax_level%` / `%history_boss_dmax_level%` | Boss's Dynamax level. |
| `%history_boss_scale%` | Boss's scale. |
| `%history_boss_held_item%` | Boss's held item. |
| `%history_boss_friendship%` | Boss's friendship value. |
| `%history_boss_evs <stat>%` | Boss's EV in the given stat (Showdown stat ID). |
| `%history_boss_ivs <stat>%` | Boss's IV in the given stat (Showdown stat ID). |

### Raid General History

| Placeholder | Description |
|---|---|
| `%history_uuid%` | The raid's unique ID. |
| `%history_status%` | Outcome of the raid (e.g. won, lost, expired). |
| `%history_category%` | Category display name. |
| `%history_category_id%` | Category ID. |
| `%history_location%` | Location display name. |
| `%history_location_id%` | Location ID. |
| `%history_modifier%` | Category Modifier name that was active, or an empty string. |
| `%history_modifier_id%` | Category Modifier ID that was active, or an empty string. |
| `%history_health%` | Boss's maximum health for that raid. |
| `%history_player_count%` | Number of players who took part (excludes those who left early). |
| `%history_minimum_players%` / `%history_min_players%` | Minimum players that were required. |
| `%history_maximum_players%` / `%history_max_players%` | Maximum players that were allowed. |
| `%history_skill_level%` | AI skill level the boss battled with. |
| `%history_duration%` | Total time the raid took, start to end (`h m s`). |
| `%history_fight_duration%` | Total time the fight phase took (`h m s`). |
| `%history_start_time%` | Real-world timestamp the raid started. |
| `%history_end_time%` | Real-world timestamp the raid ended. |
| `%history_start_ticks%` | World time (ticks) the raid started. |
| `%history_end_ticks%` | World time (ticks) the raid ended. |
| `%history_fight_start_ticks%` | World time (ticks) the fight phase started. |
| `%history_fight_end_ticks%` | World time (ticks) the fight phase ended. |

## Leaderboard

A small set of placeholders only available in the two [Messages.json](Messages.json) `leaderboard` entries (`placement`, `individual`) and in an [Events](Events) Discord webhook's `leaderboard_field_layout`. These are plain text substitutions generated per leaderboard row/player, not part of the PlaceholderAPI-registered set.

| Placeholder | Description |
|---|---|
| `%place%` | The player's numeric rank (`1`, `2`, `3`, ...). |
| `%ordinal%` | The ordinal suffix for `%place%` (`st`, `nd`, `rd`, `th`). |
| `%player%` | The player's name. |
| `%damage%` | Total damage that player dealt to the boss. |

> [!NOTE]
> `%player%` is also available on its own (without `%place%`/`%ordinal%`/`%damage%`) in most other player-targeted text via the regular `ParseContext` — e.g. `player_commands` in [Events](Events). `%damage%` is additionally available on its own in `boss_damaged` events.

## See Also
- [Events](Events) — messages, titles, commands, and Discord embeds that consume these placeholders per raid phase.
- [Messages.json](Messages.json) — command feedback and leaderboard text formats.
- [Config.json](Config.json) — `use_placeholder_api`, required to resolve `%novaraids:...%` placeholders inside NovaRaids's own text.
- [Category_Modifier.json](Category_Modifier.json) — how a raid ends up with a Category Modifier active.
- [Raid_History.json](Raid_History.json) — the saved-record GUI that uses the Raid History group.
- [Bossbars.json](Bossbars.json) — bossbar text, which supports the same Active Raid/Boss placeholders as messages.
