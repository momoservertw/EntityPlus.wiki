Control entities spawn chance and conditions.
> If you have Residence, you can add custom flag "**spawntypebypass**" to make the area bypass this feature.  
***
**Index:**  
- [Basic example](#Basic-example)
- [Simple example](#Simple-example)
- [Advanced example](#Advanced-example)
- [Custom Groups example](#Custom-Groups-example)
- [Spawn Limit example](#Spawn-Limit-example)
- [Other examples](#Other-examples)
***
## Basic example
```
WOLF:
  Chance: 0.3
```
* **WOLF** - The target's [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
* **Chance** - The chance of the entity will spawn.
***
## Simple example
```
WOLF:
  Enable: true
  Chance: 0.3
  Reasons: NATURAL
  Biomes: DESERT
  Water: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
```
* **Enable** - Default is true.
* **Reasons** - The type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
* **Ignore-Reasons** - The type of entity [spawn season]  
`If you have MythicMobs, the "CUSTOM" reason does not work.`
* **Biomes** - The type of entity [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html).
* **Water** - The spawn location is in the water or air.
* **Day** - The time is day or night.
* **Location** - The worlds of entity spawn.
***
## Advanced example
You can add unlimited groups to check difference conditions.
```
WOLF:
  Enable: false
  Groups:
    1:
      Chance: 0
      Reasons: 
        - NATURAL
        - SPAWNER
      Biomes: 
        - DESERT
        - FOREST
      Water: true
      Day: false
      Location:
        world:
          X: 1000
          Y: ">= 80"
          Z: "-1000 ~ 1000"
    2:
      Chance: 0
      Reasons: SPAWNER
      Location:
        world:
          "!X": 1000
          "!Z": 1000
        world_nether: []
    3:
      Chance: 0
      Reasons: SPAWNER_EGG
      Location:
        world_the_end:
          R: 1000
      Blocks:
        STONE:
          Range:
            X: 3
            Y: 5
            Z: 3
        DIRT:
          Offset: -1
        GLASS:
          Range:
            Y: 1
          Ignore:
            Offset: 0
            List:
              - Item-Machines
```
* **1:** - The group name. You can set any name you want.
* **Location** - Location of the world. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
* **Blocks** - Blocks near the location. More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
***
## Custom Groups example
```
WaterMobs:
  Priority: 0
  Chance: 0.3
```
* **EntityType** - You can set the entity type from groups.yml. More information: [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
* **Priority** - The priority for checking the control list. The highest one will be select.
***
## Spawn Limit example
```
NormalMobs:
  Enable: true
  Priority: 0
  Ignore-Reasons:
    - SPAWNER_EGG
  Location:
    - world
    - world_nether
    - world_the_end
  Limit:
    Enable: false
    Purge: true
    Chance: 0
    Amount: 5
    Range:
      X: 8
      Y: 5
      Z: 8
    Ignore-List: []
    MythicMobs-Ignore-List: []
  AFK-Limit:
    Enable: false
    Purge: true
    Chance: 0
    Range:
      X: 8
      Y: 5
      Z: 8
    Ignore-List: []
    MythicMobs-Ignore-List: []
```
### Limit
If there are too many creatures over the spawn location, it will prevent spawning creatures.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".  
* **Purge** - Purge the creatures if there are too many creatures when loading the map. More information: https://github.com/momoservertw/EntityPlus/wiki/Purge
* **Chance** - The chance of spawn creatures if the creature amount over the Max_Amount. Set "0" to cancel spawn every excess creatures.
* **Max-Amount** - The maximum amount near the spawn location.
* **Range** - The checking range of the spawn location.  
* **Ignore-List** - The ignore list of creatures. It will not count in the limit amount.  
* **MythicMobs-Ignore-List** - The ignore list of MythicMobs. It will not count in the limit amount. 
### AFK-Limit
Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).  
The creature spawn limit when a player is AFK.  
> Bypass permission: **entityplus.bypass.spawnlimit.afk**
***
## Other examples
### 1. WaterMobs
```
WaterMobs:
  Chance: 0.2
  Reasons: NATURAL
```
### 2. IRON_GOLEM
```
IRON_GOLEM:
  Enable: false
  Chance: 0.3
  Reasons: VILLAGE_DEFENSE
```
### 3. PIG_ZOMBIE
```
PIG_ZOMBIE:
  Enable: false
  Chance: 0.5
  Reasons: NETHER_PORTAL
```
### 4. WITHER_SKELETON
It will only has 10% chance if a wither_skeleton spawn in wither_rose  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks), [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
```
WITHER_SKELETON:
  Enable: false
  Chance: 0.1
  Reasons: NATURAL
  Blocks:
    - WitherRose
```
### 5. No husk nearby water
It will prevent husk spawns nearby water.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
```
HUSK:
  Enable: false
  Chance: 0
  Reasons: NATURAL
  Blocks:
    WATER:
      Range:
        X: 10
        Y: 5
        Z: 10
```