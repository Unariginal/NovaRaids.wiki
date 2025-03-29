**Please ensure that for EVERY CATEGORY you create, there is ONE bossbar for each phase associated with it.**  
_Either add the category name to the existing bar's "categories" list, or make new bossbars for each category. Either this, or ensure all bosses have a boss bar associated with them if you prefer that method._

## Default File
```json
{
  "setup_phase": {
    "phase": "setup",
    "use_overlay": true,
    "overlay_text": "<gold>Raid starts in %raid.phase_timer%",
    "bar_color": "blue",
    "bar_style": "progress",
    "bar_text": "<blue>Prepare for battle against %boss.form% %boss.species%!",
    "bosses": [],
    "categories": [
      "common"
    ]
  },
  "fight_phase": {
    "phase": "fight",
    "use_overlay": true,
    "overlay_text": "<red>Raid ends in %raid.phase_timer% <dark_gray>| <red>HP %boss.currenthp%/%boss.maxhp%",
    "bar_color": "red",
    "bar_style": "notched_20",
    "bar_text": "<red>Boss %boss.form% %boss.species%",
    "bosses": [],
    "categories": [
      "common"
    ]
  },
  "pre_catch_phase": {
    "phase": "pre_catch",
    "use_overlay": true,
    "overlay_text": "<red>Catching event starts in %raid.phase_timer%",
    "bar_color": "red",
    "bar_style": "progress",
    "bar_text": "<red>Catching event starts soon, get to a safe place!",
    "bosses": [],
    "categories": [
      "common"
    ]
  },
  "catch_phase": {
    "phase": "catch",
    "use_overlay": true,
    "overlay_text": "<yellow>Catching event ends in %raid.phase_timer%",
    "bar_color": "yellow",
    "bar_style": "progress",
    "bar_text": "<yellow>Time to catch %boss.form% %boss.species%",
    "bosses": [],
    "categories": [
      "common"
    ]
  }
}
```

## Config Sections
- "boss_bar_identifier": `json object`
  - "phase": `string`  
`The phase this boss bar will apply to. Can be "setup", "fight", "pre_catch", or "catch".`
  - "use_overlay": `boolean`  
`Toggle the action bar (text above the player's hotbar).`
  - "overlay_text": `string`  
`The text to show above the player's hotbar during this phase.`
  - "bar_color": `string`  
`The color of the bossbar, only default Minecraft colors are available.`
  - "bar_style": `string`  
`The style of the boss bar.` [Listed here](https://minecraft.wiki/w/Bossbar)
  - "bar_text": `string`  
`The text to show on the boss bar.`
  - "bosses": `list of strings`  
`List of bosses to apply this boss bar to.`
  - "categories": `list of strings`  
`List of categories to apply this boss bar to.`