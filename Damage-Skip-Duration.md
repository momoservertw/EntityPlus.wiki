This feature only affect to creatures.  
> If you have Residence, you can add custom flag "fastdamagebypass" to bypass this feature in certain residences.
***
```
Damage-Skip-Duration:
  Enable: false
  No-Player-Range: 10
  Fire:
    Enable: true
    Ignore-Sunburn: true
  Wither:
    Enable: true
  Poison:
    Enable: true
  List: []
  Ignore-List: []
  MythicMobs-List: []
  MythicMobs-Ignore-List: []
  Worlds:
    - world
    - world_nether
    - world_the_end
  Ignore-World: []
```
* **No-Player-Range** - If the creature is close to the player, it will not kill creature or skip the duration of damage.
* **Ignore-Sunburn** - The creature like zombie and skeleton will not be burning if it stay bellow the sun.
* **List** - The list of [creature type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). If you set this option to "[]", it will affect to every creatures. You can set the entity type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
``
* **Ignore-List** - The creature in the ignore list will not be count in Max-Amount. It only works if the option "List" is empty.
* **MythicMobs-List** - The list of MythicMobs.
* **MythicMobs-Ignore-List** - The MythicMobs in the ignore list will not be count in Max-Amount. It only works if the option "List" is empty.
* **Worlds** - The world of entity stay. It will affect to every worlds, if you set this option to "[]".
* **Ignore-Worlds** - The world of entity stay will not be purged.
***
