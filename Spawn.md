Controlling entities spawn conditions.
***
**Index:**  
- [Settings](#Settings)
- [Format](#Format)
- [1. Conditions](#2-Conditions)
- [2. Chance](#2-Spawn Chance)  
- [Examples](#Examples)  
***
# Settings
```
Settings:
  Bypass:
    Residnece-Flag: true
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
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