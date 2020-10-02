Skip the damage duration and then damage the creature immediately to save CPU performance.
> If you have Residence, you can add custom flag "fastdamagebypass" to bypass this feature in certain residences.
***
```
Damage-Skip-Duration:
  Enable: false
  Settings:
    No-Player-Range: 10
    Features:
      Bypass:
        Residnece-Flag: true
  Types:
    Fire:
      Enable: true
      Ignore-Sunburn: true
    Wither:
      Enable: true
    Poison:
      Enable: true
  Location:
    - world
    - world_nether
    - world_the_end
  List: []
  Ignore-List: []
  MythicMobs-List: []
  MythicMobs-Ignore-List: []
```
* **No-Player-Range** - It will not affected to the creatures near the player.  
* **Types**
  * **Fire**
    * **Ignore-Sunburn** - The creature like zombie and skeleton will not be burning if it stay bellow the sun.
* **Location** - Location of the world. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
* **List** - The list of [creature type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). You can set the creature type from groups.yml. More information is in [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups). If you set this option to "[]", it will affect to every creatures. 
* **Ignore-List** - The creature in the ignore list will not skip the damage duration.
* **MythicMobs-List** - The list of MythicMobs. You can set the creature type from groups.yml.
* **MythicMobs-Ignore-List** - The MythicMobs in the ignore list will not skip the damage duration.
***
