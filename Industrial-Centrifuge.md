## Class
```java 
import mods.gtclassic.IndustrialCentrifuge;```



***

## Method
```java
/*
 * Arguments: output, input1, input2, totalEu
 *   - IItemStack[] output
 *   - IIngredient input1
 *   - IIngredient input2    - Can be omitted
 *   - int totalEu           - Can be omitted-will default to 3200 if so. Also must be greater then 0
 */
IndustrialCentrifuge.addRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, <minecraft:grass> * 64, 6400);
IndustrialCentrifuge.addRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, 6400);```

```java
/*
 * Adds Recipe that takes empty glass tubes as the second input.
 * Arguments: output, input1, cells, totalEu
 *   - IItemStack[] output
 *   - IIngredient input1
 *   - int cells             - Must be greater then 0.
 *   - int totalEu           - Can be omitted-will default to 3200 if so. Also must be greater then 0
 */
IndustrialCentrifuge.addCellRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64, 6400);
IndustrialCentrifuge.addCellRecipe([<minecraft:diamond_block>, <minecraft:diamond>], <minecraft:dirt> * 64);```