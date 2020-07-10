Change the illegal spawner and randomly select a new type for it, and then execute the custom command.  
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
***
## Settings
```
Settings:
  Bypass:
    Residence-Flag: true
```
* **Residence-Flag:** - Bypass changing the type of spawner.
***
## Groups
```
Groups:
  Normal:
    Enable: true
    Location:
      - world
    Blocks: []
    Allow-Types:
      - ZOMBIE
      - SKELETON
      - SPIDER
      - CAVE_SPIDER
      - SILVERFISH
    Change-Types:
      SKELETON: 1
      ZOMBIE: 1
      SPIDER: 1
      CAVE_SPIDER: 1
    Commands:
      - "log: &e%spawner% spawner &cat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&c, nearby players: &e%nearbyplayers%"
      - "nearby-message: &e%spawner% spawner &fat %world%(%loc_x%, %loc_y%, %loc_z%) has been changed to &e%new_spawner% spawner&f."
  Nether:
    Enable: true
    Location:
      - world_nether
    Allow-Types:
      - BLAZE
    Change-Types:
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
```
* **Normal** - The custom group name.
* **Remove** - It will remove the illegal spawners. Default is false.
* **Location** - Location of the world. More information on page "[Location](https://github.com/momoservertw/EntityPlus/wiki/Location)".
* **Blocks** - Blocks near the location. More information on page "[Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)".  
* **Allow-List** - The spawner type will not be changed.  
* **Change-List** - The changing spawner type and chance.  
* **Commands** - Execute commands when changed a spawner.  
More information on page "[Custom Commands](https://github.com/momoservertw/EntityPlus/wiki/Custom-Commands)".
***