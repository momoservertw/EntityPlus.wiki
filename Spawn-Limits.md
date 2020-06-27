If there are too many creatures over the spawn location, it will prevent spawning creatures.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
> If you have Residence, you can add custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
**Index:**  
- [Settings](#Settings)
- [Control](#Control)
***
## Settings
```
Settings:
  AFK: true
  Residnece-Flag: true
```
* **AFK** - 
* **Residnece-Flag:** - Add custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
## Control
```
Wolf:
  Enable: false
  Types:
    - WOLF
  Priority: 3
  Chance: 0
  Amount: 5
  Search:
    X: 8
    Z: 8
    Y: 5
  AFK:
    Enable: true
    Chance: 0
    Amount: 0
```
* **Enable** - Default is "true".

* **Priority** - The priority for checking the same creature. The highest entity group will be select. Default is "0"  

| Priority (recommend) | Description |  
| --- | --- |  
| 0 | 【Lowest】 All creatures. |  
| 1 | 【Low】 Animals/monsters... |  
| 2 | 【High】 Groups. |  
| 3 | 【Highest】One creature. |  

* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures. Default is "0".  
* **Amount** - The limit creature amount near the spawn location.  
* **Max-Amount** - The maximum creature amount near the spawn location.  
* **Search** - The Searching range form the center.  
* **AFK**
  * **Enable** -  Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/). Set the low creature spawn chance if all nearby players are AFK.  
`Bypass permission: entityplus.bypass.spawnlimit.afk`  
  * **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures.  
  * **Amount** - The maximum creature amount near the spawn location. If you set this option to "0", it will purge every creatures in this entity group when execute the purge feature.  
***