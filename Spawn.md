Control entities spawn and conditions.
> If you have Residence, you can add custom flag "**spawntypebypass**" to make the area bypass this feature.  
***
**Index:**  
- [Settings](#Settings)
- [Basic Example](#Basic-Example)
- [Simple Example](#Simple-Example)
- [Advanced Example](#Advanced-Example)
- [Custom Groups Example](#Custom-Groups-Example)
- [Spawn Limit Example](#Spawn-Limit-Example)
- [Other Examples](#Other-Examples)
***
## Settings
```
Spawn:
  Enable: false
  Settings:
    Features:
      Custom-Groups: true
      Limit:
        Enable: true
        AFK: true
        Residnece-Flag: true
```
* **Features**
  * **Limit**
    * **Enable** - Limits the creature amount. More information: [Spawn limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn#spawn-limit-example)
    * **AFK** - Limits the creature amount when player is AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)
    * **Purge** - Purge the creatures that exceeded the limit amount. You need add "Purge: true" in the "Limit" settings.
***
## Basic Example
```
Spawn:
  Control:
    Wolf:
      Types: WOLF
      Chance: 0
```
* **Wolf** - The group name.
* **WOLF** - The target's [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).
* **Chance** - The chance of the entity will spawn.
***
## Simple Example
```
Wolf:
  Enable: false
  Types: 
    - WOLF
  Priority: 3
  Chance: 0.2
  Reasons:
    - NATURAL
  Biomes: 
    - DESERT
  Water: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
```
* **Enable** - Default is true.
* **Priority** - The priority for checking the same entity. The highest one will be select. Default value: "0"  
`Recommend: "0" creatures, "1" animals/monsters..., "2" custom groups, "3" single entity`
* **Reasons** - The [spawn reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) of the entity.  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`If you have MythicMobs, the "CUSTOM" reason does not work.`  
* **Ignore-Reasons** - The ignore spawn reasons of the entity.  
* **Biomes** - The [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html) of thee entity.
* **Water** - The spawn location is in the water or on the air.
* **Day** - The world time is day or night.
* **Location** - The enable worlds.
***
## Advanced Example
You can add unlimited groups to check difference conditions.
```
Wolf:
  Enable: false
  Priority: 3
  Types: 
    - WOLF
  Chance: 0
  Reasons: 
    - NATURAL
    - SPAWNER
  Biomes: 
    - DESERT
    - FOREST
  Water: false
  Day: false
  Location:
    world:
      X: 1000
      Y: ">= 80"
      Z: "-1000 ~ 1000"
  Blocks:
    Wood:
      Types:
        - ACACIA_WOOD
        - BIRCH_WOOD
        - DARK_OAK_WOOD
        - JUNGLE_WOOD
        - OAK_WOOD
        - SPRUCE_WOOD
    Stone:
      Types:
        - STONE
      Search:
        S: 3
        Y: 5
      Ignore:
        - Item-Machines
```
* **Location** - Location of the world. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
* **Blocks** - Blocks near the location. More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
***
## Custom Groups Example
```
WaterMobs:
  Types: WaterMobs
  Priority: 2
  Chance: 0.3
```
* **WaterMobs** - You can set the entity type from groups.yml. More information: [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
***
## Spawn Limit Example
```
NormalMobs:
  Enable: true
  Types: 
    - NormalMobs
  Priority: 2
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
    Search:
      S: 8
      Y: 5
    List: []
    Ignore-List: []
    MythicMobs-List: []
    MythicMobs-Ignore-List: []
  AFK-Limit:
    Enable: false
    Purge: true
    Chance: 0
    Amount: 0
```
### Limit
If there are too many creatures over the spawn location, it will prevent spawning creatures.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".  
* **Purge** - Purge the creatures if there are too many creatures. More information: https://github.com/momoservertw/EntityPlus/wiki/Purge
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures.
* **Amount** - The maximum creature amount near the spawn location.
* **List** - The list of creatures will be calculated. Remove this group to calculate all creatures.  
* **Ignore-List** - The ignore list of creatures. It will not count in the limit amount.  
* **MythicMobs-List** - The list of MythicMobs will be calculated. Remove this group to calculate all MythicMobs.  
* **MythicMobs-Ignore-List** - The ignore list of MythicMobs. It will not count in the limit amount. 
* **Search** - The Searching range form the center.  

| Search | Description |  
| --- | --- |  
| X: 3 | "3" blocks on both sides of the center. |  
| X: 0 | At the same coordinate. It is the default value if you don't add the coordinate settings. |  
| R: 3 | The radius (round) of the center is within "3" blocks. It will  override the "X" and "Z" settings. |  
| S: 3 | The radius (squared) of the center is within "3" blocks. It will  override the "X" and "Z" settings. | 
| V: 1 | At the vertical of the center. (ex. 1: On the block, 0: In the block, -1: Below the block) It will override the "Y" settings. |  
### AFK-Limit
Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).  
Set the low creature spawn chance if all nearby players are AFK.  
> Bypass permission: **entityplus.bypass.spawnlimit.afk**
* **Purge** - Purge the creatures if there are too many creatures.
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures.  
* **Amount** - The maximum creature amount near the spawn location. If you set this option to "0", it will purge every creatures in this entity group when execute the purge feature.  
***
## Other Examples
### 1. WaterMobs
Reduce the spawn rate of water mobs like fishs.
Does not affect players pour out the fish bucket.  
```
WaterMobs:
  Types: WaterMobs
  Priority: 2
  Chance: 0.2
  Reasons: NATURAL
```
### 2. Iron_Golem
Reduce the spawn rate of Iron_Golem when zombie invasion village.  
Does not affect players creating iron puppets.  
```
Iron_Golem:
  Enable: false
  Types: IRON_GOLEM
  Priority: 3
  Chance: 0.3
  Reasons: VILLAGE_DEFENSE
```
### 3. Pig_Zombie
Reduce the spawn rate of Pig_Zombie when they through the nether portal.  
Does not affect the spawn rate of natural pig zombies. 
```
Pig_Zombie:
  Enable: false
  Types:  PIG_ZOMBIE
  Priority: 3
  Chance: 0.5
  Reasons: NETHER_PORTAL
```
### 4. Wither_Skeleton
It will only has 10% chance if a wither_skeleton spawn in wither_rose  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks), [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
```
Wither_Skeleton:
  Enable: false
  Types:  WITHER_SKELETON
  Priority: 3
  Chance: 0.1
  Reasons: NATURAL
  Blocks: inWitherRose
```
### 5. No husk nearby water
It will prevent husk spawns nearby water.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
```
No_Water_Husk:
  Enable: false
  Types: HUSK
  Priority: 3
  Chance: 0
  Reasons: NATURAL
  Blocks:
    Water:
      Types:
        - WATER
      Search:
        S: 10
        Y: 5
```