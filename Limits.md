Prevent spawning creatures if there are too many creatures nearby the spawn location.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
> If you have Residence, you can add custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
***
## Settings
```
Settings:
  AFK: true
  Bypass:
    Residnece-Flag: true
```
* **AFK** - Change the limit amount and spawn chance when the nearby players are all AFK.
* **Bypass**
  * **Residnece-Flag:** - Add custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
## Groups
```
Wolf:
  Enable: true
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
**Necessary:**
* **Amount** - The limit creature amount nearby the spawn location.  
* **Search** - The Searching range form the spawn location.  

**Optional:**
* **Enable** - Default is "true".  
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures. Default is "0".  
* **AFK**  
  * **Enable** -  Need plugin: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/). Set the low creature spawn chance if all nearby players are AFK.  
`Bypass permission: entityplus.bypass.spawnlimit.afk`  
  * **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel spawn every excess creatures.  
  * **Amount** - The maximum creature amount near the spawn location. If you set this option to "0", it will purge every creatures in this entity group when execute the purge feature.  
***