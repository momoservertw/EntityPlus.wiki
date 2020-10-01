Controlling entities spawn conditions, rewards, and damage.  
You need to add entities settings in entities.yml.  
***
**Index:**  
- [Starting](#Starting)  
  - [1. Determine creatures]([1-Determine-creatures])  
    - [Location](#Location)  
    - [Blocks](#Blocks)  
  - [2. Spawn](#2-Spawn)  
    - [Limit](#Limit)  
  - [3. Drop](#3-Drop)  
  - [4. Damage](#4-Damage)  
- [Examples](#Examples)  
***
# Starting  
## 1. Determine creatures  
**Entites** (entities.yml) 
> 1. Wolf 
> 2. Priority: 3 (Check before priority "2") 
> 3. Spawn by natural.  
> 4. In air.  
> 5. In desert.  
> 6. At night.  
> 7. Worlds: world, world_nether, world_the_end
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
***
### Location
Specifying the spawn locations.  
More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)  

**Entites** (entities.yml) 
```
Wolf:
  Types: WOLF
  Chance: 0
  Location: 
    - NormalWorlds
```
**Location** (config.yml) 
```
Location:
  NormalWorlds:
    Worlds:
      - world
      - world2
    Area:
      X: 1000
      Y: ">= 80"
      Z: "-1000 ~ 1000"
```
***
### Blocks
Checking the nearby blocks.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  

**Entites** (entities.yml) 
> If there is a stone nearby the location, it will cancel the spawn event. 
```
Wolf:
  Types: WOLF
  Chance: 0
  Blocks:
    - NearbyStone
```
**Blocks** (config.yml)
> Checking if there is a stone in "3" blocks.
```
Blocks:
  NearbyStone:
    Types:
      - STONE
    Search:
      S: 3
```
***
## 2. Spawn  
**Entites** (entities.yml)  
> Changing the spawn chance to "0.2".  
```
Wolf:
  Types: WOLF
  Spawn:
    Chance: 0.2
```
* **Chance** - The chance of the creature will spawn. Default is "1".
### Limit
Checking creatures amount nearby.  
More information: [Limit](https://github.com/momoservertw/EntityPlus/wiki/Limit)  

**Entites** (entities.yml) 
> Using the spawn limit role "Wolf".
```
Wolf:
  Types: WOLF
  Limit: Wolf
```
**Limit** (config.yml) 
> Canceling the spawn event if the amount over "5" in the searching range.
> Canceling the spawn event if all nearby players are in AFK mode.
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
***
## 3. Drop  
Changing the reward for killing creatures.  
More information: [Drop](https://github.com/momoservertw/EntityPlus/wiki/Drop)  

**Entites** (entities.yml)
```
Wolf:
  Types: WOLF
  Drop:
    - lucky1
    - lucky2
```
**Drop** (config.yml)
```
lucky1:
  Enable: true
  Priority: 1
  Money: 1.5
  Exp: 1.5
  Items: 1.5
  MythicMobs-Items: 1.5
lucky2:
  Enable: true
  Priority: 2
  Money: 2
  Exp: 2
  Items: 2
  MythicMobs-Items: 1.5
```
***
## 4. Damage  
Controling creatures damage.  
More information: [Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)  

**Entites** (entities.yml)
```
Wolf:
  Types: WOLF
  Damage:
    - Fast-Kill
    - Fast-Kill-HatFloor
    - Fast-Kill-WitherRose
```
**Damage** (config.yml)
```
Fast-Kill:
  Enable: true
  No-Player-Range: 10
  Action:
    Kill: true
  Reasons:
    - CRAMMING
    - DRYOUT
Fast-Kill-HatFloor:
  Enable: true
  No-Player-Range: 10
  Action:
    Kill: true
  Reasons:
    - HOT_FLOOR
  Blocks:
    MAGMA_BLOCK:
      Offset: -1
      Ignore:
        Machines:
          Offset: 0
          List:
            - Item-Machines
Fast-Kill-WitherRose:
  Enable: true
  No-Player-Range: 10
  Action:
    Kill: true
  Reasons:
    - WITHER
  Blocks:
    - WitherRose
```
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
* **WitherRose** - The groups from groups.yml. More information: [Custom-Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
***