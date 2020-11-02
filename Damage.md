To control entities' damage.
***
**Index:**  
- [Settings](Settings)
- [Damage Skip Duration](#Damage-Skip-Duration)
- [Future](#Future)
  - [Basic example](#Basic-example)
  - [Simple example](#Simple-example)
  - [Advanced example](#Advanced-example)
  - [Other examples](#Other-examples)
    - [Fast-Kill](#1-Fast-Kill) 
    - [Fast-Kill-HatFloor](#2-Fast-Kill-HatFloor)
    - [Fast-Kill-WitherRose](#3-Fast-Kill-WitherRose)
    - [End-Portal-Duplicate](#4-End-Portal-Duplicate)
    - [Cerberus](#5-Cerberus)
***
## Settings
```
Settings:
  No-Player-Range: 10
  Features:
    Bypass:
      Residence-Flag: true
```
* **No-Player-Range** - It will not affected to the creatures near the player.  
* **Features**
  * **Bypass**
    * **Residence-Flag** - Custom Residence flag "damagebypass" to bypass the features.
***
## Skip-Duration
Skip the damage duration and then damage the creature immediately to save CPU performance.
```
Skip-Duration:
  Enable: false
  Groups:
    Fire:
      Enable: true
      Ignore-Sunburn: true
    Wither:
      Enable: true
    Poison:
      Enable: true
  Types:
    - NormalMobs
```
* **Types**
  * **Fire**
    * **Ignore-Sunburn** - The creature like zombie and skeleton will not be burning if it stay bellow the sun.
* **Types** - The target's entity types.  

| Types | Description |  
| --- | --- |  
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature. |  
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs. |  
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  
***
***
## Future
## Basic example
Set all damage to 0 for creatures.
```
Kill-By-Wither:
  Reasons:
    - WITHER
  Action:
    Kill: true
  Types:
    - ZOMBIE
```
* **No-Damage** - The group name.
* **Action** -

| Action | Description | Example |
| :---: | --- | --- |
| Kill | To kill the creature immediately. | Kill: true |
| Remove | To remove the creature. | Remove: true |
| Damage | To change the damage. | Damage: 5 |
| Damage-Rate | To change the damage ratio. | Damage-Rate: 0.1 |
| Health | To set the health of creature. | Health: 1 |
| Skip-Duration | To skip the damage duration. Only for the damage reason: FIRE, WITHER, POTION | Skip-Duration: true |

***
## Simple example
Kill a zombie if it hurt by wither.
```
Kill-By-Wither:
  Reasons:
    - WITHER
  Action:
    Kill: true
  Types:
    - ZOMBIE
```
* **Reason** - The type of damage [reason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html#BLOCK_EXPLOSION).
* **List** - The list of [creature types](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
***
## Advanced example
Set zombie damage to 0 if it attacked by another entity on the grass block.  
And it will not affect nearby players in 10 blocks.
```
No-Entity-Damage:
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
```
Fast-Kill:
  Enable: true
  No-Player-Range: 10
  Action:
    Kill: true
  Reasons:
    - CRAMMING
    - DRYOUT
```
***
### 2. Fast-Kill-HatFloor
```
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
      Reasons:
        - HOT_FLOOR
      Ignore:
        Machines:
          Offset: 0
          List:
            - Item-Machines
```
***
### 3. Fast-Kill-WitherRose
```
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
### 4. End-Portal-Duplicate
Prevent creatures from dying if they are nearby the block end_portal.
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
***
### 5. Cerberus
Wolf will not get hurt by fire and lava.
```
Cerberus:
  Enable: false
  Action:
    Damage: 0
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