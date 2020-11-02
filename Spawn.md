Control entities spawn conditions. 
> If you have Residence, you can add custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
**Index:**  
- [Settings](#Settings)
- [Limit](#Limit)
  - [Settings](#Settings)
  - [Groups](#Groups)
***
## Settings
```
Settings:
  Feature:
    MythicMobs: true
    Bypass:
      Residnece-Flag: true
```
* **MythicMobs** - Control [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) spawn and conditions.  
* **Bypass**
  * **Residnece-Flag** - Custom flag "**spawnbypass**" to make the area bypass the control of spawn.  
***
## Limit
Prevent spawning new creatures if there are too many creatures nearby the location.  
It can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
### Settings
```
Settings:
  Features:
    AFK: true
```
* **AFK** - Change the limit amount and spawn chance when the nearby players are all AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)
> Bypass permission: entityplus.bypass.spawnlimit.afk
***
### Groups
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
**【Necessary】**
* **Amount** - The limit creature amount nearby the spawn location.  
* **Search** - The Searching range form the spawn location.  

**【Optional】**
* **Enable** - Default is "true".  
* **Chance** - The chance of spawn creatures if the creature amount over the "Amount". Set "0" to cancel the spawn event. Default is "0".  
* **AFK**  
  * **Enable** -  Set the low creature spawn chance if all nearby players are AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).  
`Bypass permission: entityplus.bypass.spawnlimit.afk`  
***