Commands can be executed by following types.  
Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
***
**Index:**  
- [Types](#Types)
- [Multiple targets](#Multiple-targets )
- [Log](#Log)
- [Custom command](#Custom-command)
***
## Types
| Type | Depiction | Example |
| :---: | --- | --- |  
| print | Sends the message to console. | - "print: Print message" |  
| broadcast | Sends the message to all players. | - "broadcast: Broadcast message" |  
| console | Executes the command by server. |- "console: say Console command" |  
| bungee | Executes BungeeCord command. | - "bungee: alert Bungee command" |  
| message | Sends message to player. | - "message: Message" |  
| player | Executes the player command. | - "player: msg %player% Player command" |  
| chat | Executes the player | - "chat: hi" |
| op | Executes the player command as operator. It will bypass that command permission. | - "op: give %player% stick" |  
***
## Multiple targets  
If the command can execute for multiple targets.

| Type | Depiction | Example |
| :---: | --- | --- |  
| all-COMMAND_TYPE | Executes commands for every target. | - "all-message: Message" |  
***
## Log
| Type | Depiction | Example |
| :---: | --- | --- |  
| log | Create log file in the plugin folder "Logs" | log: Log |  
| log-custom | Create log file based on the setting in config.yml. | - "log-custom: Log" |  
```
General:
  Custom-Commands:
    Settings:
      Log:
        Default:
          New-File: true
          To-Zip: true
        Custom:
          New-File: false
          To-Zip: true
          Path: "plugin//CustomLogs"
          Name: "custom"
```
* **Log**
  * **Default** - Adding lottery succeed log in plugin folder "lotteryLogs".
    * **New-File** - Creating new file if the modified date is difference.
    * **To-Zip** - Compressing the older file.
  * **Custom** - Adding lottery succeed log in custom folder.
    * **Path** - The custom logs folder path.
    * **Name** - The custom logs folder name.

| Path | Depiction | Example |  
| --- | --- | --- |  
| plugin | In the plugin folder "Logs". | Path: "plugin//CustomLogs" |  
| server | In the server folder "Logs". | Path: "server//CustomLogs" |  
| C://Server | Custom the path. | Path: "C://Server//CustomLogs" |  

***
## Custom command
To send frequently used commands with placeholders. 
> PlaceHolders: %cmd_arg1%, %cmd_arg2%, %cmd_arg3%, %cmd_arg4%...
```
General:
  Custom-Commands:
    Groups:
      reward: "message: &6&lReward&c✤ &f%cmd_arg1%"
      awards: "message: &d✧ &f%cmd_arg1% &d✧"
      cgl: "broadcast: &6Congratulate &e%player% &6use &f%cmd_arg1% &8- &6Get the %cmd_arg2% &7<&f%cmd_arg3%&7>"
      money: "console: money give %player% %cmd_arg1%"
```
```
Commands:
  - "custom: reward, Diamond"
  - "custom: awards, Normal award"
  - "custom: cgl, Lottery ticket, Jackpot, $10,000"
  - "custom: money, 1000"
```
***