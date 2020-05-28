Give extra rewards when killing creatures.  
Support: [KillerMoney](https://www.spigotmc.org/resources/killermoney.485/), [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)  
***
**Index:**  
- [Configuration](#Configuration)
- [Examples](#Examples)
  - [1. Multiple Permissions(+)](#1-multiple-permissions-)
  - [2. Multiple Permissions(*)](#2-multiple-permissions-)
***
## Configuration
```
Drop:
  Enable: false
  Settings:
    Has-Killer: true
    Combined:
      Enable: true
      Mode: "+"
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
* **Settings**
  * **Has-Killer** - Only change the rewards if the creature was killed by players.
  * **Combined**
    * **Enable** - If players has multiple groups, they will get all extra rewards.
    * **Method** - "+" ([addition](#1-multiple-permissions-)) or "*" ([multiplication](#2-multiple-permissions-))
  
> Permission: entityplus.drop.multiplier.GROUP
* **Groups**
  * **Priority** - The highest priority of group will be selected.  
  * **Money** - Gives 150% money to the killer. Need: [KillerMoney](https://www.spigotmc.org/resources/killermoney.485/) or [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/).  
  * **Exp** - Drops 150% amount of exp. 
  * **Items** - Drops 150% amount of items.
  * **MythicMobs-Items** - Drops 150% amount of MythicMobs custom items.  
***
## Examples
### 1. Multiple permissions (+)
Has permission "entityplus.drop.multiplier.1" and "entityplus.drop.multiplier.2":  
`money = 250%  【100% + (150% - 100%) + (200% - 100%)】`  
***
### 2. Multiple permissions (*)
`money = 300%  【150% x 200%】`
***