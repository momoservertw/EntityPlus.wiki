Change the reward for killing MythicMobs.
***
## MythicMobs-Drop
```
MythicMobs-Drop:
  Enable: false
  Settings:
    Combined:
      Enable: true
      Mode: "+"
  Multipliers:
    1:                  # The priority of this group. It must be a number.
      money: 1.5        # Give 150% money to player.
      exp: 1.5            # Give 150% exp to player.
    2:
      money: 2
      exp: 2
``` 
* **Settings**
  * **Combined**
    * **Enable** - If players has multiple multipliers, the will get all multiplier rewards.
    * **Method** - "+" (addition) or "*" (multiplication)
* **Multipliers** - You can add more multipliers. And the highest multiplier is the maximum number of group name.  
`Permission: entityplus.drop.multiplier.GROUP`
***
### Multiple multipliers
Has permission "entityplus.drop.multiplier.1":  
`Give "money: 150%".`  
  
Has permission "entityplus.drop.multiplier.1" and "entityplus.drop.multiplier.2":  
`Combined.Mode: "+" : give "money: 250%". 【100% + (150% - 100%) + (200% - 100%)】`  
`Combined.Mode: "*" : give "money: 300%". 【150% x 200%】`
***