This feature only affect to creatures.  
If you have Residence, you can add custom flag "spawnlimitbypass" to bypass this feature.
***
**Index:**  
- [AFK Auto Clean](#AFK-Auto-Clean)
- [AFK](#AFK)
***
## AFK Auto Clean
It will automatic check and purge all creatures in the AFK list which near AFK players every 30 minutes.
```
AFK-Auto-Clean:
  Enable: false
  Interval: 30
```
* **Interval** - How many minutes will be checked for nearby creatures.
***
## AFK
Need plugin: CMI  
If the player enters AFK, those creatures near him will be check and purge.  
Bypass permission: entityplus.bypass.purge.afk  
```
AFK:
  Enable: false
  Chance: 1
  Ignore:
    Named: true
    Tamed: true
    With-Saddle: true
    Baby-Animals: false
    Equipped: false
    Pickup-Equipped: true
  Reasons: []
  Worlds: []
  List-Enable: true
  List:
    - NormalMobs
```
* **Chance** - The chance of each creature will be purged. Set "1" to purge all creatures.
* **Ignore** - The creatures with these conditions will not be purged.

Condition | Description
--- | ---
Named | Has custom name.
Tamed | Has tamed by player.
With-Saddle | Has saddle on it.
Baby-Animals | Is a baby animal.
Equipped | Has equipment or holding an item.
Pickup-Equipped | Has equipment or holding an item that from the ground.

* **Reasons** - The type of entity [spawn season](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html).  
* **Worlds** - The world of entity stay.
* **List-Enable** - Check the creature list. If you disable this setting, it will affect all creatures.
* **List** - The [creature type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) in the list will be purged. You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)

## MythicMobs-AFK
Need plugin: CMI, MythicMobs  
The option "Reasons" does not work here.
```
MythicMobs-AFK:
  Enable: false
  Chance: 1
  Ignore:
    Named: true
    Tamed: true
    With-Saddle: true
    Baby-Animals: false
    Equipped: false
    Pickup-Equipped: true
  Worlds: []
  List-Enable: true
  List: []
```
***