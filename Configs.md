# Config.json
## Default File
```json
{
  "debug": false,
  "timezone": "est",
  "raid_settings": {
    "raid_radius": 30,
    "raid_pushback_radius": 5,
    "bosses_glow": false,
    "do_health_scaling": true,
    "health_increase_per_player": 100,
    "heal_party_on_challenge": false,
    "use_queue_system": false,
    "setup_phase_time": 30,
    "fight_phase_time": 600,
    "pre_catch_phase_time": 30,
    "catch_phase_time": 180,
    "banned_section": {
      "banned_pokemon": [
        "weedle",
        "caterpie"
      ],
      "banned_moves": [
        "tackle",
        "bite"
      ],
      "banned_abilities": [
        "wonderguard",
        "healer"
      ],
      "banned_held_items": [
        "cobblemon:leftovers"
      ],
      "banned_bag_items": [
        "cobblemon:revive"
      ]
    },
    "items": {
      "voucher_item": "minecraft:feather",
      "voucher_item_data": {},
      "pass_item": "minecraft:paper",
      "pass_item_data": {},
      "use_raid_pokeballs": true,
      "raid_pokeballs": {
        "premier": {
          "pokeball": "cobblemon:premier_ball",
          "data": {}
        },
        "ultra": {
          "pokeball": "cobblemon:ultra_ball",
          "data": {}
        }
      }
    }
  }
}
```

## Config Sections
- "debug": `boolean`  
`Displays additional debug information in the console.`
- "timezone": `string`  
`Sets the timezone that the mod will reference for scheduled raids.`

**Raid Settings**
- "raid_radius": `integer`  
`The outer pushback radius for raids.`
- "raid_pushback_radius": `integer`  
`The pushback area around the boss.`
- "bosses_glow": `boolean`  
`Applies the glowing effect to bosses. (Sometimes doesn't apply for all players)`
- "do_health_scaling": `boolean`  
`Increase boss health by set amount per player in the raid past 1.`
- "health_increase_per_player": `integer`  
`The amount to increase the boss's health by per player participating in the raid. Only applies if this feature is enabled.`
- "heal_party_on_challenge": `boolean`  
`Toggle healing the player's party when they challenge the boss.`
- "use_queue_system": `boolean`  
`Toggle using the queue system instead of letting multiple raids happen at the same time.`
- "setup_phase_time": `integer`  
`Time for the setup phase in seconds.`
- "fight_phase_time": `integer`  
`Time for the fight phase in seconds.`
- "pre_catch_phase_time": `integer`  
`Time for the catch phase warning in seconds.`
- "catch_phase_time": `integer`  
`Time allocated to catching the boss in seconds.`

**Banned Section**
- "banned_pokemon": `list of strings`  
`List of pokemon that players can't use in a raid.`
- "banned_moves": `list of strings`  
`List of moves that player's pokemon can't have in a raid.`
- "banned_abilities": `list of strings`  
`List of abilities that a player's Pokemon can't have in a raid.`
- "banned_held_items": `list of strings`  
`List of items that a player's Pokemon can't be holding in a raid.`
- "banned_bag_items": `list of strings`  
`List of items that can't be in a player's inventory (or right clicked, primarily) in a raid.`

**Items**
- "voucher_item": `string`  
`Item used for vouchers.`
- "voucher_item_data": `json element`  
`Data components to apply to the voucher item.`
- "pass_item": `string`  
`Item used for passes.`
- "pass_item_data": `json element`  
`Data components to apply to the pass item.`
- "use_raid_pokeballs": `boolean`  
`Whether to use raid pokeballs in a raid or allow normal pokeballs.`  
- "raid_pokeballs": `json object`  
  - "your_raid_ball_id": `json object`
    - "pokeball": `string`  
    `Pokeball item.`
    - "data": `json element`  
    `Data components to apply to the Pokeball.`

# Messages.json
## Default File
```json
{
  "prefix": "<dark_gray>[</dark_gray><color:#ffbf00>RAID<dark_gray>]</dark_gray>",
  "raid_start_command": "",
  "messages": {
    "start_pre_phase": "%prefix% A raid is starting against %boss.form% %boss.species%!",
    "start_fight_phase": "%prefix% Time to fight %boss.form% %boss.species% (%boss.maxhp% HP)!",
    "boss_defeated": "%prefix% %boss.form% %boss.species% has been defeated in %raid.defeat_time%!",
    "catch_phase_warning": "%prefix% Prepare to catch %boss.form% %boss.species%",
    "start_catch_phase": "%prefix% Time to catch %boss.form% %boss.species%!",
    "catch_phase_end": "%prefix% Catch phase completed!",
    "raid_end": "%prefix% The %boss.form% %boss.species% raid has finished.",
    "out_of_time": "%prefix% %boss.form% %boss.species% was not defeated in time!",
    "not_enough_players": "%prefix% There wasn't enough players to start the raid!",
    "player_damage_report": "%prefix% %raid.player% did %raid.player.damage% to the boss!",
    "no_active_raids": "%prefix% There are no active raids!",
    "no_queued_raids": "%prefix% There are no queued raids!",
    "no_available_locations": "%prefix% Failed to start raid. All possible locations are busy.",
    "warning_banned_pokemon": "%prefix% %banned.pokemon% is banned from raids!",
    "warning_banned_move": "%prefix% %banned.move% is banned from raids!",
    "warning_banned_ability": "%prefix% %banned.ability% is banned from raids!",
    "warning_banned_held_item": "%prefix% %banned.held_item% is banned from raids!",
    "warning_banned_bag_item": "%prefix% %banned.bag_item% is banned from raids!",
    "warning_max_players": "%prefix% This raid is full!",
    "warning_cooldown": "%prefix% You're on cooldown!",
    "warning_battle_during_raid": "%prefix% You can't battle wild pokemon during a raid!",
    "warning_not_your_encounter": "%prefix% This isn't your catch encounter!",
    "warning_no_pokemon": "%prefix% You can't enter a raid with no pokemon!",
    "warning_not_your_raid_pokeball": "%prefix% That isn't your raid pokeball!",
    "warning_raid_pokeball_outside_raid": "%prefix% You can't use raid pokeballs outside of a raid!",
    "warning_not_catch_phase": "%prefix% You can only use this during the catch phase!",
    "warning_deny_normal_pokeball": "%prefix% You can only use raid pokeballs in a raid!",
    "joined_raid": "%prefix% You've successfully joined the %boss.form% %boss.species% raid!",
    "warning_no_pass": "%prefix% This raid requires a pass to join!",
    "warning_already_joined_raid": "%prefix% You've already joined a raid!",
    "warning_no_pass_needed": "%prefix% You don't need a pass for this raid!",
    "warning_not_joinable": "%prefix% This raid is not joinable!",
    "used_voucher": "%prefix% You've successfully started a raid for %boss.form% %boss.species%!",
    "reload_command": "%prefix% Reloaded!",
    "raid_stopped": "%prefix% You've stopped the raid against %boss.form% %boss.species%!",
    "queue_item_cancelled": "%prefix% You've cancelled the queue for %boss.form% %boss.species%!",
    "added_to_queue": "%prefix% %boss.form% %boss.species% has been added to the queue!",
    "raid_list_gui_title": "Active Raids",
    "raid_queue_gui_title": "Queued Raids",
    "contraband_gui_title": "Raid Contraband",
    "leaderboard_message_header": "------- Raid Results -------",
    "leaderboard_message_item": " - [%raid.player.place%] %raid.player% : %raid.player.damage% damage"
  }
}
```