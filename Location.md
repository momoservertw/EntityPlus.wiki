To specify some locations. Support radius and comparison operators.
***
**Index:**  
- [World list example](#World-list-example)
- [Advance example](#World-list-example)
- [Coordinate Format](#Coordinate-Format)
- [Range Format](#Range-Format)
***
## World list example
```
Location:
  - world
  - world_nether
  - world_the_end
```
## Advance example
```
Location:
  world:
    X: 1000
    Z: 1000
    Y: ">= 80"
  world_nether:
    "!R": 1000
  world_the_end: 
    S: 1000
    Y: ">= 80"
  world_custom: []
```
* **world** - Inside 【X: ±1000, Z: ±1000, Y: ≥80】.
* **world_nether** - Outside 【the radius (round) of "1000" blocks】.  
* **world_the_end** -  Inside 【the radius (squared) of "1000" blocks and Y: ≥80】. (As same as "world")
* **world_custom** - In the world "world_custom". 
***
## **Coordinate Format**
It will be succeed if all coordinate matched.
> X -> "-1000" to "1000", Z -> "-1000" to "1000" and Y -> greater than or equal to "80".
* **X: 1000** - X -> "-1000" to "1000"
* **Z: 1000** - 
* **Y: >= 80**

Adding "!" in front of any coordinate will check the opposite coordinate range.
> For example, if "Y: >=80" is "≥80", "!Y: >= 80" will be "< 80".
> And you need to bracket up the coordinate if you use it.
* **"!X": 1000**
* **"!Y": 80**
* **"!Z": 1000**


**X: "1000"**

**Y: ">= 80"**
> Y -> more than or equals "80".  
> Support operator: >, <, =, >=, <=, ==  

**Z: "-1000 ~ 1000"**
> Z -> "-1000" to "1000".  
***
## **Radius**
Radius: 1000  Center: "0, 0"
**R: 1000** (round)  
**S: 1000** (squared)  

Adding "!" in front of any radius will check the opposite coordinate range.
> For example, if R is "1000", "!R" will be the outside of "1000".
> And you need to bracket up the coordinate if you use it.
* **"!R": 1000**
* **"!S": 1000**
Radius (round): outside of 1000  Center: "0, 0"
**"!R": 1000**  

**R: "1000 100 100"**
> Radius: 1000  Center: "100, 100"

**R: "1000 100 80 100"**
> Radius: 1000  Center: "100, 80, 100"
***