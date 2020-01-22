Change illegal spawners and randomly choose a new type, then execute custom commands.
***
```
Spawner:
  Enable: false
  Change-Type:
    Normal:
      Enable: true
      Location:
        - world
      Blocks: []
      Allow-List:
        - ZOMBIE
        - SKELETON
        - SPIDER
        - CAVE_SPIDER
        - SILVERFISH
      Change-List:
        SKELETON: 0.25
        ZOMBIE: 0.25
        SPIDER: 0.25
        CAVE_SPIDER: 0.25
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
```
* **Normal** - The custom control group name.
* **Remove** - It will remove the illegal spawners. Default is false.
* **Location** - Location of the world. More information on page "[Location](https://github.com/momoservertw/EntityPlus/wiki/Location)".
* **Blocks** - Blocks near the location. More information on page "[Blocks](https://github.com/momoservertw/EntityPlus/wiki/Blocks)".  
* **Allow-List** - The type will not be changed.
* **Change-List** - The type and chance of spawner will be changed.
* **Commands** - It will execute commands when a spawner changed.  
More information on page "[Custom Commands](https://github.com/momoservertw/EntityPlus/wiki/Custom-Commands)".
***