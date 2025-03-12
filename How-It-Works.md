## Raids - *In Chronological Order*  
### Starting a Raid
Raids can be started in 4 different ways!  
1. `/raid start` *(See [Commands](https://github.com/Unariginal/NovaRaids/wiki/Commands))*
2. Vouchers *(Given with `/raid give`)*  
3. Set Times *(See [Categories.json](https://github.com/Unariginal/NovaRaids/wiki/Categories.json))*
4. Random Intervals *(See [Categories.json](https://github.com/Unariginal/NovaRaids/wiki/Categories.json))*

Behind the scenes, when a raid is started, it will randomly select a location from the set locations in [Your Boss Json](https://github.com/Unariginal/NovaRaids/wiki/Your_Boss.json). If a location has an active raid at it, that location will be skipped in the selection process.

**If Queue Is Enabled *([Config.json](https://github.com/Unariginal/NovaRaids/wiki/Config.json))***  
After the location is selected, if a Raid is currently active on the server, the raid will be added to the Raid Queue (View with /raid queue). When there are no Raids active or before this Raid in the queue, it will proceed with the rest of the process.

**If Queue Is Disabled OR Queued Raid Begins**  
The Raid will begin by announcing to all players that a raid is starting, based on the message you've written in [Messages.json](https://github.com/Unariginal/NovaRaids/wiki/Messages.json). It will then spawn in the boss, and begin the setup phase. The length of each phase can be set in [Config.json](https://github.com/Unariginal/NovaRaids/wiki/Config.json).

### Setup Phase
The setup phase is the only phase of the Raid where players can join the Raid *(unless the player has the override permission)*.  
Players can join raids in 3 different ways:  
1. `/raid join <id>` *(This command is mostly meant for admins, but it works the same as other join methods)*
2. `/raid list`
3. Raid Passes *(Given with `/raid give`)*

Once a player joins a Raid, they will get teleported to a point within the `Raid Radius` *(Set in [Config.json](https://github.com/Unariginal/NovaRaids/wiki/Config.json))*.  
Players in a Raid cannot enter the `Raid Pushback Radius`, or leave the `Raid Radius` area.  
If players wish to leave a Raid at any point, the command `/raid leave` is available should you give them the permission.  
If players leave the raid or disconnect from the server, a few things will happen:
- Unless the Raid is still in the Setup Phase, the player will not be able to re-join.
- If the player did not recieve rewards or attempt their catch encounter, they will not and will not get a chance to.

### Fight Phase
After the setup phase concludes, the fight phase will begin. During this phase, players can send out their pokemon at the boss to engage a battle. Technically, this battle is with an invisible clone of the boss that, when killed, will deal damage to the overall boss health bar. In order to reduce the number of pokemon in an arena, and increase visibility, player's pokemon get teleported just outside the `Raid Radius` when in a battle with a boss clone.  
In order to defeat the boss, players must engage in battles with the boss over and over to chip away at the overall health of the boss. This health is configured for each boss and can be increased by participating player count as well.

When the boss is defeated, rewards will be distributed based on [The Category](https://github.com/Unariginal/NovaRaids/wiki/Categories.json), OR, [The Boss's Rewards Override](https://github.com/Unariginal/NovaRaids/wiki/Your_Boss.json). Rewards are defined in [Rewards.json](https://github.com/Unariginal/NovaRaids/wiki/Rewards.json) and [Reward_Pools.json](https://github.com/Unariginal/NovaRaids/wiki/Reward_Pools.json).

### Catch Phase
*Catch phase can be toggled in each boss json*

The catch phase is technically split up into 2 phases, the catch warning, and catch phase. During the catch warning, players should spread out to make room for their catch encounters. The `Raid Radius` barrier is removed after the fight phase to allow for more room to spread out.

After the warning, visible clones of the boss will spawn, with any modification set in the catch settings of the boss. Players will be forced into a battle with this clone to attempt their capture. Should a player choose to flee, log-out, or get defeated, the clone will despawn so no one else can capture it.

## Important Note
When desiging your Raid Arenas, PLEASE leave a 2-3 block gap where there are no blocks, carpets, water, or partial blocks that might prohibit the Raid Radius barrier from properly teleporting the player backwards. If there is a block there, the player will get stuck until they leave the raid or the block is broken.  
An illustration:  
![ImAnArtist](https://github.com/user-attachments/assets/cb1c70de-085b-4480-bb68-e6fc4179cbc3)
