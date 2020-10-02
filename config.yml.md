**Index:**  
- [General](#General)
- [Entities](#Entities)
  - [Spawn](#Spawn)
  - [Drop](#Drop)
  - [Damage](#Damage)
- [Damage Skip Duration](#Damage-Skip-Duration)
- [Purge](#Purge)
- [Spawner](#Spawner)
***
```
Config-Version: 10
Check-Updates: true
Debugging: false
```
* **Config-Version** - The configuration version. Don't change.
* **Check-Updates** - Check the plugin update when starting the server.
* **Debugging** - Enable the debug mode and show more information.
***
# General
```
General:
  Settings:
    Nearby-Players-Range: 32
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
  Blocks:
    # When creatures spawn in wither_rose.
    InWitherRose:
      Types:
        - WITHER_ROSE
      Search:
        Y: 1
    NearbyMonument:
      Types:
        - PRISMARINE
        - DARK_PRISMARINE
        - PRISMARINE_BRICKS
      Search:
        S: 5
        Y: 5
```
* **Settings**
  * **Nearby-Players-Range** - The searching players range from a location.
* **Location** - Specifying the spawn locations. More information: [Location](https://github.com/momoservertw/EntityPlus/wiki/Location)
* **Blocks** - Check if there are certain blocks nearby. More information: [Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)
***
# Entities
Controlling entities spawn conditions, rewards, and damage.  
More information: [Entities](https://github.com/momoservertw/EntityPlus/wiki/Entities)  

## Spawn
Controlling entities spawn conditions.  
More information: [Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn)  

## Drop
Changing the reward for killing creatures.  
More information: [Drop](https://github.com/momoservertw/EntityPlus/wiki/Drop)  

## Damage
Controlling entities damage.  
More information: [Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)  
***
# Damage Skip Duration
Skipping the damage duration and then damage the creature immediately.  
More information: [Entities](https://github.com/momoservertw/EntityPlus/wiki/Damage-Skip-Duration)  
***
# Purge
Controlling entities amount and save CPU performance.  
More information: [Purge](https://github.com/momoservertw/EntityPlus/wiki/Purge)  
***
# Spawner
Changing the illegal spawner and randomly selecting a new type for it, and then execute the custom command.  
More information: [Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)  
***