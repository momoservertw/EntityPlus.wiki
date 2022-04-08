**Index:**  
- [Commands](#Commands)
- [Permissions](#Permissions)
- [Residence Flags](#Residence-Flags)
***
# Commands
＊<>: necessary, []: optional  

Command | Description | Arguments | Permission
--- | --- | --- | :---: |
/entityplus \| etp | Displays main command menu.
/etp help | To show command menu.
/etp reload | Reloads all configuration files and caches any new data. | | entityplus.command.reload
/etp version | Check the plugin version and updates. | | entityplus.command.version
***
## Permissions
Permission node | Description
--- | ---
entityplus.* | Allow use all plugin feature and bypass any limits.
entityplus.command.* | Allows use all [commands](https://github.com/momoservertw/EntityPlus/wiki/Commands).  
entityplus.command.reload | Allows use command - [/entityplus reload](https://github.com/momoservertw/EntityPlus/wiki/Commands#entityplus-reload)  
entityplus.command.version | Allows use command - [/entityplus version](https://github.com/momoservertw/EntityPlus/wiki/Commands#entityplus-version)  
entityplus.bypass.* | Bypass all limits.  
entityplus.bypass.spawn.chance.afk.* | Bypass the spawn chance limit when player is afk.
entityplus.bypass.spawn.chance.afk.\<GroupName\> | Bypass the spawn chance limit of a group when player is afk.
entityplus.bypass.spawn.chance.flying.* | Bypass the spawn chance limit when player is flying.
entityplus.bypass.spawn.chance.flying.\<GroupName\> | Bypass the spawn chance limit of a group when player is flying.
entityplus.bypass.spawn.chance.gliding.* | Bypass the spawn chance limit when player is gliding.
entityplus.bypass.spawn.chance.gliding.\<GroupName\> | Bypass the spawn chance limit of a group when player is gliding.
entityplus.bypass.spawn.chance.other.* | Bypass the spawn chance limit when player is in other conditions.
entityplus.bypass.spawnlimit.afk | Bypass the spawn amount [limit](https://github.com/momoservertw/EntityPlus/wiki/Spawn#Limit) when player is AFK.  
entityplus.drop.GROUP | Change the [rewards](https://github.com/momoservertw/EntityPlus/wiki/Drop) for killing creatures.  

***
## Residence Flags
This feature needs [Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/).  

Custom Flags | Description
--- | ---
spawntypebypass| Bypass changing the chance of entities [spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn) spawn.
spawnerbypass | Bypass changing or removing the [spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner) type.  
damagebypass | Bypass changing ["Damage"](https://github.com/momoservertw/EntityPlus/wiki/Damage-Skip-Duration).  
***