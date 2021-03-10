Controlling entities spawn conditions.
***
**Index:**  
- [Basic](#Basic)
- [Spawn](#Spawn)
- [Limit](#Limit)
- [Purge](#Purge)
- [Drop](#Drop)
- [Damage](#Damage)

***
# Basic
```
Example:
  Enable: false
  Inherit: Global
  Priority: 2
  Types:
    - WOLF
``` 
**【Necessary】**  
* **Inherit** - Inherits all settings from another group, options can be overrode or disabled by setting "none".
* **Types** - The target's entity types.  

| Types | Description |  
| --- | --- |  
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature. |  
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs. |  
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  

**【Optional】**  
* **Enable** - Default is "true".  
* **Priority** - The priority for checking the same creature. The highest group will be selected first. Default is "0".  

| Priority (recommend) | Description
| :---: | --- |  
| 0 | 【Lowest】 All creatures.
| 1 | 【Low】 Animals/monsters...
| 2 | 【High】 Groups.
| 3 | 【Highest】 A creature.

# Spawn
## Simple
```
Example:
  Enable: false
  Inherit: Global
  Priority: 2
  Types:
    - WOLF
  Spawn:
    Chance: 0.1
    Reasons:
      - NATURAL
```
* **Reasons** - The [spawn reasons](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) of creatures.  
`Common reasons: NATURAL, SPAWNER, SPAWNER_EGG`  
`The "CUSTOM" reason does not work on spawning MythicMobs.`  
* **Ignore-Reasons** - The ignore spawn reasons of the creature. It will check before the option "Reasons".  

###
Advance
```
Example:
  Enable: false
  Inherit: Global
  Priority: 2
  Types:
    - WOLF
  Spawn:
    Max-Distance: 96
    Chance:
      Outside: 1
      Cave: 0.3
      Player-Gliding: 0.3
      Player-Flying: 0.3
      Player-AFK: 0.2
    Reasons: []
    Ignore-Reasons: []
    Conditions:
      - "%server_name%=lobby"
      - "%entity_location%NormalWorlds%"
```
* **Max-Distance** - The max spawn distance.
* **Chance**
  * **Outside** - Under the sky.
  * **Cave** - In the cave. It will searching if there has "CAVE_AIR" in 3 radius. 
  * **Player-Gliding** - When all nearby players are gliding with elytra.
  * **Player-Flying** - When all nearby players are flying.
  * **Player-AFK** - When all nearby players are in AFK mode.
  * **Conditions** - The condition basic on placeholders including "location", "time", "biome", "light", "liquid", etc.
***
## 2. Spawn Chance  
**entities.yml** ➜ Entities
> Changing the spawn chance to "0.2".  
```
Wolf:
  Types: WOLF
  Chance: 0.2
```
* **Chance** - The chance of the creature will spawn. Default is "1".
### Limit
Checking creatures amount nearby.  
#### Settings
```
Settings:
  Features:
    AFK: true
```
* **AFK** - Change the limit amount and spawn chance when the nearby players are all AFK. Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)
> Bypass permission: entityplus.bypass.spawnlimit.afk

**entities.yml** ➜ Entities
> Using the spawn limit role "Wolf".
```
Wolf:
  Types: WOLF
  Limit: Wolf
```
**config.yml** ➜ Entities - Spawn - Limit - Groups  
> 1. Spawn chance: 0 (cancel)
> 2. Max amount: 5
> 3. Searching range: X-8, Z-8, Y-5
> 4. AFK Players spawn chance: 0
> 5. AFK max amount: 0 (no mobs can spawn)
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