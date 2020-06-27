Give extra rewards when killing creatures.  
Support: [KillerMoney](https://www.spigotmc.org/resources/killermoney.485/), [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)  
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
- [Examples](#Examples)
***
## Settings
```
Settings:
  Has-Killer: true
  Bonus:
    Enable: true
    Mode: "+"
``` 
* **Has-Killer** - Only change the rewards if the creature was killed by players.
* **Bonus**
  * **Enable** - If players has multiple groups, they will get all extra rewards.
  * **Method** - "+" ([addition](#1-bonus-mode-)) or "*" ([multiplication](#2-bonus-mode-))
***
## Groups
> Permission: entityplus.drop.multiplier.GROUP
```
Groups:
  lucky1:
    Priority: 1
    Money: 1.5
    Exp: 1.5
    Items: 1.5
    MythicMobs-Item: 1.5
  lucky2:
    Priority: 2
    Money: 2
    Exp: 2
    Items: 2
    MythicMobs-Item: 1.5
```
* **Priority** - The highest priority of group will be selected.  
* **Money** - Gives more money to the killer. Need: [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/).  
* **Exp** - Drops more exp.  
* **Items** - Drops more items.  
* **MythicMobs-Items** - Change the reward for killing MythicMobs.  
***
## Examples
### 1. Bonus mode "+"
Has permission "entityplus.drop.multiplier.1" and "entityplus.drop.multiplier.2":  
`money = 250%  【100% + (150% - 100%) + (200% - 100%)】`  
***
### 2. Bonus mode "*"
Has permission "entityplus.drop.multiplier.1" and "entityplus.drop.multiplier.2":  
`money = 300%  【150% x 200%】`
***