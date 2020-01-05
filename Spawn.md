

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

***
# **Location**
```
Worlds:
  world:
    X: 1000
    Y: ">= 80"
    Z: "-1000 ~ 1000"
  world_nether:
    "!X": 1000
    "!Z": 1000
  world_the_end:
    R: 1000
  world_custom: []
```
## **Coordinate**
> By default, it will check all coordinates in config.
> If one of them are match, it will cancel the spawn event immediately.
> It means there has not any entity which location match X or Y or Z.
*** X**
*** Y**
*** Z**
*** R**

> Adding "!" in front of any coordinate will check the opposite coordinate range.
> For example, if X is ">= 80", it will check "< 80".
> And you need to bracket up the coordinate if you use it.
*** "!X"**
*** "!Y"**
*** "!Z"**
*** "!R"**
*** "!XYZ"...**

> "XZ: > 100". It means that X "> 100" or Z "> 100".
*** XYZ**
*** XZ**
*** XY**
*** YZ**

***
## **Range format**
**X: "1000"**
> Location "-1000" to "1000".  

**X: ">= 80"**
> Support operator: >, <, =, >=, <=, ==  

**X: "-1000 ~ 1000"**
> Location "-1000" to "1000".  

**R: 1000**  
> Radius: 1000  Center: "0, 0"

**R: "1000 100 100"**
> Radius: 1000  Center: "100, 100"

**R: "1000 100 80 100"**
> Radius: 1000  Center: "100, 80, 100"


# **Blocks format**
```
  Blocks:
    LAVA:
      Range:
        X: 3
        Y: 5
        Z: 3
    MAGMA_BLOCK:
      Offset: 0
      Ignore:
        In_blocks:
          Offset: 0
          List:
            - WATER
            - STONE_PRESSURE_PLATE
            - OAK_PRESSURE_PLATE
            - BIRCH_PRESSURE_PLATE
            - SPRUCE_PRESSURE_PLATE
            - ACACIA_PRESSURE_PLATE
            - JUNGLE_PRESSURE_PLATE
            - DARK_OAK_PRESSURE_PLATE
            - STRING
```
```
# It will check if there is matching material in the nearby area.
Range:
  X: 3
  Y: 5
  Z: 3
```
```
# The relative Y value of the block. For example, "0" in the block and "-1" on the block and "2" below the block.
Offset: 0
```