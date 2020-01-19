Control entity spawn chance and conditions.
***
**Index:**  
- [Simple example](#Simple-example)
- [Advanced example](#Advanced-example)
***
## Basic example
```
WOLF:
  Chance: 0.3
```
* **EntityType** - The entity is "WOLF".  
`https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html`
* **Chance** - The chance of the entity will spawn if the following condition is true.
***
## Simple example
```
WOLF:
  Enable: true
  Chance: 0.3
  Reason: NATURAL
  Biome: DESERT
  Water: false
  Day: false
  Worlds:
    - world
    - world_nether
    - world_the_end
```
* **Enable** - Default is true.
* **Reason** - The spawn reason.  
`https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html`  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`If you have MythicMobs, the "CUSTOM" reason does not work.`
* **Biome** - The spawn biome.
* **Water** - The spawn location is in the water or air.
* **Day** - The time is day or night.
* **Wolds** - The spawn worlds.
***
## Advanced example
```
    WOLF:
      Enable: false
      # You can add unlimited groups to check difference conditions.
      Groups:
        # The group name. You can set any name you want.
        1:
          Chance: 0
          Reason: NATURAL
          Biome: DESERT
          Water: true
          Day: false
          Worlds:
            world:
              X: 1000
              Y: ">= 80"
              Z: "-1000 ~ 1000"
        2:
          Chance: 0
          Reason: SPAWNER
          Worlds:
            world:
              "!X": 1000
              "!Z": 1000
            world_nether: []
        3:
          Chance: 0
          Reason: SPAWNER_EGG
          Worlds:
            world_the_end:
              R: 1000
          Blocks:
            STONE:
              Range:
                X: 3
                Y: 5
                Z: 3
            DIRT:
              Offset: -1
            GLASS:
              Range:
                Y: 1
              Ignore:
                Machines:
                  Offset: 0
                  List:
                    - Item-Machines
```
* **Worlds** - Location of the world. More information on page "[Location](https://github.com/momoservertw/EntityPlus/wiki/Location)".
* **Blocks** - Blocks near the location. More information on page "[Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)".