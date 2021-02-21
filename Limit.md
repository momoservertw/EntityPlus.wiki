Controlling entities spawn conditions.
***
**Index:**  
- [Settings](#Settings)
***
# Settings
```
Settings:
  Features:
    Bypass:
      Residence-Flag: false
  Purge:
    Enable: false
    Check:
      Player-Teleport: true
      Schedule:
        Enable: true
        Interval: 180
    Ignore:
      Named: true
      Named-MythicMobs: false
      Tamed: true
      With-Saddle: true
      Pickup: true
      Baby-Animals: true
      # It will override the entities settings.
      List:
        - WITHER
        - Boss
```
* **Residnece-Flag** - Custom flag "**entitylimitbypass**" to make the area bypass the control of spawn.  
* **Purge**
  * **Check**
    * **Player-Teleport** - When the player teleports to the area, purge the excess creatures.
    * **Schedule**
      * **Enable** - purge 
      * **Interval** - Unit: second
    Ignore:
      Named: true
      Named-MythicMobs: false
      Tamed: true
      With-Saddle: true
      Pickup: true
      Baby-Animals: true
      # It will override the entities settings.
      List:
        - WITHER
        - Boss
***