Purge the creatures nearby when a player is afk.
This feature only affect to creatures.  
Need plugin: CMI  
> If you have Residence, you can add custom flag "**spawnbypass**" to make the area bypass this feature.  
***
**Index:**  
- [AFK Auto Clean](#AFK-Auto-Clean)
- [AFK](#AFK)
***
## Purge
If the player enters AFK, those creatures near him will be check and purge.  
> Player bypass permission: **entityplus.bypass.purge.afk**  
```
Purge:
  Enable: true
  Check:
    Schedule:
     Enable: false
     Interval: 60
  Ignore:
    Named: true
    Tamed: true
    With-Saddle: true
    Baby-Animals: false
    Equipped: false
    Pickup-Equipped: true
```
* **Check**
  * **Schedule**
    * **Enable** - It will automatic check all creatures in the AFK list which near AFK players every 30 minutes.  
    * **Interval** -  How many seconds will be checked for nearby creatures.
* **Ignore** - The creatures with these conditions will not be purged.

Condition | Description
--- | ---
Named | Has custom name.
Tamed | Has tamed by player.
With-Saddle | Has saddle on it.
Baby-Animals | Is a baby animal.
Equipped | Has equipment or holding an item.
Pickup-Equipped | Has equipment or holding an item that from the ground.
***