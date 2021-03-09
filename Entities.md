Controlling entities spawn conditions.
***
**Index:**  
- [Starting](#Starting)  
  - [1. Determine creatures]([1-Determine-creatures])  
    - [Location](#Location)  
    - [Blocks](#Blocks)  
***

# Starting  
## 1. Determine creatures  
> 1. Wolf 
> 2. Priority: 3 (Check before priority "2") 
> 3. Spawn by natural.  
> 4. In air.  
> 5. In desert.  
> 6. At night.  
> 7. Worlds: world, world_nether, world_the_end  

**entities.yml** ➜ Entities
```
Wolf:
  Enable: false
  Types: 
    - WOLF
  Priority: 3
  Reasons:
    - NATURAL
  Biomes: 
    - DESERT
  Liquid: false
  Day: false
  Location:
    - world
    - world_nether
    - world_the_end
```
**【Necessary】**  
* **Wolf** - The name of this entity group.  
* **Types** - The target's entity types.  

| Types | Description |  
| --- | --- |  
| [ENTITY_TYPE](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) | The entity type of a creature. |  
| [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) | The type of MothicMobs. |  
| [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  
* **Chance** - The target's entity spawn chance.  

**【Optional】**  
* **Enable** - Default is "true".  
* **Priority** - The priority for checking the same creature. The highest group will be selected first. Default is "0".  

| Priority (recommend) | Description |  
| :---: | --- |  
| 0 | 【Lowest】 All creatures. |  
| 1 | 【Low】 Animals/monsters... |  
| 2 | 【High】 Groups. |  
| 3 | 【Highest】 A creature. |  