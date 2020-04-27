Limit the number of creatures when it spawns.
> If you have Residence, you can add custom flag "**spawnlimitbypass**" to let the area bypass this feature.
***
**Index:**  
- [Limit](#Limit)
- [AFK-Limit](#AFK-Limit)
***
## Limit
If there are too many creatures over the spawn location, it will prevent spawning creatures. It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".  
```
Limit:
  Enable: false
  Purge: true
  Chance: 0
  Amount: 5
  Range:
    X: 8
    Y: 5
    Z: 8
```
* **Purge** - Purge the creatures if there are too many creatures when loading the map. More information: https://github.com/momoservertw/EntityPlus/wiki/Purge
* **Chance** - The chance of spawn creatures if the creature amount over the Max_Amount. Set "0" to cancel spawn every excess creatures.
* **Max-Amount** - The maximum amount near the spawn location.
* **Range** - The checking range of the spawn location. 
***
## AFK-Limit
Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).  
If player is AFK, it will reduce creatures' spawn chance.
> Bypass permission: **entityplus.bypass.spawnlimit.afk**
```
AFK-Limit:
  Enable: false
  Purge: true
  Chance: 0
  Amount: 0
  Range:
    X: 8
    Y: 5
    Z: 8
```
*** 