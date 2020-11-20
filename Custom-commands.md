Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
| Type | Depiction | Example |
| --- | --- | --- |
| log | Sends the message to console. | log: Log |  
| broadcast | Sends the message to all players. | broadcast: Broadcast message |  
| console | Executes the command by server. | console: say Console command |
| bungee | Executes BungeeCord command. | bungee: alert Bungee command |  
***
When the command has a target.
| Type | Depiction | Example |
| --- | --- | --- |  
| player | Executes the player command. | player: msg %player% Player command |  
| chat | Executes the player | chat: hi |
| op | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick |  
| message | Sends message to player. | message: Message |  
| message-suggestion | Sends a interactive message to player. | message-player: 【message-player】;Click for suggestion;msg %player% message-player |  
| message-console | Sends a interactive message to player and execute console command. | message-console: 【message-console】;Click for execute;msg %player% message-console |  
| message-player | Sends a interactive message to playerand execute player command. | message-player: 【message-player】;Click for execute;msg %player% message-player |  
| message-op | Sends message to player and execute op command. | message-op: 【message-op】;Click for execute;give %player% stick |  
***
When the command has multiple targets.
| Type | Depiction | Example |  
| --- | --- | --- |  
| all-op | Executes the player command as operator for every target. It will bypass that command permission. | all-op: give %player% stick |  
| all-player | Executes the player command for every target. | all-player: msg %player% All-player command |  
| all-message | Sends message to player for every target. | all-message: All-message |  
***
## Command Title
To set the command's title for placeholder %cmd_title%.

```
Commands:
  - console:Title1: say hi
  - player:Title2: msg %player% Player command |  
```

***
### Example
```
Commands:
  - "log: Log"
  - "player: msg %player% Player command"
  - 'console: say Console command'
  - 'broadcast: Broadcast message'
```
***