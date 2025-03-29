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
    "minimum_level": 25,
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

**Boss Details**  
- "display_form": `string`  
`This is what will display where %boss.form% is present in messages.json.`
- "base_health": `integer`  
`The base health of the boss before per player health increase begins.`
- "health_increase_per_player": `integer`  
`How much health the boss should gain for each player that joins the raid.`
- "category": `string`  
`The category of this boss. Of the categories set in categories.json.`
- "random_weight": `double`  
`The weight of this boss being selected during natural raids. (random/set time raids).`
- "body_direction": `double`  
`The direction for the boss to face when spawning in. From 0 to 360.`
- "minimum_level": `integer`  
`The minimum level of player's pokemon needed in order to enter this raid.`
- "do_catch_phase": `boolean`  
`Should this boss have a catch phase?`
- "locations": "list of json objects"  
  - "location": `string`  
`A possible location for this boss to spawn at. Referring to locations.json.`
  - "weight": `double`  
`The weight of this location being selected.`
- "rewards_override": `list of json objects`  
`Follows the same format as rewards in categories.json.`

**Catch Settings**  
- "form_override": `string`  
`The form of the catch encounter. Same as boss if empty.`
- "features_override": `string`  
`The features of the catch encounter. Same as boss if empty.`
- "keep_scale": `boolean`  
`Should the catch encounter keep the scale of the boss?`
- "keep_held_item": `boolean`  
`Should the catch encounter keep the held item of the boss?`
- "randomize_ivs": `boolean`  
`Should it randomize the ivs of the boss or keep them the same?`
- "min_perfect_ivs": `integer`  
`If the ivs are randomized, how many should be perfect (31)? Input 0 through 6.`
- "keep_evs": `boolean`  
`Should it keep the evs from the boss or reset them back to 0?`
- "randomize_gender": `boolean`  
`Toggle randomizing the gender of the possible genders for this pokemon.`
- "randomize_nature": `boolean`  
`Toggle randomizing the nature.`
- "randomize_ability": `boolean`  
`Toggle randomizing the ability of the possible abilities for this pokemon.`
- "reset_moves": `boolean`  
`Toggle resetting the moves to the default move set of this pokemon. Can be used to ensure players don't get illegal moves on this pokemon.`
- "level_override": `integer`  
`The level of the catch phase pokemon.`
- "shiny_chance": `integer`  
`The chance for this pokemon to be shiny. 1/shiny_chance.`