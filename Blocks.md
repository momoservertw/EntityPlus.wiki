Checking the blocks near the location. You can use this option in following features.
***
**Index:**  
- [Search](#Search)
- [Ignore](#Ignore)
- [Custom Groups Example](#Custom-Groups-Example)
- [Advance Example](#Advance-Example)
***
## Search
Check if there are certain materials nearby.  
It will only succeed when there are "LAVA" or "WATER" nearby the location.
```
Blocks:
  Liquid:
    Types:
      - LAVA
      - WATER
    Search:
      S: 5
      Y: 3
```
* **Types** - The list of blocks. You can use "[Custom Group](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)" here.
* **Search** - The Searching range form the center.  

| Search | Description |  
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
    Search:
      S: 5
      Y: 3
    Ignore:
      Ice:
        Types:
          - ICE
        Search:
          S: 5
          Y: 3
      Snow:
        Types:
          - ICE
        Search:
          S: 3
          Y: 1
```
***
## Custom Groups Example
The settings from group.yml.
More information: [Custom Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups)
```
Blocks:
  - Lava
  - Water
```
***
## Advance Example
```
Blocks:
  Wither_Rose:
    Types:
      - WITHER_ROSE
    Search:
      V: 0
  Magma_Block:
    Types:
      - MAGMA_BLOCK
    Search:
      V: -1
    Ignore:
      Ice:
        Types:
          - Machines
        Search:
          R: 2
```
* **Water** - The [custom groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) settings in groups.yml.
***