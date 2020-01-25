Limit the number of creatures when it spawns.
This feature only affect to creatures.  
> If you have Residence, you can add custom flag "**spawnlimitbypass**" to let the area bypass this feature.
***
**Index:**  
- [Range](#Range)
- [AFK](#AFK)
***
## Range
If there are too many creatures over the spawn location, it will prevent spawning creatures. This setting can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".  
```
Range:
  Enable: false
  Max-Amount: 5
  Chance: 0
  Range:
    X: 8
    Y: 5
    Z: 8
  Reasons: []
  Ignore-Reasons:
    - SPAWNER_EGG
  Worlds: []
  Ignore-Worlds: []
  List:
    - Monsters
    - VILLAGER
    - IRON_GOLEM
    - BAT
  Ignore-List: []
  MythicMobs-List: []
  MythicMobs-Ignore-List: []
```
* **Max-Amount** - The maximum creature amount near the spawn location.
* **Chance** - The chance of the entity will spawn if the creature amount over the Max_Amount. Set "0" to cancel spawn every excess entities.
* **Range** - The checking range of the spawn location.
* **Reasons** - The type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
* **Ignore-Reasons** - The ignore type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
* **Worlds** - The world of entity stay. It will affect to every worlds, if you set this option to "[]".
* **Ignore-Worlds** - The world of entity stay will not be purged.
* **List** - The [creature type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) in the list will be limited. You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
* **Ignore-List** - The creature in the list will not be count in Max-Amount.   
* **MythicMobs-List** - The type of [MythicMobs](https://mythicmobs.net/index.php).  
* **Ignore-List** - The [MythicMobs](https://mythicmobs.net/index.php) in the list will not be count in Max-Amount.   
***
## AFK
This feature need [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/). If player is AFK, it will reduce entities' spawn chance.  
> Bypass permission: **entityplus.bypass.spawnlimit.afk**
```
AFK:
  Enable: false
  Max-Amount: -1
  Chance: 0
  Reasons: []
  Ignore-Reasons:
    - SPAWNER_EGG
  Worlds: []
  Ignore-Worlds: []
  List:
    - Monsters
    - VILLAGER
    - IRON_GOLEM
    - BAT
  Ignore-List: []
  MythicMobs-List: []
  MythicMobs-Ignore-List: []
```
* **Max-Amount** - It will only reduce the spawn rate if the creature amount exceed the maximum amount near player. Set "-1" to disable this feature.
*** 