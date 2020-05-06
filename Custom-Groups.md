Customize groups in "group.yml" to make configuration more streamlined.  
You need to enable the option "Custom-Groups" in config.yml.
***
**Index:**  
- [Location](#World-list-Example)
- [Blocks](#Area-Example)
- [Materials](#Materials)
- [Entities](#Entities)
- [MythicMobs](#MythicMobs)
***
## Location
To specify some locations. Support radius and comparison operators.  
More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
```
Location:
  NormalWorlds:
    Worlds:
      - world
  NetherWorlds:
    Worlds:
      - world_nether
  EndWorlds:
    Worlds:
      - world_the_end
  NormalBorder:
    Worlds:
      - world
    Area:
      S: 10000
```
***
## Blocks
Checking the blocks near the location.  
More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)  
```
Blocks:
  # When creatures spawn in wither_rose.
  WitherRose:
    Types:
      - WITHER_ROSE:
    Search:
      V: 0
  Monument:
    Types:
      - PRISMARINE
      - DARK_PRISMARINE
      - PRISMARINE_BRICKS
    Search:
      S: 5
      Y: 5
```
***
## Materials
More information: [Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
```
Materials:
  ItemMachines:
    - STONE_PRESSURE_PLATE
    - OAK_PRESSURE_PLATE
    - BIRCH_PRESSURE_PLATE
    - SPRUCE_PRESSURE_PLATE
    - ACACIA_PRESSURE_PLATE
    - JUNGLE_PRESSURE_PLATE
    - DARK_OAK_PRESSURE_PLATE
    - STRING
```
***
## Entities
More information: [Entities](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)
```
Entities:
  Monsters:
    - BLAZE
    - CAVE_SPIDER
    - CREEPER
    - DROWNED
    - ELDER_GUARDIAN
    - ENDERMAN
    - ENDERMITE
    - EVOKER
    - GIANT
    - GUARDIAN
    - HUSK
    - ILLUSIONER
    - MAGMA_CUBE
    - PHANTOM
    - PIG_ZOMBIE
    - PILLAGER
    - RAVAGER
    - SILVERFISH
    - SLIME
    - SKELETON
    - SPIDER
    - STRAY
    - VEX
    - VINDICATOR
    - WITCH
    - WITHER
    - WITHER_SKELETON
    - ZOMBIE
    - ZOMBIE_VILLAGER
  NormalMobs:
    - BLAZE
    - CAVE_SPIDER
    - CREEPER
    - DROWNED
    - ENDERMAN
    - HUSK
    - MAGMA_CUBE
    - PHANTOM
    - PIG_ZOMBIE
    - PILLAGER
    - SILVERFISH
    - SLIME
    - SKELETON
    - SPIDER
    - STRAY
    - WITCH
    - WITHER
    - WITHER_SKELETON
    - ZOMBIE
    - ZOMBIE_VILLAGER
  Animals:
    - BEE
    - CAT
    - CHICKEN
    - COW
    - DONKEY
    - FOX
    - HORSE
    - LLAMA
    - MULE
    - MUSHROOM_COW
    - OCELOT
    - PANDA
    - PARROT
    - PIG
    - POLAR_BEAR
    - RABBIT
    - SHEEP
    - SKELETON_HORSE
    - TRADER_LLAMA
    - TURTLE
    - WOLF
    - ZOMBIE_HORSE
  BreedableMobs:
    - CHICKEN
    - COW
    - HORSE
    - LLAMA
    - MULE
    - MUSHROOM_COW
    - OCELOT
    - PIG
    - RABBIT
    - SHEEP
  Others:
    - SNOWMAN
    - IRON_GOLEM
    - VILLAGER
    - BAT
  UselessMobs:
    - COD
    - PUFFERFISH
    - SALMON
    - TROPICAL_FISH
    - BAT
  WaterMobs:
    - SQUID
    - COD
    - DOLPHIN
    - PUFFERFISH
    - SALMON
    - TROPICAL_FISH
  Pets:
    - CAT
    - OCELOT
    - PARROT
    - WOLF
  ChestedHorse:
    - DONKEY
    - HORSE
    - MULE
    - SKELETON_HORSE
    - ZOMBIE_HORSE
    - LLAMA
    - TRADER_LLAMA
    - FOX
```
***
## MythicMobs
More information: [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)
```
MythicMobs:
  MythicMobsEx:
    - SkeletonKing
    - SkeletalKnight
```
***