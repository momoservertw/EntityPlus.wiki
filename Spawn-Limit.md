```
# If you have Residence, you can add custom flag "spawnlimitbypass" to bypass this feature.
Spawn-Limit:
  # If there are too many creatures over the spawn location, it will prevent spawning creatures.
  # This setting can avoid the bug of spawn MythicMobs without limit when you are using "RandomRespawn".
  Range:
    Enable: false
    # The maximum amount near the player. You can set "-1" to disable this feature.
    Max-Amount: 5
    # The chance of each creature will be spawned. Set "0" to disable all creatures spawn.
    Chance: 0
    # Check the range of spawned creatures.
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