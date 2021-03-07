Controlling entities spawn conditions.
***
**Index:**  
- [Settings](#Settings)
- [1. Conditions](#2-Conditions)
- [2. Chance](#2-Spawn Chance)  
- [Examples](#Examples)  
***
# Settings
```
Settings:
  Feature:
    Bypass:
      Residnece-Flag: true
```
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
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

### Blocks
Checking the nearby blocks.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  

***
## 2. Spawn Chance  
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