
```
MythicMobs-Drop:
  Enable: false
  Combined-Enable: true
  Combined-Method: "+"
  Multipliers:
    1:
      money: 1.5
      exp: 1.5
    2:
      money: 2
      exp: 2
``` 
* **Combined-Enable** - If Combined mode is disabled and the player has multiple multipliers, he will only get the highest multiplier rewards.
* **Combined-Method** - "+" (addition) or "*" (multiplication)
* **Multipliers** - You can add more multipliers. And the highest multiplier is the maximum number of group name.  
`Permission: entityplus.drop.multiplier.GROUP`
```
  Multipliers:
    1:                  # Group name. It must be a number.
      money: 1.5        # Give 150% money to player.
      exp: 2            # Give 150% exp to player.
    2:
      money: 2
      exp: 2
```
> The first group "1" will give player money\*1.5 and exp\*1.5.  
> You just need to give the player permission "entityplus.drop.multiplier.1".  


* **Multiple multipliers example:**  
Has permission "entityplus.drop.multiplier.1":  
`give player 150% money. (50% extra money)`  
Has permission "entityplus.drop.multiplier.1" and "entityplus.drop.multiplier.2":  
`Combined-Method: "+" : give player 250% money. [100% + (150% - 100%) + (200% - 100%)] (150% extra money)`  
`Combined-Method: "*" : give player 300% money. (150% x 200%) (200% extra money)`  