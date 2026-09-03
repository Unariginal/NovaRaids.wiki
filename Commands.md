# Commands

Every command NovaRaids adds, grouped by who they're for. All commands live under the `/raid` root.

## Player Commands

### Raid Management

| Command | Permission | Description |
|---|---|---|
| `/raid` | — | Displays information about the mod. |
| `/raid list` | `novaraids.list` | Opens a GUI that displays all active raids and relevant information, including the raid ID. Players can use this menu to join raids that don't require a raid pass. |
| `/raid join <id>` | `novaraids.join` | Intended for admin use, but no harm in letting players use this command. Joins a raid exactly like `/raid list` would let you join. |
| `/raid leave` | `novaraids.leave` | Leave any raids you're participating in. |
| `/raid queue` | `novaraids.queue` | If raid queuing is enabled, opens a GUI that shows all queued raids. |
| `/raid checkbanned global`<br>`/raid checkbanned category <category>`<br>`/raid checkbanned boss <boss>` | `novaraids.checkbanned` | Opens a GUI that displays which items/Pokémon/moves/abilities are banned from raids. Specified in various config files. |
| `/raid history <category>` | `novaraids.history` | Opens a GUI showing raid history/leaderboard results for the specified category. |

### Visibility

| Command | Permission | Description |
|---|---|---|
| `/raid togglePlayerVisibility` | `novaraids.togglePlayerVisibility` | Lets a player opt themselves out of (or back into) `hide_other_players_in_raid`, regardless of the server's config setting. |
| `/raid togglePokemonVisibility` | `novaraids.togglePokemonVisibility` | Lets a player opt themselves out of (or back into) `hide_other_pokemon_in_raid`, regardless of the server's config setting. |

## Admin Commands

### Raid Management

| Command | Permission | Description |
|---|---|---|
| `/raid reload` | `novaraids.reload` | Reloads the config files. |
| `/raid start <boss>`<br>`/raid start <boss> <modifier> <require_pass>`<br>`/raid start random`<br>`/raid start random <require_pass>`<br>`/raid start random [category]`<br>`/raid start random [category] <modifier> <require_pass>` | `novaraids.start` | Starts a raid of the specified boss or a random boss. See [Start](#start) below for argument details. |
| `/raid stop <id>` | `novaraids.stop` | Force-stops an active raid, regardless of its current phase. |
| `/raid skipphase <id>` | `novaraids.skipphase` | Skips the current phase of the specified raid. |
| `/raid schedule` | `novaraids.schedule` | Lists every schedule from [Schedules.json](Schedules.json) and its next upcoming raid time(s). |

#### Start

> [!NOTE]
> `<modifier>` and `<require_pass>` must be provided together — you can't set one without the other, except for `/raid start random`, which allows setting `<require_pass>` on its own without a category or modifier.

Random boss selection is limited to any specified `[category]` if provided. If queued raids are enabled in [Config.json](Config.json), the raid will be queued instead of starting immediately.

- `<modifier>` is a Category Modifier ID (see [Category_Modifier.json](Category_Modifier.json)) to force onto the raid, or the literal `no_modifier` to explicitly start without one. If omitted entirely, a modifier may still be randomly rolled per the category's own modifier settings.
- `<require_pass>` overrides whether a raid pass is required to join this specific raid, ignoring the boss/category's own pass requirement setting.

### Giving Items

| Command | Permission | Description |
|---|---|---|
| `/raid give <players> pass <boss> [count]`<br>`/raid give <players> pass * [category] [count]`<br>`/raid give <players> pass random [category] [count]`<br>`/raid give <players> voucher <boss> [count]`<br>`/raid give <players> voucher * [category] [count]`<br>`/raid give <players> voucher random [category] [count]`<br>`/raid give <players> pokeball boss <boss> <pokeball> <count>`<br>`/raid give <players> pokeball category <category> <pokeball> <count>`<br>`/raid give <players> pokeball global <pokeball> <count>` | `novaraids.give` | Gives the specified player(s) a pass, voucher, or raid pokeball. See [Give](#give) below for argument details. |

#### Give

`<players>` accepts a player name or any entity selector that resolves to players, e.g. `@a`, `@r`, or a comma-separated list.

- A pass is used to join a raid that requires a pass.
- A voucher is used to start a raid.
- If raid pokeballs are enabled in [Config.json](Config.json), a Raid Pokeball is used during the catch phase.
- `*` represents any boss. If a category is specified, it will only allow bosses from that category. This opens a GUI allowing the player to pick from corresponding raids/bosses.
- `random` picks from all possible bosses/active raids. If a category is specified, it will only pick bosses/raids in that category.
- `[count]` is optional for pass and voucher gives and defaults to `1` if omitted. It is required for pokeball gives.

### Debug & Balancing

| Command | Permission | Description |
|---|---|---|
| `/raid world` | `novaraids.world` | Shows the identifier of the world you're in, for use in [Locations.json](Locations.json). |
| `/raid damage <id> <amount>` | `novaraids.damage` | Forces damage to a boss, for testing purposes. |
| `/raid testrewards <boss> <modifier> <placement> <total-players>` | `novaraids.testrewards` | Test rewards for a boss based on the specified placement and simulated total player count. `<modifier>` is a Category Modifier ID, or `no_modifier` to test without one, which affects which reward distribution is used. |
| `/raid generatestats category <category> [basemulti] [playermulti]`<br>`/raid generatestats boss <boss> [basemulti] [playermulti]`<br>`/raid generatestats all [basemulti] [playermulti]` | `novaraids.generatestats` | A boss-balancing helper. See [Generate Stats](#generate-stats) below for argument details. |

#### Generate Stats

Generates suggested health values (and reports the boss's base stats) for the specified category, boss, or every boss on the server.

- `[basemulti]` multiplies the Pokémon's max health to suggest a base boss health (default `10x`).
- `[playermulti]` multiplies the Pokémon's max health to suggest a per-additional-player health increase (default `5x`).

Output is written to `NovaRaids/generated/health/<category>/<boss>.json`, one file per boss.

## See Also
- [Config.json](Config.json) — `use_queue_system` and raid pokeball settings referenced by `/raid start` and `/raid give`.
- [Locations.json](Locations.json) — world identifiers shown by `/raid world`.
- [Schedules.json](Schedules.json) — the schedules listed by `/raid schedule`.
- [Category_Modifier.json](Category_Modifier.json) — modifier IDs accepted by `/raid start` and `/raid testrewards`.
