## Default File
```json
{
  "common": {
    "require_pass": false,
    "player_count": {
      "min": 1,
      "max": -1
    },
    "random_wait_time": {
      "min": 3600,
      "max": 7200
    },
    "set_times": [
      "09:45:00",
      "12:00:00",
      "16:00:00",
      "21:15:00"
    ],
    "rewards": [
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
      },
      {
        "places": [
          {
            "place": "1",
            "allow_other_rewards": false
          },
          {
            "place": "2",
            "allow_other_rewards": false
          },
          {
            "place": "3",
            "allow_other_rewards": true
          }
        ],
        "reward_pools": [
          "pool_example_1"
        ]
      },
      {
        "places": [
          {
            "place": "participating",
            "allow_other_rewards": false
          }
        ],
        "reward_pools": [
          "pool_example_1",
          "pool_example_2"
        ]
      },
      {
        "places": [
          {
            "place": "25%",
            "allow_other_rewards": false
          }
        ],
        "reward_pools": [
          "pool_example_2"
        ]
      }
    ]
  },
  "uncommon": {
    "require_pass": true,
    "player_count": {
      "min": 3,
      "max": 20
    },
    "random_wait_time": {
      "min": 3600,
      "max": 7200
    },
    "set_times": [],
    "rewards": []
  },
  "rare": {
    "require_pass": true,
    "player_count": {
      "min": 5,
      "max": -1
    },
    "random_wait_time": {
      "min": -1,
      "max": -1
    },
    "set_times": [
      "09:45:00",
      "12:00:00",
      "16:00:00",
      "21:15:00"
    ],
    "rewards": []
  },
  "legendary": {
    "require_pass": true,
    "player_count": {
      "min": 10,
      "max": 25
    },
    "random_wait_time": {
      "min": 3600,
      "max": 7200
    },
    "set_times": [],
    "rewards": []
  }
}
```

## Config Sections
- "your_category": `json object`
  - "require_pass": `boolean`  
`Does this raids in this category require a raid pass to enter?`
  - "player_count": `json object`
    - "min": `integer`
    - "max": `integer` *(set to -1 for unlimited players)*
  - "random_wait_time": `json object`  
`The amount of time to wait in between a random raid happening. Set both to -1 to disable this feature.`
    - "min": `integer`
    - "max": `integer`
  - "set_times": `list of strings`  
`List of times that a raid from this category will start naturally. Time is formatted HH:MM:SS, and is based on the timezone set in config.json.`
  - "rewards": `list of json objects`
    - "places": `list of json objects`
      - "place": `string`  
`The place that will receive this reward. Either a specific number, a top percentage of players, or all participating players.`
      - "allow_other_rewards": `boolean`  
`Rewards are dished out from top to bottom. If a player receives a reward with this set to false, they will not receive any other rewards placed after that one.`
    - "reward_pools": `list of strings`  
`List of reward pools for this reward to give out.`