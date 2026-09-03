# How It Works

A walkthrough of a raid from start to finish, in chronological order.

## Raid Phases

| Phase | What Happens |
|---|---|
| Starting | A raid is triggered (command, voucher, or schedule), a location is selected, and — if queueing is on — it may wait in the Raid Queue. |
| Setup | The boss spawns; players can join. |
| Fight | Players battle boss clones to chip away at its health bar. |
| Catch Warning | Players spread out to make room for their catch encounters. |
| Catch | Visible boss clones spawn for each qualifying player to attempt a capture. |

## Starting a Raid

Raids can be started in 4 different ways:
1. `/raid start` — see [Commands](Commands).
2. Vouchers — given with `/raid give`.
3. Set times — see [Schedules.json](Schedules.json).
4. Random intervals — see [Schedules.json](Schedules.json).

Behind the scenes, when a raid is started, it randomly selects a location from the locations set in [Your_Boss.json](Your_Boss.json). If a location has an active raid at it, that location is skipped in the selection process.

> [!NOTE]
> **If the queue system is enabled** ([Config.json](Config.json) → `raid_settings.use_queue_system`): after the location is selected, if a raid is already active on the server, the new raid is added to the Raid Queue (view with `/raid queue`). It proceeds through the rest of the process once there are no active raids ahead of it.

Once queueing is resolved (or disabled), the raid begins: it announces to all players that a raid is starting, spawns in the boss, and begins the setup phase — the announcement text, sounds, and any Discord post come from the `raid_start` event, and each phase's duration is set per boss in [Your_Boss.json](Your_Boss.json)'s `raid_details`. See [Events](Events).

> [!TIP]
> Some raids may spawn with a **Category Modifier** applied — a randomized or explicitly-chosen boss variant that can adjust the boss's stats, level, size, and more. See [Category_Modifier.json](Category_Modifier.json).

## Setup Phase

The setup phase is the only phase of the raid where players can join *(unless the player has the override permission)*. Players can join raids in 3 different ways:
1. `/raid join <id>` *(mostly meant for admins, but works the same as other join methods)*
2. `/raid list`
3. Raid Passes *(given with `/raid give`)*

Once a player joins a raid, they're teleported to a point within the location's `border_radius` (set in [Locations.json](Locations.json)). Players in a raid cannot enter the location's `boss_pushback_radius`, or leave the `border_radius` area. If players wish to leave a raid at any point, the command `/raid leave` is available should you give them the permission.

If players leave the raid or disconnect from the server:
- Unless the raid is still in the setup phase, the player will not be able to re-join.
- If the player did not receive rewards or attempt their catch encounter, they will not get a chance to.

## Fight Phase

After the setup phase concludes, the fight phase begins. During this phase, players can send out their Pokémon at the boss to engage a battle. Technically, this battle is with an invisible clone of the boss that, when defeated, deals damage to the overall boss health bar. To reduce the number of Pokémon in an arena and increase visibility, a player's Pokémon get teleported just outside the arena's `border_radius` when in a battle with a boss clone.

To defeat the boss, players must engage in battles with it over and over to chip away at its overall health. This health is configured per boss and can increase with participating player count as well.

When the boss is defeated, rewards are distributed based on [the category's reward distribution](Settings.json#reward-distribution--reward_distribution), or the [boss's reward override](Your_Boss.json). Rewards are defined in [Reward_Presets.json](Reward_Presets.json) and [Reward_Pools.json](Reward_Pools.json).

> [!NOTE]
> Phase transitions (setup, fight, catch, etc.) can trigger sounds, titles, particles, commands, and Discord messages through the **Events** system. See [Events](Events).

Once a raid ends, its results are recorded and viewable with `/raid history <category>` — see [Commands](Commands).

## Catch Phase

*Catch phase can be toggled per boss, in that boss's json.*

The catch phase is technically split into 2 phases: the catch warning, and the catch phase. During the catch warning, players should spread out to make room for their catch encounters — the arena's radius barrier is removed after the fight phase to allow for more room to spread out.

After the warning, visible clones of the boss spawn, with any modification set in the boss's catch settings. Players are forced into a battle with this clone to attempt their capture. Should a player choose to flee, log out, or get defeated, the clone despawns so no one else can capture it.

## Building Raid Arenas

> [!CAUTION]
> When designing your raid arenas, leave a 2-3 block gap where there are no blocks, carpets, water, or partial blocks that might prohibit the radius barrier from properly teleporting the player backwards. If there is a block there, the player will get stuck until they leave the raid or the block is broken.

An illustration:
![ImAnArtist](https://github.com/user-attachments/assets/cb1c70de-085b-4480-bb68-e6fc4179cbc3)

## See Also
- [Events](Events) — per-phase messages, sounds, effects, titles, and Discord posts.
- [Category_Modifier.json](Category_Modifier.json) — boss variants that can apply when a raid starts.
- [Your_Boss.json](Your_Boss.json) — per-boss phase timing, locations, and reward overrides.
- [Locations.json](Locations.json) — arena radius and pushback radius settings referenced above.
