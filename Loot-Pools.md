**Methods**  
There are several methods that can be called on a LootPool. They are listed and briefly explained below. The documentation format is explained [here](https://github.com/Leviathan143/LootTweaker/wiki/Method-Documentation-Format).    

`addConditionsJSON(String[] conditions)`  
Parses the condition string array and adds the conditions to the pool. Only supports JSON format conditions.

`addConditionsHelper(LootCondition[] conditions)`  
Parses the condition string array and adds the conditions to the pool. Only supports conditions created using the Conditions helper class. JSON conditions can be parsed into LootConditions using Conditions.parse().

`removeItemEntry(IItemStack stack)`  
Removes the specified stack from the pool  

`removeLootTableEntry(String tableName) `  
Removes the specified loot table entry from the pool. This is NOT for removing items from a pool, it is for removing references to other loot tables.    

`removeEntry(String entryName)`  
Removes the specified entry from the pool  

`addItemEntryJSON(IItemStack iStack, int weight, int quality, String[] functions, String[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.
Only supports JSON format conditions and functions.  
weight, quality, functions and conditions are explained on the MC Wiki page linked in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started).  

`addItemEntryHelper(IItemStack iStack, int weight, int quality, LootFunction[] functions, LootCondition[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.
Only supports conditions & functions created using the Conditions & Functions helper classes, respectively.
JSON conditions can be parsed into LootConditions using Conditions.parse(). JSON functions can be parsed into LootFunctions using Functions.parse().

`addItemEntry(IItemStack stack, int weightIn, int qualityIn, @Optional String name)`  
Equivalent to `addItemEntryJSON(stack, weightIn, qualityIn, "", "");`  

`addItemEntry(IItemStack stack, int weightIn, @Optional String name)`  
Equivalent to `addItemEntry(stack, weightIn, 1);`  

`addLootTableEntryJSON(String tableName, int weightIn, int qualityIn, String[] conditions, @Optional String name)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions, conditions and name.  
weight, quality, functions and conditions are explained on the MC Wiki page linked  in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started). Only supports JSON format conditions.

`addLootTableEntryHelper(String tableName, int weightIn, int qualityIn, LootCondition[] conditions, @Optional String name)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions, conditions and name. Only supports conditions created using the Conditions helper class. JSON conditions can be parsed into LootConditions using Conditions.parse().

`addLootTableEntry(String tableName, int weightIn, int qualityIn, @Optional String name)`  
Equivalent to `addLootTableEntry(tableName, weightIn, qualityIn, "");`  

`addLootTableEntry(String tableName, int weightIn, @Optional String name)`  
Equivalent to `addLootTableEntry(tableName, weightIn, 1);`  

`addEmptyEntry(int weight, @Optional String name)`  
Equivalent to `addEmptyEntry(weightIn, 1);`  

`addEmptyEntry(int weight, int quality, @Optional String name)`  
Equivalent to `addEmptyEntryJSON(weightIn, 1, "", "");`  

`addEmptyEntryJSON(int weight, int quality, String[] conditions, @Optional String name)`   
Adds an empty entry to the pool, with the specified weight, quality, functions, conditions and name.  
weight, quality, functions and conditions are explained on the MC Wiki page linked  in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started). Only supports JSON format conditions. Empty entries generate no loot when picked.  

`addEmptyEntryHelper(int weight, int quality, ZenLootConditionWrapper[] conditions, @Optional String name)`  
Adds an empty entry to the pool with the specified weight, quality, functions and conditions.
Only supports conditions & functions created using the Conditions & Functions helper classes, respectively.
JSON conditions can be parsed into LootConditions using Conditions.parse(). JSON functions can be parsed into LootFunctions using Functions.parse(). Empty entries generate no loot when picked.  

`setRolls(float min, float max)`  
Sets the rolls property of the pool to the specified value  

`setBonusRolls(float min, float max)`  
Sets the bonusRolls property of the pool to the specified value  

**Condition and function formatting**  
Conditions and functions should be supplied to methods as arrays of JSON strings or [helper class methods](https://github.com/Leviathan143/LootTweaker/wiki/Helper-Classes). Do not supply the conditions as part of a parent tag.  
Invalid:
```
[
 {
 "functions":  
  [
   {
   "count": 
    {
    "min": 0.0,
    "max": 2.0
    },
   "function": "minecraft:set_count"
   }
  ]
 }
]
```
```
[
   {
   "count": 
    {
    "min": 0.0,
    "max": 2.0
    },
   "function": "minecraft:set_count"
   }
]
```
```
[
   "count": 
    {
    "min": 0.0,
    "max": 2.0
    },
   "function": "minecraft:set_count"
]
```
```
[
   count: 
    {
    min: 0.0,
    max: 2.0
    },
   function: 'minecraft:set_count'
]
```
```
[
   ""count": 
    {
    "min": 0.0,
    "max": 2.0
    },
   "function": "minecraft:set_count""
]
```
Valid:
```
[
   "count: 
    {
    min: 0.0,
    max: 2.0
    },
   function: 'minecraft:set_count'"
]
```
