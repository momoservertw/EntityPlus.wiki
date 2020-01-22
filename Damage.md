Control entity spawn chance and conditions.
***
**Index:**  
- [Basic example](#Simple-example)
- [Advanced example](#Advanced-example)
- [Other examples](#Other-examples)
  - [Fast-Kill](#1-Fast-Kill) 
  - [Fast-Kill-HatFloor](#2-Fast-Kill-HatFloor)
  - [Fast-Kill-WitherRose](#3-Fast-Kill-WitherRose)
  - [End-Portal-Duplicate](#4-End-Portal-Duplicate)
  - [Ex-Cerberus](#5-Ex-Cerberus)
***
## Basic example
```
Damage:
  Enable: false
  Default-Target: creatures
  Control:
    Fast-Kill-Wither:
      Action:
        Kill: true
      Reasons:
        - WITHER
```
* **Default-Target** - The default target in the list. Options: all, creatures
* **Fast-Kill-Wither** - The custom control group name.
* **Action**
  * **Kill** - If the conditions are match, the creature will be killed.
* **Reason** - The type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
***
## Advanced example
```
Damage:
  Enable: false
  Control:
    No-Damage:
      Enable: true
      No-Player-Range: 10
      Damage: "> 0"
      Action:
        Damage: 0
      Reasons:
        - ENTITY_ATTACK
      Location:
        - world
        - world_nether
        - world_the_end
      Blocks:
        GRASS_BLOCK:
          Offset: -1
          Ignore:
            Machines:
              Offset: 0
              List:
                - GRASS
      List:
        - ZOMBIE
      Ignore-List: []
      MythicMobs-List: []
      MythicMobs-Ignore-List: []
```
* **Enable** -  Default is true.
* **No-Player-Range** - If the creature is close to the player, it will not kill creature or skip the duration of damage.
* **Action**
  * **Damage** - The damage will change to "0".
  * **Damage-Percent** - The damage will change to "0.0".
* **Location** - Location of the world. More information on page "[Location](https://github.com/momoservertw/EntityPlus/wiki/Location)".
* **Blocks** - Blocks near the location. More information on page "[Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)".  
* **List** - The list of [creature type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). It will affect to every creatures, if you set this option to "[]". You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
* **Ignore-List** - The creature in the list will not be damaged or killed.  
* **MythicMobs-List** - The type of [MythicMobs](https://mythicmobs.net/index.php).  
* **Ignore-List** - The [MythicMobs](https://mythicmobs.net/index.php) in the list will not be damaged or killed.  
***
## Other examples
### 1. Fast-Kill
Kill dying creatures directly and save CPU performance.
It will not execute kill action if there is player nearby.
```
    Fast-Kill:
      Enable: true
      No-Player-Range: 10
      Kill: true
      Reasons:
        - CRAMMING
        - DRYOUT
```
### 2. Fast-Kill-HatFloor
```
    Fast-Kill-HatFloor:
      Enable: true
      No-Player-Range: 10
      Kill: true
      Reasons:
        - HOT_FLOOR
      Blocks:
        MAGMA_BLOCK:
          Offset: -1
          Reasons:
            - HOT_FLOOR
          Ignore:
            Machines:
              Offset: 0
              List:
                - Item-Machines
```
### 3. Fast-Kill-WitherRose
```
    Fast-Kill-WitherRose:
      Enable: true
      No-Player-Range: 5
      Kill: true
      Reasons:
        - WITHER
      Blocks:
        - WitherRose
```
### 4. End-Portal-Duplicate
It will prevent creature from dying if the creature is nearby the block end_portal.
```
    End-Portal-Duplicate:
      Enable: true
      Health: "<= 5"
      Damage: ">= 5"
      Kill: true
      No-Player-Range: 10
      Modified-Damage: 0
      Blocks:
        END_PORTAL:
          Range:
            X: 3
            Y: 5
            Z: 3
      List:
        - ChestedHorse
```
## 5. Ex-Cerberus
Wolf will not get hurt by fire and lava.
```
    Ex-Cerberus:
      Enable: false
      Modified-Damage: 0
      Reasons:
        - HOT_FLOOR
        - FIRE
        - FIRE_TICK
        - LAVA
      List:
        - WOLF
      Location:
        - underworld
```
```
    Ex-Options:
      Enable: false
      Modified-Damage: 0
      Modified-Damage-Percent: 0.1
      Reasons: []
      Ignore-Reasons: []
      MythicMobs-List: []
      MythicMobs-Ignore-List: []
      Blocks:
        LAVA:
          Range:
            X: 3
            Y: 5
            Z: 3
        MAGMA_BLOCK:
          Offset: 0
        Ignore:
          In_blocks:
            Offset: 0
            List:
              - WATER
              - STONE_PRESSURE_PLATE
              - OAK_PRESSURE_PLATE
              - BIRCH_PRESSURE_PLATE
              - SPRUCE_PRESSURE_PLATE
              - ACACIA_PRESSURE_PLATE
              - JUNGLE_PRESSURE_PLATE
              - DARK_OAK_PRESSURE_PLATE
              - STRING
```