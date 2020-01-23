Control entities spawn chance and conditions.
> If you have Residence, you can add custom flag "**spawntypebypass**" to make the area bypass this feature.  
***
**Index:**  
- [Basic example](#Basic-example)
- [Simple example](#Simple-example)
- [Advanced example](#Advanced-example)
- [Custom Groups example](#Custom-Groups-example)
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
  Reason: NATURAL
  Biome: DESERT
  Water: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
```
* **Enable** - Default is true.
* **Reason** - The type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`If you have MythicMobs, the "CUSTOM" reason does not work.`
* **Biome** - The type of entity [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html).
* **Water** - The spawn location is in the water or air.
* **Day** - The time is day or night.
* **Location** - The world of entity spawn.
***
## Advanced example
You can add unlimited groups to check difference conditions.
```
    WOLF:
      Enable: false
      Groups:
        1:
          Chance: 0
          Reason: NATURAL
          Biome: DESERT
          Water: true
          Day: false
          Location:
            world:
              X: 1000
              Y: ">= 80"
              Z: "-1000 ~ 1000"
        2:
          Chance: 0
          Reason: SPAWNER
          Location:
            world:
              "!X": 1000
              "!Z": 1000
            world_nether: []
        3:
          Chance: 0
          Reason: SPAWNER_EGG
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
* **Location** - Location of the world. More information on page "[Location](https://github.com/momoservertw/EntityPlus/wiki/Location)".
* **Blocks** - Blocks near the location. More information on page "[Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)".  
***
## Custom Groups example
```
WaterMobs:
  Chance: 0.3
```
* **EntityType** - You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
***
## Other examples
### 1. WaterMobs
```
WaterMobs:
  Chance: 0.2
  Reason: NATURAL
```
### 2. BAT
```
BAT:
  Chance: 0.2
  Reason: NATURAL
```
### 3. PHANTOM
```
PHANTOM:
  Chance: 0.3
  Reason: NATURAL
```
### 4. GUARDIAN
```
GUARDIAN:
  Chance: 0.01
  Reason: NATURAL
```
### 5. IRON_GOLEM
```
IRON_GOLEM:
  Enable: false
  Chance: 0.3
  Reason: VILLAGE_DEFENSE
```
### 6. PIG_ZOMBIE
```
PIG_ZOMBIE:
  Enable: false
  Chance: 0.5
  Reason: NETHER_PORTAL
```
### 7. WITHER_SKELETON
It will only has 10% chance if a wither_skeleton spawn in wither_rose  
More information: 
* [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
* [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
```
WITHER_SKELETON:
  Enable: false
  Chance: 0.1
  Reason: NATURAL
  Blocks:
    - WitherRose
```
### 8. No husk nearby water
More information: 
* [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
```
# It will prevent husk spawns nearby water.
HUSK:
  Enable: false
  Chance: 0
  Reason: NATURAL
  Blocks:
    WATER:
      Range:
        X: 10
        Y: 5
        Z: 10
```