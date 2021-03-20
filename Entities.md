Controlling entities spawn, rewards, and damage.
You need to setup the entities in entities.yml.
***
**Index:**  
- [Setup entity](#Setup entity)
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
***
# Spawn
## Settings
> config.yml
```
Settings:
  Bypass:
    Residnece-Flag: false
```
* **Bypass**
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
* **Commands** - Execute commands when spawn creatures.
***
# Limit
Limits the creatures spawn amount.
## Settings
> config.yml
```
Settings:
  Residence-Flag: false
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the spawn limit control.

## Format
```
Example:
  Priority: 3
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
# Limit
Limits the creatures spawn amount.
## Settings
> config.yml
```
Settings:
  Residence-Flag: false
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the spawn limit control.

## Format
```
Example:
  Priority: 3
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
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnpurgebypass**" to make the area bypass the spawn limit control.

## Format
```
Example:
  Priority: 3
  Types:
    - WOLF
  Purge: 16
```
* **Purge** - The max amount of this entity type.
***
## Examples
### 1. WaterMobs
Reducing the spawn rate of water mobs like fishes.
Does not affect players pour out the fish bucket.  
```
WaterMobs:
  Priority: 2
  Types:
    - WaterMobs
  Chance: 0.2
  Reasons: NATURAL
```
### 2. Iron_Golem
Reducing the spawn rate of Iron_Golem when zombie invasion village.  
Does not affect players creating iron puppets.  

**entities.yml** ➜ Entities
```
Iron_Golem:
  Priority: 3
  Types:
    - IRON_GOLEM
  Chance: 0.3
  Reasons: VILLAGE_DEFENSE
```
### 3. Pig_Zombie
Reducing the spawn rate of Pig_Zombie when they through the nether portal.  
Does not affect the spawn rate of natural pig zombies.  

**entities.yml** ➜ Entities
```
Pig_Zombie:
  Priority: 3
  Types:
    - PIG_ZOMBIE
  Chance: 0.5
  Reasons: NETHER_PORTAL
```
### 4. Wither_Skeleton
It will only has 10% chance if a wither_skeleton spawn in wither_rose  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks), [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)  

**entities.yml** ➜ Entities
```
Wither_Skeleton:
  Types:
    - WITHER_SKELETON
  Priority: 3
  Chance: 0.1
  Reasons: NATURAL
  Blocks:
    - WitherRose
```
**config.yml** ➜ General - Blocks
```
Blocks:
  InWitherRose:
    Types:
      - WITHER_ROSE
    Search:
      Y: 1
```
***