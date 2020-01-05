

***
> 

> Simple example.
```
WOLF:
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
* **WOLF** - The entity type.  
`https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html`
* **Chance** - The chance of the entity will spawn if the following condition is true.
* **Reason** - The spawn reason is "NATURAL".  
`https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html`  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`If you have MythicMobs, the "CUSTOM" reason does not work.`
* **Biome** - The spawn biome is "DESERT".
* **Water** - The spawn location is not in water. In other words, it is spawn in the air.
* **Day** - The time is night.
* **Wolds** - The spawn world is "world", "world_nether", or "world_the_end".
  
***

> Advanced example.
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
```
* **Enable** - Default is true.
* **Worlds** - Location format of the world. You can find the detail information in "Location" page.