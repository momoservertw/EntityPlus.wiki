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
## General
```
General:
  Settings:
    # The searching players range from a location.
    Nearby-Players-Range: 32
  # To specify specific areas or worlds.
  # More information: https://github.com/momoservertw/EntityPlus/wiki/Location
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
  # Check if there are certain blocks nearby.
  # More information: https://github.com/momoservertw/EntityPlus/wiki/Blocks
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