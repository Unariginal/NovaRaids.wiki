## Default File
```json
{
  "debug": false,
  "timezone": "est",
  "raid_settings": {
    "raid_radius": 30,
    "raid_pushback_radius": 5,
    "bosses_glow": false,
    "heal_party_on_challenge": false,
    "use_queue_system": false,
    "run_raids_with_no_players": false,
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
      "use_raid_vouchers": true,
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
- "heal_party_on_challenge": `boolean`  
`Toggle healing the player's party when they challenge the boss.`
- "use_queue_system": `boolean`  
`Toggle using the queue system instead of letting multiple raids happen at the same time.`
- "run_raids_with_no_players": `boolean`  
`Toggles if raids will start at set times/randomly when no players are online.`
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
`List of Pokémon that players can't use in a raid.`
- "banned_moves": `list of strings`  
`List of moves that player's Pokémon can't have in a raid.`
- "banned_abilities": `list of strings`  
`List of abilities that a player's Pokémon can't have in a raid.`
- "banned_held_items": `list of strings`  
`List of items that a player's Pokémon can't be holding in a raid.`
- "banned_bag_items": `list of strings`  
`List of items that can't be in a player's inventory (or right-clicked, primarily) in a raid.`

**Items**
- "use_raid_vouchers": `boolean`  
`Toggles the functionality of raid vouchers.`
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