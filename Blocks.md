Checking the blocks near the location. You can use this option in following features.
* [Spawn](https://github.com/momoservertw/EntityPlus/wiki/Spawn)
* [Spawner](https://github.com/momoservertw/EntityPlus/wiki/Spawner)
* [Damage](https://github.com/momoservertw/EntityPlus/wiki/Damage)
***
**Index:**  
- [Range](#Range)
- [Offset](#Offset)
- [Ignore](#Ignore)
- [Advance Example](#Advance-Example)
***
## Range
> Check if there are matching materials nearby.
```
Blocks:
  LAVA:
    Range:
      X: 3
      Y: 5
      Z: 3
```
## Offset
> Check if the relative Y-block material is match.
> For example, "0" in the block and "-1" on the block and "2" below the block.
```
Blocks:
  MAGMA_BLOCK:
    Offset: -1
```
## Ignore
> Check if the location has certain blocks.
```
Blocks:
  MAGMA_BLOCK:
    Offset: -1
    Ignore:
      Range:
        X: 3
        Y: 5
        Z: 3
      List:
        - ICE
        - SNOW
        - SNOW_BLOCK
```
```
Blocks:
  MAGMA_BLOCK:
    Offset: -1
    Ignore:
      Offset: 0
      List:
        - Item-Machines
```
* **List** - The list of blocks. You can use "[Custom Group](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)" here.

## Advance example
```
Blocks:
  LAVA:
    Range:
      X: 3
      Y: 5
      Z: 3
    Ignore:
      Range:
        X: 3
        Y: 5
        Z: 3
      List:
        - Item-Machines
  MAGMA_BLOCK:
    Offset: -1
    Ignore:
      Offset: 0
      List:
        - Item-Machines
```