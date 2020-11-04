Controlling entities spawn conditions, rewards, and damage.  
***
**Index:**  
- [Settings](#Settings)
- [Starting](#Starting)  
  - [1. Determine creatures]([1-Determine-creatures])  
    - [Location](#Location)  
    - [Blocks](#Blocks)  
  - [2. Spawn](#2-Spawn)  
  - [3. Limit](#3-Limit)
    - [Settings](#Settings)
    - [Groups](#Groups)
- [Examples](#Examples)  
***
# Settings
```
Settings:
  Feature:
    MythicMobs: true
    Bypass:
      Residnece-Flag: true
```
* **MythicMobs** - Control [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) spawn and conditions.  
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
# Starting  
## 1. Determine creatures  
> 1. Wolf 
> 2. Priority: 3 (Check before priority "2") 
> 3. Spawn by natural.  
> 4. In air.  
> 5. In desert.  
> 6. At night.  
> 7. Worlds: world, world_nether, world_the_end  

**entities.yml** ➜ Entities
```
Wolf:
  Enable: false
  Types: 
    - WOLF
  Priority: 3
  Reasons:
    - NATURAL
  Biomes: 
    - DESERT
  Liquid: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
```
**【Necessary】**  
* **Wolf** - The name of this entity group.  
* **Types** - The target's entity types.  

| Types | Description |  
| --- | --- |  
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature. |  
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs. |  
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  
* **Chance** - The target's entity spawn chance.  

**【Optional】**  
* **Enable** - Default is "true".  
* **Priority** - The priority for checking the same creature. The highest group will be selected first. Default is "0".  

| Priority (recommend) | Description |  
| :---: | --- |  
| 0 | 【Lowest】 All creatures. |  
| 1 | 【Low】 Animals/monsters... |  
| 2 | 【High】 Groups. |  
| 3 | 【Highest】 A creature. |  
* **Reasons** - The [spawn reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) of creatures.  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`The "CUSTOM" reason does not work on spawning MythicMobs.`  
* **Ignore-Reasons** - The ignore spawn reasons of the creature. It will check before the option "Reasons".  
* **Biomes** - The [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html) of creatures.  
* **Ignore-Biomes** - The ignore spawn biomes of the creature. It will check before the option "Biomes".  
* **Liquid** - The spawn location is in the liquid(water/lava) or not.  
* **Day** - The world time is day or night.  
* **Location** - The enable worlds.  

### Location
Specifying the spawn locations.  
More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)  

**entities.yml** ➜ Entities
```
Wolf:
  Types: WOLF
  Chance: 0
  Location: 
    - NormalWorlds
```
**config.yml** ➜ General - Location
```
NormalWorlds:
  Worlds:
    - world
    - world2
  Area:
    X: 1000
    Y: ">= 80"
    Z: "-1000 ~ 1000"
```

### Blocks
Checking the nearby blocks.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  

**entities.yml** ➜ Entities
> If there is a stone nearby the location, it will cancel the spawn event. 
```
Wolf:
  Types: WOLF
  Chance: 0
  Blocks:
    - NearbyStone
```
**config.yml** ➜ General - Blocks
> Checking if there is a stone in "3" blocks.
```
NearbyStone:
  Types:
    - STONE
  Search:
    S: 3
```
***
## 2. Spawn  
**entities.yml** ➜ Entities
> Changing the spawn chance to "0.2".  
```
Wolf:
  Types: WOLF
  Chance: 0.2
```
* **Chance** - The chance of the creature will spawn. Default is "1".
### Limit
Checking creatures amount nearby.  
#### Settings
```
Settings:
  Features:
    AFK: true
```
* **AFK** - Change the limit amount and spawn chance when the nearby players are all AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)
> Bypass permission: entityplus.bypass.spawnlimit.afk

**entities.yml** ➜ Entities
> Using the spawn limit role "Wolf".
```
Wolf:
  Types: WOLF
  Limit: Wolf
```
**config.yml** ➜ Entities - Spawn - Limit - Groups  
> 1. Spawn chance: 0 (cancel)
> 2. Max amount: 5
> 3. Searching range: X-8, Z-8, Y-5
> 4. AFK Players spawn chance: 0
> 5. AFK max amount: 0 (no mobs can spawn)
```
Wolf:
  Enable: true
  Chance: 0
  Amount: 5
  Search:
    X: 8
    Z: 8
    Y: 5
  AFK:
    Enable: true
    Chance: 0
    Amount: 0
```
**【Necessary】**
* **Amount** - The limit creature amount nearby the spawn location.  
* **Search** - The Searching range form the spawn location.  

**【Optional】**
* **Enable** - Default is "true".  
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel the spawn event. Default is "0".  
* **AFK**  
  * **Enable** -  Set the low creature spawn chance if all nearby players are AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).  
`Bypass permission: entityplus.bypass.spawnlimit.afk`  
***
## Examples
### 1. WaterMobs
Reducing the spawn rate of water mobs like fishes.
Does not affect players pour out the fish bucket.  

**entities.yml** ➜ Entities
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