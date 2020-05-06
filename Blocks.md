Checking the blocks near the location. You can use this option in following features.
***
**Index:**  
- [Search](#Search)
- [Ignore](#Ignore)
- [Simple-Example](#Simple-Example)
- [Advance-Example](#Advance-Example)
***
## Range
Check if there are certain materials nearby.  
It will only succeed when there are "LAVA" or "WATER" nearby the location.
```
Blocks:
  Lava:
    Types:
      - LAVA
      - WATER
    Search:
      S: 5
      V: 3
```
* **Types** - The list of blocks. You can use "[Custom Group](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)" here.
* **Range** - The checking range form the center.  

| Coordinate | Description |  
| --- | --- |  
| X: 3 | "3" blocks on both sides of the center. |  
| X: 0 | At the same coordinate. It is the default value if you don't add the coordinate settings. |  
| R: 3 | The radius (round) of the center is within "3" blocks. It will  override the "X" and "Z" settings. |  
| S: 3 | The radius (squared) of the center is within "3" blocks. It will  override the "X" and "Z" settings. | 
| V: 1 | At the vertical of the center. (ex. 1: On the block, 0: In the block, -1: Below the block) It will override the "Y" settings. |  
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