**Index:**  
* **[Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn)**
* **[Spawn Limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn-Limit)**
* **[Purge](https://github.com/momoservertw/EntityPlus/wiki/Purge)**
* **[Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)**
* **[Damage-Skip-Duration](https://github.com/momoservertw/EntityPlus/wiki/Damage-Skip-Duration)**
* **[Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)**
* **[MythicMobs Drop](https://github.com/momoservertw/EntityPlus/wiki/MythicMobs-Drop)**

```
# --{ =-=-=-=-=-=-=-=-=-= EntityPlus's Configuration Settings, by Momocraft =-=-=-=-=-=-=-=-=-= }--
Config-Version: 7
Log-Coloration: true
Debugging: false
Check-Updates: true

General:
  # Please set the same value from your Spigot.yml. It will change the checking range of monsters.
  mob-spawn-range: 3
  Nearby-Players-Range: 32

Damage-Skip-Duration:
  Enable: false
  # No-Player-Range: If the creature is close to the player, it will not kill creature or skip the duration of damage.
  No-Player-Range: 10
  Fire:
    Enable: true
    Ignore-Sunburn: true
  Wither:
    Enable: true
  Poison:
    Enable: true
  # The following settings will effe
  List: []
  Ignore-List: []
  MythicMobs-List: []
  MythicMobs-Ignore-List: []
  Worlds:
    - world
    - world_nether
    - world_the_end

Damage:
  Enable: false
  Control:
    # Kill dying creatures directly and save CPU performance.
    Fast-Kill:
      Enable: true
      No-Player-Range: 10
      Kill: true
      Reasons:
        - CRAMMING
        - DRYOUT
    Fast-Kill-HatFloor:
      Enable: true
      No-Player-Range: 10
      Kill: true
      Reasons:
        - WITHER
      Blocks:
        MAGMA_BLOCK:
          Offset: -1
          Reasons:
            - HOT_FLOOR
          Ignore:
            Machines:
              Offset: 0
              List:
                - Item-Machines
    Fast-Kill-WitherRose:
      Enable: true
      No-Player-Range: 5
      Kill: true
      Reasons:
        - WITHER
      Blocks:
        - WitherRose
    # It will prevent creature from dying if the creature is nearby the block end_portal.
    End-Portal-Duplicate:
      Enable: true
      Health: "<= 5"
      Damage: ">= 5"
      Kill: true
      No-Player-Range: 10
      Modified-Damage: 0
      Blocks:
        END_PORTAL:
          Range:
            X: 3
            Y: 5
            Z: 3
      List:
        - ChestedHorse
    Ex-Cerberus:
      Enable: false
      Modified-Damage-Percent: 0.0
      Reasons:
        - HOT_FLOOR
        - FIRE
        - FIRE_TICK
        - LAVA
      List:
        - WOLF
    Ex-Options:
      Enable: false
      Modified-Damage: 0
      Modified-Damage-Percent: 0.1
      Reasons: []
      Ignore-Reasons: []
      MythicMobs-List: []
      MythicMobs-Ignore-List: []
      Blocks:
        LAVA:
          Range:
            X: 3
            Y: 5
            Z: 3
        MAGMA_BLOCK:
          Offset: 0
        Ignore:
          In_blocks:
            Offset: 0
            List:
              - WATER
              - STONE_PRESSURE_PLATE
              - OAK_PRESSURE_PLATE
              - BIRCH_PRESSURE_PLATE
              - SPRUCE_PRESSURE_PLATE
              - ACACIA_PRESSURE_PLATE
              - JUNGLE_PRESSURE_PLATE
              - DARK_OAK_PRESSURE_PLATE
              - STRING

Purge:
  # Need plugin: CMI
  # It will automatic purging all creatures in the AFK list which near afk players every 30 minutes.
  AFK-Auto-Clean:
    Enable: false
    Interval: 30
  # If the player enters AFK, those entities near him will be check and purge.
  # Bypass permission: entityplus.bypass.purge.afk
  AFK:
    Enable: false
    # The chance of each creature will be purged. Set "1" to purge all creatures.
    Chance: 1
    Ignore:
      Named: true
      Tamed: true
      With-Saddle: true
      Baby-Animals: false
      Equipped: false
      Pickup-Equipped: true
      # Ignore spawn reason like "NATURAL" and "SPAWNER".
      # Spawn reason: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html
      Reasons: []
      Location: []
    # Checking the purge list. If you set this option to false, it will purge every creatures.
    List-Enable: true
    List:
      - Normal_Mobs
  MythicMobs-AFK:
    Enable: false
    Chance: 1
    Ignore:
      Named: true
      Tamed: true
      With-Saddle: true
      Baby-Animals: false
      Equipped: false
      Pickup-Equipped: true
      Location: []
    List-Enable: true
    List: []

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

# This feature only affects creatures.
# Entity type: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html
# Spawn reason: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html
#   Normal reason: NATURAL, SPAWNER, SPAWNER_EGG
#   Reason "CUSTOM" will not work if you have MythicMobs.
# Biome: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html
# Water: true or false. It will check if the spawn location in water/lava or air.
# Day: true or false. It will check if the world is day or night.
# More information: https://www.spigotmc.org/resources/entityplus.70592/
Spawn:
  Enable: false
  Control:
    PHANTOM:
      # Defalut: true
      Enable: true
      Chance: 0.3
      Reason: NATURAL
    BAT:
      Chance: 0.2
      Reason: NATURAL
    SALMON:
      Chance: 0.2
      Reason: NATURAL
    PUFFERFISH:
      Chance: 0.2
      Reason: NATURAL
    TROPICAL_FISH:
      Chance: 0.2
      Reason: NATURAL
    GUARDIAN:
      Chance: 0.01
      Reason: NATURAL
    IRON_GOLEM:
      Enable: false
      Chance: 0.3
      Reason: VILLAGE_DEFENSE
    PIG_ZOMBIE:
      Enable: false
      Chance: 0.5
      Reason: NETHER_PORTAL
    # If wither_skeleton spawn in wither_rose.
    WITHER_SKELETON:
      Enable: false
      Chance: 0.1
      Reason: NATURAL
      Blocks:
        - WitherRose
    # It will prevent husk spawns nearby water.
    HUSK:
      Enable: false
      Chance: 0
      Reason: NATURAL
      Blocks:
        WATER:
          Range:
            X: 3
            Y: 5
            Z: 3
    # Normal example.
    Example_WOLF:
      Enable: false
      Chance: 0
      Reason: NATURAL
      Biome: DESERT
      Water: true
      Day: false
      Location:
        - world
        - world_nether
    # Advanced example.
    Example_WOLF2:
      Enable: false
      Groups:
        1:
          Chance: 0
          Reason: NATURAL
          Biome: DESERT
          Water: true
          Day: false
          Location:
            - NormalWorlds
        2:
          Chance: 0
          Reason: SPAWNER
          Location:
            world:
              "!X": 1000
              "!Z": 1000
            world_nether: []
        3:
          Chance: 0
          Reason: SPAWNER_EGG
          Location:
            world_the_end:
              R: 1000

# This "spawn" feature for MythicMobs.
# MythicMobs: https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/
# Spawn "reason" doesn't work here.
MythicMobs-Spawn:
  Enable: false
  Control: []

# More information: https://www.spigotmc.org/resources/entityplus.70592/
Spawner:
  Enable: false
  Change-Type:
    Normal:
      Enable: true
      Location:
        - world
      Allow-List:
        - ZOMBIE
        - SKELETON
        - SPIDER
        - CAVE_SPIDER
        - SILVERFISH
      # The type and chance of spawner will be changed.
      Chnage-List:
        SKELETON: 0.25
        ZOMBIE: 0.25
        SPIDER: 0.25
        CAVE_SPIDER: 0.25
      # Execute commands when changing a spawner.
      # Placeholders: %spawner%, %new_spawner%, %world%, %loc%, %loc_x%, %loc_y%, %loc_z%, %nearbyplayers%, and PlaceholderAPI.
      # PlaceholderAPI: https://www.spigotmc.org/resources/placeholderapi.6245/
      # Commands types: log, broadcast, console, nearby-console, nearby-op, nearby-player, nearby-chat, nearby-message, nearby-bungee, nearby-switch.
      Commands:
        - "log: &e%spawner% spawner &cat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&c, nearby players: &e%nearbyplayers%"
        - "nearby-message: &e%spawner% spawner &fat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&f."
    Nether:
      Enable: true
      Location:
        - world_nether
      Allow-List:
        - BLAZE
      Change-List:
        - BLAZE
      Commands:
        - "log: &e%spawner% spawner &cat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&c, nearby players: &e%nearbyplayers%"
        - "nearby-message: &e%spawner% spawner &fat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&f."
    Remove:
      Enable: true
      Remove: true
      Location:
        - world_the_end
      Commands:
        - "log: &e%spawner% spawner &cat %world%(%loc_x%, %loc_y%, %loc_z%) has been &eremoved&f, nearby players: &e%nearbyplayers%"
        - "nearby-message: &e%spawner% spawner &fat %world%(%loc_x%, %loc_y%, %loc_z%) has been &eremoved&f."

MythicMobs-Drop:
  Enable: false
  # If player has multiple multipliers, he will get more rewards than the highest multiplier.
  # Calculation method: "+" or "*"
  Combined-Enable: true
  Combined-Method: "+"
  # You can add more multipliers. And the highest multiplier is the maximum number of group name.
  # Permission: "entityplus.drop.multiplier.GROUP"
  Multipliers:
    1:
      money: 1.5
      exp: 1.5
    2:
      money: 2
      exp: 2

Message:
  prefix: '&7[&dEntityPlus&7]&r '
  noPermission: '&cYou do not have permission to use that command!'
  configReload: '&aConfiguration(s) Reloaded!'
  unknownCommand: '&cUnknown command, See &e/entityplus help &cfor a list of commands.'
  EntityPlus:
    Commands:
      title: "&8▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩ &d&lEntityPlus &8▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩"
      help: "&a/entityplus help &8- &7This help menu."
      reload: "&a/entityplus reload &8- &7Reloads config file."
```
