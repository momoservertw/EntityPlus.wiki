Control entity spawn chance and conditions.
***
**Index:**  
- [Basic example](#Basic-example)
- [Simple example](#Simple-example)
- [Advanced example](#Advanced-example)
- [Other examples](#Other-examples)
  - [Fast-Kill](#1-Fast-Kill) 
  - [Fast-Kill-HatFloor](#2-Fast-Kill-HatFloor)
  - [Fast-Kill-WitherRose](#3-Fast-Kill-WitherRose)
  - [End-Portal-Duplicate](#4-End-Portal-Duplicate)
  - [Ex-Cerberus](#5-Ex-Cerberus)
***
## Basic example
Set all damage to 0 to all creatures.
```
No-Damage:
  Action:
    Damage: 0
```
* **Fast-Kill-Wither** - The group name.
* **Action**
  * **Kill** - If the conditions are match, the creature will be killed.
  * **Damage** - Change the damage to "1".
  * **Damage-Rate** - Change the damage to "0.1".
***
## Simple example
Kill a zombie if it hurt by wither effect.
```
Fast-Kill-Wither:
  Reasons:
    - WITHER
  Action:
    Kill: true
  List:
    - ZOMBIE
```
* **Fast-Kill-Wither** - The group name.
* **Reason** - The type of damage [reason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html#BLOCK_EXPLOSION).
* **Action**
  * **Kill** - If the conditions are match, the creature will be killed.
  * **Damage** - Change the damage to "1".
  * **Damage-Rate** - Change the damage to "0.1".
* **List** - The list of [creature types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
***
## Advanced example
Set zombie damage to 0 if it attacked by another entity on the grass block.  
And it will not affect nearby players in 10 blocks.
```
No-Damage:
  Enable: true
  No-Player-Range: 10
  Reasons:
    - ENTITY_ATTACK
  Action:
    Damage: 0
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
* **Location** - Location of the world. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
* **Blocks** - Stand on a grass block. More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
* **List** - The list of [creature types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). It will affect to every creatures, if you set this option to "[]". You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)  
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
  Action:
    Damage: 0
  Blocks:
    END_PORTAL:
      Range:
        X: 3
        Y: 5
        Z: 3
  Location:
    - world
    - world_nether
  List:
    - ChestedHorse
```
### 5. Cerberus
Wolf will not get hurt by fire and lava.
```
Cerberus:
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
***