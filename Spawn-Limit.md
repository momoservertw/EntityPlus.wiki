If you have Residence, you can add custom flag "spawnlimitbypass" to bypass this feature.
***
**Index:**  
- [Range](#Range)
- [AFK](#AFK)
***
## Range
If there are too many creatures over the spawn location, it will prevent spawning creatures.
This setting can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
```
  Range:
    Enable: false
    Max-Amount: 5
    Chance: 0
    Range:
      X: 8
      Y: 5
      Z: 8
    Ignore-Reasons: []
    Ignore-Worlds: []
    List-Enable: true
    List:
      - NormalMobs
      - VILLAGER
      - IRON_GOLEM
    # The creature will not be count in Max-Amount.
    Ignore-List: []
    MythicMobs-List-Enable: true
    MythicMobs-List: []
    MythicMobs-Ignore-List: []
  # Need plugin: CMI
  # If player is AFK, it will reduce entities' spawn chance.
  # Bypass permission: entityplus.bypass.spawnlimit.afk
```
* **Max-Amount** - The maximum creature amount near the spawn location.
* **Chance** - The chance of the entity will spawn if the creature amount over the Max_Amount. Set "0" to cancel spawn every entity.
* **Range** - The checking range of the spawn location.
```
Range:
  X: 8
  Y: 5
  Z: 8
``` 
* **List-Enable** - Check the creature list. If you disable this setting, it will limit all creatures' amount.
* **List** - The creature type in the list will be limited.  
`https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html`
`"[CustomType](https://github.com/momoservertw/EntityPlus/wiki/CustomType)".`
* **Ignore-List** - The creature in the list will not be count in Max-Amount.

* **Max-Amount** - 
    
***
## AFK
```
  AFK:
    Enable: false
    Max-Amount: -1
    Chance: 0
    Ignore-Reasons: []
    Ignore-Worlds: []
    List-Enable: true
    List:
      - ZOMBIE
      - ZOMBIE_VILLAGER
      - SKELETON
      - CREEPER
      - SPIDER
      - WITCH
      - ENDERMAN
      - CAVE_SPIDER
      - SLIME
      - SILVERFISH
      - PIG_ZOMBIE
      - BLAZE
      - WITHER_SKELETON
      - MAGMA_CUBE
      - GHAST
      - STRAY
      - HUSK
      - DROWNED
      - GUARDIAN
      - PHANTOM
      - PILLAGER
      - RAVAGER
      - ILLUSIONER
      - VINDICATOR
      - EVOKER
      - VEX
      - VILLAGER
      - IRON_GOLEM
    MythicMobs-List-Enable: true
    MythicMobs-List: []
```