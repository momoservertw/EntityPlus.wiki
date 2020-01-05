***
# **Blocks**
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
            - WATER
            - STONE_PRESSURE_PLATE
            - OAK_PRESSURE_PLATE
            - BIRCH_PRESSURE_PLATE
            - SPRUCE_PRESSURE_PLATE
            - ACACIA_PRESSURE_PLATE
            - JUNGLE_PRESSURE_PLATE
            - DARK_OAK_PRESSURE_PLATE
            - STRING
```
```
# It will check if there is matching material in the nearby area.
Range:
  X: 3
  Y: 5
  Z: 3
```
```
# The relative Y value of the block. For example, "0" in the block and "-1" on the block and "2" below the block.
Offset: 0
```