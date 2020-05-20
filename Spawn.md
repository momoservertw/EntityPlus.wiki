Control entities spawn amount and conditions.  
***
**Index:**  
- [Configuration](#Configuration)
- [Entities](#Entities)
  - [Basic Example](#Basic-Example)
  - [Simple Example](#Simple-Example)
  - [Location Example](#Location-Example)
  - [Blocks Example](#Blocks-Example)
  - [Spawn Limit Example](#Spawn-Limit-Example)
  - [Other Examples](#Other-Examples)
***
## Configuration
```
Spawn:
  Enable: false
  Settings:
    Features:
      MythicMobs: true
      Limit:
        Enable: true
        AFK: true
        Residnece-Flag: true
```
* **Features**
  * **MythicMobs** - Control MythicMobs spawn and conditions. The "CUSTOM" reason does not work if you have MythicMobs.
  * **Limit**
    * **Enable** - Limits the creature amount. More information: [Spawn limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn#spawn-limit-example)
    * **AFK** - Limits the creature amount when player is AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)
    * **Purge** - Purge the creatures that exceeded the limit amount. You need add "Purge: true" in the "Limit" settings.
***
## Entities
You need to add
> If you have Residence, you can add custom flag "**spawntypebypass**" to make the area bypass the control of spawn.  
  
### Basic Example
```
Entities:
  Wolf:
    Types:
      - WOLF
    Chance: 0
```
* **Wolf** - The name of this group.  
* **Types** - The target's [entity type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). 

| Entity Type | Description |  
| --- | --- |  
| ENTITY_TYPE| The entity type of a creature. |  
| Custom Groups | The groups from groups.yml. More information: [Custom-Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) |  
* **Chance** - The chance of the creature will spawn. Default is "1".
***
### Simple Example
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
* **Enable** - Default is "true".
* **Priority** - The priority for checking the same creature. The highest one will be select. Default is "0"  

| Priority (recommend) | Description |  
| --- | --- |  
| 0 | 【Lowest】 All creatures. |  
| 1 | 【Low】 Animals/monsters... |  
| 2 | 【High】 Groups. |  
| 3 | 【Highest】One creature. |  
* **Reasons** - The [spawn reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) of creatures.  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`The "CUSTOM" reason does not work on spawn MythicMobs.`  
* **Ignore-Reasons** - The ignore spawn reasons of the creature. It will override the option "Reasons".  
* **Biomes** - The [spawn biome](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html) of creatures.  
* **Ignore-Biomes** - The ignore spawn biomes of the creature. It will override the option "Biomes".  
* **Water** - The spawn location is in the water or on the air.  
* **Day** - The world time is day or night.  
* **Location** - The enable worlds.  
***
### Location Example
To specify some locations. Support radius and comparison operators.  
More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
```
Wolf:
  Types: WOLF
  Chance: 0
  Location:
    Normal:
      Worlds:
        - world:
      Area:
        X: 1000
        Y: ">= 80"
        Z: "-1000 ~ 1000"
```
***
### Blocks Example
Checking the blocks near the location.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
```
Wolf:
  Types: WOLF
  Chance: 0
  Blocks:
    Stone:
      Types:
        - STONE
      Search:
        V: 3
        Y: 5
      Ignore:
        - Item-Machines
```
***
### Limit Example
If there are too many creatures over the spawn location, it will prevent spawning creatures.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
#### Basic
```
Wolf:
  Types: WOLF
  Limit:
    Enable: false
    Chance: 0
    Amount: 5
    Search:
      X: 8
      Z: 8
      Y: 5
```
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures. Default is "0".  
* **Amount** - The maximum creature amount near the spawn location.  
* **Search** - The Searching range form the center.  
#### Advanced
```
Wolf:
  Types: WOLF
  Chance: 0.5
  Limit:
    Enable: false
    Purge: true
    Chance: 0
    Amount: 5
    AFK:
      Enable: true
      Chance: 0
      Amount: 0
    Search:
      X: 8
      Z: 8
      Y: 5
    List: []
    Ignore-List: []
    MythicMobs-List: []
    MythicMobs-Ignore-List: []
```
* **Purge** - Purge the creatures if there are too many creatures. More information: [Purge](https://github.com/momoservertw/EntityPlus/wiki/Purge)  
* **List** - The list of creatures will be calculated. Remove this group to calculate all creatures.  
* **Ignore-List** - The ignore list of creatures. It will not count in the limit amount.  
* **MythicMobs-List** - The list of MythicMobs will be calculated. Remove this group to calculate all MythicMobs.  
* **MythicMobs-Ignore-List** - The ignore list of MythicMobs. It will not count in the limit amount.  
* **AFK**
  * **Enable** -  Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/). Set the low creature spawn chance if all nearby players are AFK.  
`Bypass permission: entityplus.bypass.spawnlimit.afk`  
  * **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures.  
  * **Amount** - The maximum creature amount near the spawn location. If you set this option to "0", it will purge every creatures in this entity group when execute the purge feature.  
***
### Other Examples
### 1. WaterMobs
Reduce the spawn rate of water mobs like fishes.
Does not affect players pour out the fish bucket.  
```
WaterMobs:
  Types: WaterMobs
  Priority: 2
  Chance: 0.2
  Reasons: NATURAL
```
#### 2. Iron_Golem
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
#### 3. Pig_Zombie
Reduce the spawn rate of Pig_Zombie when they through the nether portal.  
Does not affect the spawn rate of natural pig zombies. 
```
Pig_Zombie:
  Enable: false
  Types: PIG_ZOMBIE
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
  Blocks:
    - WitherRose
```
* **WitherRose** - The groups from groups.yml. More information: [Custom-Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)