### Default File
```json
{
  "pokemon_details": {
    "species": "eevee",
    "level": 50,
    "form": "normal",
    "features": "",
    "ability": [
      {
        "ability": "adaptability",
        "weight": 1.0
      },
      {
        "ability": "runaway",
        "weight": 1.0
      },
      {
        "ability": "anticipation",
        "weight": 1.0
      }
    ],
    "nature": [
      {
        "nature": "jolly",
        "weight": 1.0
      },
      {
        "nature": "calm",
        "weight": 1.0
      },
      {
        "nature": "brave",
        "weight": 1.0
      }
    ],
    "gender": [
      {
        "gender": "female",
        "weight": 12.5
      },
      {
        "gender": "male",
        "weight": 87.5
      }
    ],
    "shiny": false,
    "scale": 1.0,
    "held_item": "cobblemon:leftovers",
    "held_item_data": {},
    "moves": [
      "bite",
      "tackle",
      "endure",
      "doubleedge"
    ],
    "ivs": {
      "hp": 0,
      "atk": 0,
      "def": 0,
      "sp_atk": 0,
      "sp_def": 0,
      "spd": 0
    },
    "evs": {
      "hp": 0,
      "atk": 0,
      "def": 0,
      "sp_atk": 0,
      "sp_def": 0,
      "spd": 0
    }
  },
  "boss_details": {
    "display_form": "",
    "base_health": 1000,
    "health_increase_per_player": 100,
    "category": "common",
    "random_weight": 10.0,
    "body_direction": 0.0,
    "do_catch_phase": true,
    "locations": [
      {
        "location": "center_location",
        "weight": 50.0
      },
      {
        "location": "left_location",
        "weight": 50.0
      }
    ],
    "rewards_override": [
      {
        "places": [
          {
            "place": "1",
            "allow_other_rewards": false
          }
        ],
        "reward_pools": [
          "pool_example_2"
        ]
      }
    ]
  },
  "catch_settings": {
    "form_override": "",
    "features_override": "",
    "keep_scale": false,
    "keep_held_item": false,
    "randomize_ivs": true,
    "min_perfect_ivs": 0,
    "keep_evs": false,
    "randomize_gender": true,
    "randomize_nature": true,
    "randomize_ability": true,
    "reset_moves": true,
    "level_override": 1,
    "shiny_chance": 8192
  }
}
```

## Config Sections  
**Pokemon Details**  
- "species": `string`  
`The species of the boss. Same format as /pokegive`
- "level": `integer`  
`The level of the boss. Can be over 100.`
- "form": `string`  
`Sets the Form ID of the boss, doesn't physically change the form.`
- "features": `string`  
`Sets the Features of the boss. This is what changes the form of the pokemon. Formatted the same as in /pokegive, after the species argument.`
- "ability": `list of json objects`  
  - "ability": `string`  
`The possible ability.`
  - "weight": `double`  
`The weight of this ability when being selected.`
- "nature": `list of json objects`  
  - "nature": `string`  
`The possible nature.`
  - "weight": `double`  
`The weight of this nature when being selected.`
- "gender": `list of json objects`  
  - "gender": `string`  
`The possible gender.`
  - "weight": `double`  
`The weight of this gender when being selected.`
- "shiny": `boolean`  
`Is the boss shiny?`
- "scale": `double`  
`The scale of the boss.`
- "held_item": `string`  
`The held item of the boss.`
- "held_item_data": `json element`  
`The data components to be applied to the held item.`
- "moves": `list of strings`  
`The move set of the boss. Always put at most 4 moves here, and at least 1.`
- "ivs": `json object`
  - "hp": `integer`
  - "atk": `integer`
  - "def": `integer`
  - "sp_atk": `integer`
  - "sp_def": `integer`
  - "spd": `integer`
- "evs": `json object`
  - "hp": `integer`
  - "atk": `integer`
  - "def": `integer`
  - "sp_atk": `integer`
  - "sp_def": `integer`
  - "spd": `integer`

*Boss Details*