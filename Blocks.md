Check if there are certain blocks nearby.  
***
**Index:**  
- [Groups](#Groups)  
- [Examples](#Examples)  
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
        Cold:
          Types:
            - ICE
          Search:
            S: 5
            Y: 3
        Snow: []
    Snow:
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

* **Ignore** - The ignore blocks settings.
***
## Examples
### 1. Liquid
```
Liquid:
  Types:
    - LAVA
    - WATER
  Search:
    S: 5
    Y: 3
```
### 2. WitherRose
In the place of wither_roses.
```
WitherRose:
  Types:
    - WITHER_ROSE
  Search:
    V: 1
```
### 3. Monument
Nearby a Monument.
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
### 4. Horse House
Nearby a hay block.
```
Monument:
  Types:
    - HAY_BLOCK
  Search:
    S: 3
    Y: 2
```
***