Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
| Type | Depiction | Example |
| --- | --- | --- |
| log | Sends the message to console. | log: Log |  
| broadcast | Sends the message to all players. | broadcast: Broadcast message |  
| console | Executes the command by server. | console: say Console command |
| bungee | Executes BungeeCord command. |  |  
***
When the command has a target.
| Type | Depiction | Example |
| --- | --- | --- |  
| player | Executes the player command. | player: msg %player% Player command |  
| op | Executes the player command as operator. It will bypass that command permission. | op: give %player% stick |  
| message | Sends message to player. | message: Message |  
| message | Sends a interactive message to player. | message: 【Hello!】;Click for suggestion;msg %player% Message-player |  
| message-player | Sends a interactive message to player. | message: 【Hello!】;Click for execute;/msg %player% Message-player |  
| message-op | Sends message to player. | message: 【Hello!】;Click for execute;/give %player% stick |  
***
When the command has multiple targets.
| Type | Depiction | Example |  
| --- | --- | --- |  
| all-op | Executes the player command as operator for every target. It will bypass that command permission. | all-op: give %player% stick |  
| all-player | Executes the player command for every target. | all-player: msg %player% All-player command |  
| all-message | Sends message to player for every target. | all-message: All-message |  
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