To execute custom commands. You can use this option in following features.
* [Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn) - Execute commands when changing a spawner.  
* [Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)
* [Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)
***
**Index:**  
- [log](#log)
- [/entityplus help](#entityplus-help)
- [/entityplus reload](#entityplus-reload)
***

> Commands can be executed by following types.
> Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
* **log** - sends the message to server's console.  
* **broadcast** - sends the message to all players.  
* **console** - executes the command by server.  

> These command types can be executed by every player near the location.
* **nearby-console** - executes the command by server.  
* **nearby-op** - executes the player command as operator. It will bypass that command permission.  
* **nearby-player** - executes the player command.  
* **nearby-chat** - sends chat message from player.  
* **nearby-message** - sends message to player.  
* **nearby-bungee** - executes BungeeCord command. (need BungeeCord)  
* **nearby-switch** sends player to another server. (need BungeeCord)  

### Example
```
Commands:
  - "log: &e%spawner% spawner &cat %world%(%loc_x%, %loc_y%, %loc_z%) has been &eremoved&f, nearby players: &e%nearbyplayers%"
  - "nearby-message: &e%spawner% spawner &fat %world%(%loc_x%, %loc_y%, %loc_z%) has been &eremoved&f."
  - 'console: Say hi! This is a test message.'
  - 'broadcast: hi! This is another test message.'
```
***