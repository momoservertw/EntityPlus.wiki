Checking the blocks near the location. You can use this option in following features.
***
**Index:**  
- [Range](#Range)
- [Offset](#Offset)
- [Ignore](#Ignore)
- [Advance-Example](#Advance-Example)
***
## Range
Check if there are matching materials nearby.  
```
Blocks:
  Lava:
    Types:
      - LAVA
    Range:
      X: 3
      Y: 5
      Z: 3
  Water:
    Types:
      - WATER
    Range:
      X: 3
      Y: 5
      Z: 3
```
* **Types** - The list of checking blocks. You can use "[Custom Group](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)" here.
* **Range** - The checking range.
***
## Offset
Check if the relative Y-block material is match.  
For example, "0" in the block and "-1" on the block and "2" below the block.  
```
Blocks:
  Lava:
    Types:
      - LAVA
    Offset: -1
```
* **Offset** - The
***
## Ignore
Check if the location has certain blocks.  
```
Blocks:
  Lava:
    Types:
      - LAVA
    Offset: -1
    Ignore:
      Ice:
        Types:
          - ICE
          - SNOW
          - SNOW_BLOCK
        Range:
          X: 3
          Y: 5
          Z: 3
```
***
## Advance-Example
```
Blocks:
  Lava:
    Types:
      - LAVA
    Offset: -1
    Ignore:
      Ice:
        Types:
          - ICE
          - SNOW
          - SNOW_BLOCK
        Range:
          X: 3
          Y: 5
          Z: 3
      Water: []
  Water: []
```
```
Blocks:
  - Lava
  - Water
```
* **Water** - The [custom groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) settings in groups.yml.
***