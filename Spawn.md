

***
> 
 
1561561231231 
> Simple example.
```
    PHANTOM:
      # Defalut: true
      Enable: true
      Chance: 0.3
```

```
Spawn:
  Enable: false
  Control:
    PHANTOM:
      # Defalut: true
      Enable: true
      Chance: 0.3
      Reason: NATURAL
    BAT:
      Chance: 0.2
      Reason: NATURAL
    SALMON:
      Chance: 0.2
      Reason: NATURAL
    PUFFERFISH:
      Chance: 0.2
      Reason: NATURAL
    TROPICAL_FISH:
      Chance: 0.2
      Reason: NATURAL
    GUARDIAN:
      Chance: 0.01
      Reason: NATURAL
    IRON_GOLEM:
      Enable: false
      Chance: 0.3
      Reason: VILLAGE_DEFENSE
    PIG_ZOMBIE:
      Enable: false
      Chance: 0.5
      Reason: NETHER_PORTAL
    # If wither_skeleton spawn in wither_rose.
    WITHER_SKELETON:
      Enable: false
      Chance: 0.1
      Reason: NATURAL
      Blocks:
        WITHER_ROSE:
          Offset: 0
    # It will prevent husk spawns nearby water.
    HUSK:
      Enable: false
      Chance: 0
      Reason: NATURAL
      Blocks:
        WATER:
          Range:
            X: 3
            Y: 5
            Z: 3
    # Normal example.
    Example_WOLF:
      Enable: false
      Chance: 0
      Reason: NATURAL
      Biome: DESERT
      Water: true
      Day: false
      Worlds:
        - world
        - world_nether
    # Advanced example.
    Example_WOLF2:
      Enable: false
      Groups:
        1:
          Chance: 0
          Reason: NATURAL
          Biome: DESERT
          Water: true
          Day: false
          Worlds:
            world:
              X: 1000                # 1000 -> -1000 ~ 1000
              Y: ">= 80"           # Support: >, <, =, >=, <=, ==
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
```