Checking the blocks near the location. You can use this option in following features.
* [Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn)
* [Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)
* [Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)
***
**Index:**  
- [Range](#Range)
- [Offset](#Offset)
- [Ignore](#Ignore)
***
```
  Blocks:
    LAVA:
      Range:
        X: 3
        Y: 5
        Z: 3
    MAGMA_BLOCK:
      Offset: 0
      Ignore:
        In_blocks:
          Offset: 0
          List:
            - Item-Machines
```
## Range
> It will check if there is matching material in the nearby area.
```
Range:
  X: 3
  Y: 5
  Z: 3
```
## Offset
> The relative Y value of the block. For example, "0" in the block and "-1" on the block and "2" below the block.
```
Offset: 0
```
## Ignore
> More blocks
```
Ignore:
  # 
  In_blocks:
    Offset: 0
    List:
    - Item-Machines
```