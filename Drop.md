Change the reward for killing creatures.
Support: [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)  

> If you have Residence, you can add custom flag "dropbypass" to bypass the area.
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
- [Examples](#Examples)
***
## Settings
```
Settings:
  Features:
    Exp: true
    Items: true
    MythicMobs:
      Money: true
      Items: true
  Bonus:
    Enable: true
    Mode: "plus"
``` 
* **Features**
  * **Exp** - Enable extra Exp reward. 
  * **Items** - Enable extra Items reward.
  * **MythicMobs**
    * **Items** - Enable extra MythicMobs-Items.  
    * **Money** - Enable extra Money.
* **Bonus**
  * **Enable** - If players has multiple groups, they will get all extra rewards.
  * **Mode** - [plus](#1-bonus-mode-plus) or [multiply](#2-bonus-mode-multiply)
***
## Groups
> Permission: entityplus.drop.multiplier.GROUP
```
Groups:
  lucky1:
    Enable: true
    Priority: 1
    Exp: 1.5
    Items: 1.5
    MythicMobs:
      Money: 1.5
      Items: 1.5
  lucky2:
    Enable: true
    Priority: 2
    Exp: 2
    Items: 2
    MythicMobs:
      Money: 2
      Items: 2
```
* **Priority** - The highest priority of group will be selected. 
* **Exp** - Drops more exp.  
* **Items** - Drops more items.  
* **[MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)** 
  * **Money** - Gives more money to the killer.  
  * **Items** - Change the rewards for killing MythicMobs.  
***
## Examples
### 1. Bonus mode "plus"
Has permission "entityplus.drop.multiplier.lucky1" and "entityplus.drop.multiplier.lucky2":  
`money = 250%  【100% + (150% - 100%) + (200% - 100%)】`  
***
### 2. Bonus mode "multiply"
Has permission "entityplus.drop.multiplier.lucky1" and "entityplus.drop.multiplier.lucky2":  
`money = 300%  【150% x 200%】`
***