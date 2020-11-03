To control entities' damage or kill the dying creatures immediately to save resource.
***
**Index:**  
- [Settings](Settings)
- [Starting](#Starting)
- [Examples](#Examples)
  - [1. Fast-Kill](#1-Fast-Kill) 
  - [2. Fast-Kill-WitherRose](#2-Fast-Kill-WitherRose)
  - [3. Cerberus](#3-Cerberus)
***
# Settings
```
Settings:
  Features:
    Bypass:
      Residence-Flag: true
```
* **Features**
  * **Bypass**
    * **Residence-Flag** - Custom Residence flag "damagebypass" to bypass the features.
***
# Starting
> 1. Zombie
> 2. Priority: 3 (Check before priority "2")
> 3. Damage by fire.
> 4. In air.
> 5. In desert.
> 6. At night.
> 7. Worlds: world, world_nether, world_the_end
> 8. Damage: >1
> 9. Action: kill
> 10. Ignore: Sunburn, Player-Nearby: 10 (blocks)
```
Kill_Fire_Zombie:
  Enable: false
  Types:
    - ZOMBIE
  Priority: 3
  Reasons:
    - FIRE
  Biomes: 
    - DESERT
  Liquid: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
  Damage: "> 1"
  Action:
    Kill: true
  Ignore:
    Player-Nearby-Range: 10
    Sunburn: true
```
**【Necessary】**  
* **Kill_Fire_Zombie** - The name of this damage group.
* **Types** - The target's entity types.  

| Types | Description |  
| --- | --- |  
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature. |  
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs. |  
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  

* **Action** - Executing the action after damaged.

| Action | Description | Example |
| :---: | --- | --- |
| Kill | To kill the creature immediately. | Kill: true |
| Remove | To remove the creature. | Remove: true |
| Damage | To change the damage. | Damage: 5 |
| Damage-Rate | To change the damage ratio. | Damage-Rate: 0.1 |
| Health | To set the health of creature. | Health: 1 |
| Skip-Duration | To skip the damage duration to save CPU performance. Only for some damage reasons: FIRE, WITHER, POTION | Skip-Duration: true |

**【Optional】**
* **Enable** - Default is "true".  
* **Priority** - The priority for checking the same creature. The highest group will be selected first. Default is "0".  

| Priority (recommend) | Description |
| :---: | --- |
| 0 | 【Lowest】 All creatures. |
| 1 | 【Low】 Animals/monsters... |
| 2 | 【High】 Groups. |
| 3 | 【Highest】 A creature. |

* **Reasons** - The [damage reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) of creatures.  
`Common reasons: FALL, FIRE, WITHER, POTION`  
* **Ignore-Reasons** - The ignore damage reasons of the creature. It will check before the option "Reasons".  
* **Biomes** - The [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html) of creatures.  
* **Ignore-Biomes** - The ignore spawn biomes of the creature. It will check before the option "Biomes".  
* **Liquid** - The spawn location is in the liquid(water/lava) or not.  
* **Day** - The world time is day or night.  
* **Location** - The enable worlds.  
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
***
# Examples
### 1. Skip-Duration
Skip the damage duration and save the CPU resource.
```
Skip-Duration:
  Enable: false
  Priority: 2
  Types:
    - NormalMobs
  Reasons:
    - Fire
    - Wither
    - Poison
  Action:
    Skip-Duration: true
  Ignore:
    Player-Nearby-Range: 10
    Sunburn: true
```
### 2. Fast Kill
Kill dying creatures directly and save CPU performance.
```
Fast-Kill:
  Enable: false
  Reasons:
    - CRAMMING
    - DRYOUT
  Action:
    Kill: true
  Ignore:
    Player-Nearby-Range: 10
```
***
### 3. Fast Kill WitherRose
```
Fast-Kill-WitherRose:
  Enable: false
  Reasons:
    - WITHER
  Blocks:
    - InWitherRose
  Action:
    Kill: true
  Ignore:
    Player-Nearby-Range: 10
```
***
### 4. Cerberus
Wolf in "underworld" will not get hurt by fire and lava.
```
Cerberus:
  Enable: false
  Types:
    - WOLF
  Reasons:
    - HOT_FLOOR
    - FIRE
    - FIRE_TICK
    - LAVA
  Location:
    - underworld
  Action:
    Damage: 0
```
***