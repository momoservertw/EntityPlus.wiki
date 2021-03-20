Controlling entities spawn, rewards, and damage.
You need to setup the entities in entities.yml.
***
**Index:**  
- [Setup entity](#Setup-entity)
  - [Spawn](#Spawn)
  - [Limit](#Limit)
  - [Purge](#Purge)
  - [Drop](#Drop)
  - [Damage](#Damage)
***
# Setup entity
> entities.yml
```
Example:
  Enable: false
  Inherit: Global
  Priority: 2
  Types:
    - WOLF
  Spawn:
    Chance 0.3
    Reasons:
      - NATURAL
  Limit: "chunk, 0, 5"
  Purge: "3"
  Drop:
    - lucky1
    - lucky2
  Damage:
    - Skip-Duration
    - Fast-Kill
    - Fast-Kill-WitherRose
``` 
**【Necessary】**  
* **Types** - The target's entity types.  

| Types | Description
| --- | ---
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature.
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs.
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml.

**【Optional】**  
* **Enable** - Default is "true".
* **Inherit** - Inherits all settings from another group, options can be overrode or disabled by setting "none".
* **Priority** - The priority for checking the same creature. The highest group will be selected first. Default is "0".

| Priority (recommend) | Description
| :---: | ---
| 0 | 【Lowest】 All creatures.
| 1 | 【Low】 Animals/monsters...
| 2 | 【High】 Groups.
| 3 | 【Highest】 One type of creature.

* **[Spawn](https://github.com/momoservertw/EntityPlus/wiki/Entities#Spawn)** - Controlling entities spawn conditions.
* **[Limit](https://github.com/momoservertw/EntityPlus/wiki/Entities#Limit)** - Limits the creatures spawn amount.
* **[Purge](https://github.com/momoservertw/EntityPlus/wiki/Entities#Purge)** - Purges the creatures exceed the limit.
* **[Drop](https://github.com/momoservertw/EntityPlus/wiki/Entities#Drop)** - Changing the rewards for killing creatures.
* **[Damage](https://github.com/momoservertw/EntityPlus/wiki/Entities#Damage)** - Skipping the damage duration and damaging the creature immediately.
***
# Spawn
Controlling entities spawn conditions.
## Settings
> config.yml
```
Settings:
  Residnece-Flag: false
```
* **Residnece-Flag** - Custom flag "**spawnbypass**" to make the residence bypass spawn control.

## Format
> entities.yml
```
Example:
  Priority: 3
  Types:
    - WOLF
  Spawn:
    Max-Distance: 96
    Chance: 0.1
    Reasons:
      - NATURAL
    Ignore-Reasons: []
    Conditions:
      - "%server_name%=lobby"
      - "%entity_location%NormalWorlds%"
    Commands: []
```
* **Chance** - The chance of the creature will spawn. Default is "1".
> Advance  
```
Chance:
  Outside: 1
  Cave: 0.3
  Player-Gliding: 0.3
  Player-Flying: 0.3
  Player-AFK: 0.2
```
* **Reasons** - The [spawn reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) of creatures.  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`The "CUSTOM" reason does not work on spawning MythicMobs.`  
* **Ignore-Reasons** - The ignore spawn reasons of the creature. It will check before the option "Reasons".
* **Max-Distance** - The max spawn distance.
* **Chance**
  * **Outside** - Under the sky.
  * **Cave** - In the cave. It will searching if there has "CAVE_AIR" in 3 radius. 
  * **Player-Gliding** - When all nearby players are gliding with elytra.
  * **Player-Flying** - When all nearby players are flying.
  * **Player-AFK** - When all nearby players are in AFK mode. Bypass permission: `entityplus.bypass.spawn.afkchance`
* **Conditions** - The condition basic on placeholders including "location", "time", "biome", "light", "liquid", etc. More information: [condition](https://github.com/momoservertw/CorePlus/wiki/condition.yml)

| Type | Description | Example |
| --- | --- | --- |
| entity | The spawn entity. | - "%entity_cave%=true"

* **Commands** - Execute commands when spawn creatures. More information: [Custom Commands](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands)
***
# Limit
Limits the creatures spawn amount.
## Settings
> config.yml
```
Settings:
  Residence-Flag: false
```
* **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the spawn limit control.

## Format
> entities.yml
```
Example:
  Types:
    - WOLF
  Limit: "chunk, 0, 15"
```
`Format: Unit, Radius, Amount`
* **Unit**
  * **chunk** - Checking all entities in the chunk. 
  * **block** - Checking all entities in the radius of the new entity.
* **Radius** - The value of radius.
* **Amount** - The max amount of this entity type.
***
# Purge
Purges the creatures exceed the limit.
## Settings
> config.yml
```
Settings:
  Residence-Flag: false
  Message:
    Enable: true
    Console: true
    OP: true
    Broadcast: false
Check:
  Player-Teleport: false
  Schedule:
    Enable: true
    Interval: 180
    # Only purges when player is AFK. Need: CMI
    Only-AFK: false
Death:
  Drop: false
  Particle:
    Enable: true
    Type: SPELL_MOB
Ignore:
  Live-Time-Under: 30
  Named: true
  Named-MythicMobs: false
  Tamed: true
  With-Saddle: true
  Pickup: true
  Baby: true
```
* **Residnece-Flag** - Custom flag "**spawnpurgebypass**" to make the area bypass the spawn limit control.
* **Message**
  * **Enable** - Sending message when purged creatures.
  * **Console** - Sending purged message in console.
  * **OP** - Sending purged message to server operator.
  * **Broadcast** - Broadcast purged message to players.
**Check**
  **Player-Teleport** - Checking the region when player teleport.
  **Schedule** - 
    * **Enable** - Checking all chunk every .
    * **Interval** - The checking interval.
  * **AFK** - Checking the region where player enter the AFK mode. Need: [CMI](https://github.com/momoservertw/CorePlus/wiki/Dependence)
* **Death**
  * **Drop** - Drops the rewards when purge a creatures.
  * **Particle**
    * **Enable** - Showing the particle when purge a creatures.
    * Type** - The particle type. More information: [Particle](https://github.com/momoservertw/CorePlus/wiki/particles.yml)
**Ignore**
  **Live-Time-Under** - Ignores new creatures.
  **Named** - Ignores the creature with custom name.
  **Named-MythicMobs** - Ignores the MythicMobs with custom name will not be purged.
  **Tamed** - Ignores the tamed creature.
  **With-Saddle** - Ignores the creature with saddle on it.
  **Pickup** - Ignores the creatures witch pickup an item or put on equipment.
  **Baby** - Ignores the creatures witch is baby like baby cow.

## Format
> entities.yml
```
Example:
  Types:
    - WOLF
  Purge: 16
```
* **Purge** - The max amount of this entity type.
***
# Drop
Changing the rewards for killing creatures.
## Settings
```
Settings:
  Features:
    Exp: true
    Items: true
    MythicMobs:
      Money: true
      Items: true
  Bonus:
    Enable: true
    Mode: "plus"
```
* **Features**
  * **Exp** - Enable extra Exp reward. 
  * **Items** - Enable extra Items reward.
  * **MythicMobs**
    * **Items** - Enable extra MythicMobs-Items.  
    * **Money** - Enable extra Money.
* **Multiple-Groups** - If players has multiple groups, they will get all extra rewards.
"none", "plus" or "multiply"

| Type | Description |
| --- | --- |
| none | Only the highest group will be choose.
| plus | Adding extra rewards.
| multiply | Multiply all rewards.

## Format
> config.yml
> Permission: entityplus.drop.multiplier.GROUP
```
Groups:
  lucky1:
    Enable: true
    Priority: 1
    Exp: 1.5
    Items: 1.5
    Money: 1.5
    Conditions: []
    Commands: []
  lucky2:
    Enable: true
    Priority: 2
    Exp: 2
    Items: 2
    Money: 2
```
* **Priority** - The highest priority of group will be selected. 
* **Exp** - Drops more exp.  
* **Items** - Drops more items.  
* **Money** - Gives more money to the killer. Need: [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)
* **Conditions** - The condition basic on placeholders including "location", "time", "biome", "light", "liquid", etc. More information: [condition](https://github.com/momoservertw/CorePlus/wiki/condition.yml)

| Type | Description | Example |
| --- | --- | --- |
| player | The player who will get rewards. | - "%player_world%=world"
| entity | The spawn entity. | - "%entity_cave%=true"

* **Commands** - Execute commands when giving rewards. More information: [Custom Commands](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands)
> entities.yml  
```
Example:
  Types:
    - WOLF
  Drop:
    - lucky1
    - lucky2
```
***
# Damage
Skipping the damage duration and damaging the creature immediately.
## Settings
> config.yml
```
Settings:
  Residence-Flag: false
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnpurgebypass**" to make the area bypass the spawn limit control.

## Format
> config.yml
```
Groups:
  Example:
   Enable: true
   Reasons:
     - ENTITY_ATTACK
     - FIRE_TICK
     - WITHER
     - POISON
    Damage: "> 1"
    Conditions: []
    Ignore:
      Player-Nearby-Range: 10
      Sunburn: true
      Conditions: []
    Action:
      Skip-Duration: true
      Commands: []
```
**【Necessary】**
* **Action** - Executing the action after damaged.

| Action | Description | Example |
| :---: | --- | --- |
| Kill | To kill the creature immediately. | Kill: true |
| Remove | To remove the creature. | Remove: true |
| Damage | To change the damage. | Damage: 5 |
| Damage-Rate | To change the damage ratio. | Damage-Rate: 0.1 |
| Health | To set the health of creature. | Health: 1 |
| Skip-Duration | To skip the damage duration to save CPU performance. Only for some damage reasons: FIRE, WITHER, POTION | Skip-Duration: true |
| Commands | Execute commands when the entity is damaged. More information: [Custom Command](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands) | - "console: say hi"

**【Optional】**
* **Enable** - Default is "true".  

* **Reasons** - The [damage reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) of creatures.  
`Common reasons: ENTITY_ATTACK, FALL, FIRE, WITHER, POTION`  
* **Ignore-Reasons** - The ignore damage reasons of the creature. It will check before the option "Reasons".  
* **Damage** - Checking the damage.

| Damage | Description | Example |
| :---: | --- | --- |
| >, <, =, >=, <= | Compare the damage value | Damage: ">= 5" |
| NUMBER ~ NUMBER | In the range. | Damage: "1 ~ 3" |

* **Ignore** - To ignore executing the action in these conditions.

| Ignore | Description | Example |
| :---: | --- | --- |
| Player-Nearby-Range | If the creature is close to the player, it will not kill creature or skip the duration of damage. | Player-Nearby-Range: 10 |
| Sunburn | The creature like zombie will not be burning if it stay bellow the sun. |
| Condtions | The condition basic on placeholders including "location", "time", "biome", "light", "liquid", etc. More information: [condition](https://github.com/momoservertw/CorePlus/wiki/condition.yml)

* **Conditions** - The condition basic on placeholders including "location", "time", "biome", "light", "liquid", etc. More information: [condition](https://github.com/momoservertw/CorePlus/wiki/condition.yml)
| Type | Description | Example |
| --- | --- | --- |
| entity | The spawn entity. | - "%entity_cave%=true"
> entities.yml  
```
Example:
  Types:
    - WOLF
  Drop:
    - Skip-Duration
```
***