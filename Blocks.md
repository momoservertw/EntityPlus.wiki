Check if there are certain blocks nearby.  
***
**Index:**  
- [Groups](#Groups)  
- [Examples](#Examples)  
  - [1. Nearby Liquid](#1-Nearby-Liquid)
  - [2. In Wither Rose](#2-In-Wither-Rose)
  - [3. Nearby Monument](#3-Nearby-Monument)
  - [4. Nearby Hay](#4-Nearby-Hay)
***
## Groups
```
General:
  Blocks:
    Hot:
      Types:
        - LAVA
        - MAGMA_BLOCK
      Search:
        S: 5
        Y: 3
      Ignore:
        - Cold
    Cold:
      Types:
        - SNOW
        - SNOW_Block
      Search:
        S: 5
        Y: 3
```
* **Types** - The target's block types. 

| Types | Description |  
| --- | --- |  
| [MATERIAL](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) | The material of the block. |  
| [Custom-Groups](https://github.com/momoservertw/EntityPlus/wiki/Custom-Groups) | The groups from groups.yml. |  
* **Search** - The Searching range form the center.  

| Search | Description | Default |  
| --- | --- | :---: |  
| S: 3 | The horizontal line of the center radius (squared) is within "3" blocks. | 0 | 
| R: 3 | The horizontal line of the center radius (circle) is within "3" blocks. | 0 |  
| V: 1 | The vertical line of the center radius is within "1" blocks. | 0 |  
| Y: 1 | At the vertical of the center. (ex. -1: Below the block, 0: In the block, 1: On the block, 2: Above the block) | 0 |  

* **Ignore** - The ignore group of Blocks.
***
## Examples
### 1. Nearby Liquid
```
Liquid:
  Types:
    - LAVA
    - WATER
  Search:
    S: 5
    Y: 3
```
### 2. In Wither Rose
```
InWitherRose:
  Types:
    - WITHER_ROSE
  Search:
    V: 1
```
### 3. Nearby Monument
```
Monument:
  Types:
    - PRISMARINE
    - DARK_PRISMARINE
    - PRISMARINE_BRICKS
  Search:
    S: 5
    Y: 5
```
### 4. Nearby Hay
```
Hay:
  Types:
    - HAY_BLOCK
  Search:
    S: 3
    Y: 2
```
***