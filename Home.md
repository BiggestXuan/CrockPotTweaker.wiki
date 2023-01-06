Welcome to the CrockPot Tweaker wiki!
  
# FoodValue  
  
`import mods.crockpot.CrTFoodValue;`  
  
Constructor: `CrTFoodValue()`  
  
|Method|Return|
|--|--|
|put(Category as string,value as float)|CrTFoodValue|
  
Category: `"meat","monster","fish","egg","fruit","veggie","dairy","sweetener","frozen","inedible"`.  
  
Add FoodValue to item(s):  
  
`<recipetype:crockpot:food_values>.addRecipe(name as string,item as IIngredient,value as CrTFoodValue,boolean isTag);`
  
Example:  
```
<recipetype:crockpot:food_values>.addRecipe("iron",<item:minecraft:iron_ingot>,new CrTFoodValue().put("fruit",1f),false);
<recipetype:crockpot:food_values>.addRecipe("diamond",<tag:items:forge:gems/diamond>,new CrTFoodValue().put("egg",1.5f).put("meat",1f).put("fish",2f),false);
```  
  
# Cooking Recipe  
## CrTRequirement
`import mods.crockpot.CrTRequirement;`
  
Constructor: `CrTRequirement()`  
  
|Method|Return Value|
|--|--|
|addCategoryMax(Category as string,value as float)|CrTRequirement|
|addCategoryMax(value as CrTFoodValue)|CrTRequirement|
|addCategoryMin(Category as string,value as float)|CrTRequirement|
|addCategoryMin(value as CrTFoodValue)|CrTRequirement|
|addMustItem(item as IIngredient,amount as int)|CrTRequirement|
|addMustItemLessThan(item as IIngredient,amount as int)|CrTRequirement|
  
## Recipe
  
```
//Default Value
weight = 10, time = 200, potlevel = 0
<recipetype:crockpot:crock_pot_cooking>.addRecipe(name as string,require as CrTRequirement,output as IItemStack,priority as int);
<recipetype:crockpot:crock_pot_cooking>.addRecipe(name as string,require as CrTRequirement,output as IItemStack,priority as int,weight as int,time as int,potlevel as int);
<recipetype:crockpot:crock_pot_cooking>.removeRecipe(output as IItemStack);
```
Example:  
  
```
<recipetype:crockpot:crock_pot_cooking>.addRecipe("nether_star",
new CrTRequirement()
.addCategoryMin("meat",0.5f)
.addCategoryMax("egg",1f)
.addMustItem(<item:minecraft:iron_ingot>,1)
.addMustItemLessThan(<item:minecraft:diamond>,3),
<item:minecraft:nether_star>,20);

<recipetype:crockpot:crock_pot_cooking>.addRecipe("obsidian",
new CrTRequirement()
.addCategoryMin("fish",2f)
.addMustItem(<item:minecraft:diamond>,1)
.addMustItemLessThan(<item:minecraft:cod>,1),
<item:minecraft:obsidian>,100,100,100,0);

<recipetype:crockpot:crock_pot_cooking>.removeRecipe(<item:crockpot:hot_chili>);
```

# Explosion Recipe
  
```
<recipetype:crockpot:explosion_crafting>.addRecipe(name as string,input as IIngredient,output as IItemStack,lossRate as float,onlyBlock as boolean);
<recipetype:crockpot:explosion_crafting>.removeRecipe(output as IItemStack);
```
  
Example:
  
```
<recipetype:crockpot:explosion_crafting>.addRecipe("diamond",<item:minecraft:diamond_block>,<item:minecraft:diamond>*9,0.1f,false);

<recipetype:crockpot:explosion_crafting>.addRecipe("gold",<item:minecraft:gold_block>,<item:minecraft:gold_ingot>*9,0f,true);
```

# Piglin Trade
## CrTWeightItem
`import mods.crockpot.CrTWeightItem;`
  
Constructor:   
  
- `CrTWeightItem(stack as IItemStack,min as int,max as int);`
- `CrTWeightItem(stack as IItemStack,min as int,max as int,weight as int);`
  
## Trade
  
`<recipetype:crockpot:piglin_bartering>.addRecipe(name as string,item as IIngredient,outputs as CrTWeightItem[]);`

Example:
  
```
<recipetype:crockpot:piglin_bartering>.addRecipe("emerald_to_coal",<item:minecraft:emerald>,[
    new CrTWeightItem(<item:minecraft:coal>,1,9,4),
    new CrTWeightItem(<item:minecraft:coal_block>,1,2)
]);
```
