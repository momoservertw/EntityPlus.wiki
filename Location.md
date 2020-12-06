To specify specific areas or worlds.  
***
**Index:**  
- [World list Examples](#World-list-Examples)
- [Area Examples](#Area-Examples)
- [Coordinate Format](#Coordinate-Format)
- [Radius Format](#Radius-Format)
***
## World list Examples
```
Location:
  - world
  - world_nether
  - world_the_end
```
| World Type | Description |  
| --- | --- |  
| WORLD_NAME | The world name. |  
| global | All worlds. |
| Group | The group form "config.yml -> General -> Location". |  
***
## Area Examples
The settings form "config.yml -> General -> Location".
```
General:
  Location:
  　NormalWorlds:
      Worlds:
        - world
      Area:
        X: 1000
        Z: 1000
        Y: ">= 80"
　  NetherWorld:
      Worlds:
        - world_nether
      Area:
        S: 1000
        Y: ">= 80"
　  EndWorld:
      Worlds:
        - world_the_end
      Area:
        "!R": 1000
    OtherWorld:
      Worlds:
        - world_custom
```
* **world** - X: ±1000, Z: ±1000, Y: ≥80  
* **world_nether** - the radius (squared) of "1000" blocks and Y: ≥80 (As same as "world")  
* **world_the_end** - Outside 【the radius (round) of "1000" blocks】.  
* **world_custom** - In the world "world_custom".  
***
## **Coordinate Examples**
| Coordinate Type | Description |  Example |  
| :---: | --- | --- |  
| X | The coordinate of "X". | X: "-100 ~ 100" |
| Y | The coordinate of "Y". | Y: "< 80" |  
| Z | The coordinate of "Z". | Z: 100 |  
| !X | The out side of "X". | "!X": "-100 ~ 100" |  

### X: 1000
> X ➯ "-1000" to "1000".  

### Y: ">= 80"
> Y ➯ greater than or equal to "80".  

```Support operator: >, <, =, >=, <=, ==```  

### Z: "-1000 ~ 1000"
> Z ➯ "-1000" to "1000".  

### "!Y": ">= 80"
> "!Y" ➯ Under "80".  

Adding "!" in front of any coordinate will check the opposite coordinate range.  
You need to bracket up the coordinate if you use it.  
***
## **Radius Format**
| Radius Type | Description |  Example |  
| :---: | --- | --- |  
| S | Radius form the center. Type: squared | S: 100 |  
| R | Radius form the center. Type: round | R: 100 |  
| !S | The out side of "S". | "!S": 100 |  

### R: 1000
> Radius: 1000, Center: "0, 0", Shape: round  

### **R: "1000 100 100"**
> Radius: 1000, Center: "100, 100"

### **R: "1000 100 80 100"**
> Radius: 1000, Center: "100, 80, 100"

### S: 1000
> Radius: 1000, Center: "0, 0", Shape: squared

### "!R": 1000
> outside of 1000, Center: "0, 0", Shape: round    

Adding "!" in front of any radius will check the opposite coordinate range.  
You need to bracket up the coordinate if you use it.  
***