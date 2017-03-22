**Methods**  
There are several methods that can be called on a LootPool. They are listed and briefly explained below.  

`addConditions(String[] conditions)`  
Parses the condition string array and adds the conditions to the pool. Only supports JSON format conditions.

`addConditions(LootCondition[] conditions)`  
Parses the condition string array and adds the conditions to the pool. Only supports conditions created using the Conditions helper class.

`addConditionsMixed(any[] conditions)`  
Adds the supplied conditions to the pool. Supports mixing JSON format conditions with conditions created using the Conditions helper class.

`removeItemEntry(IItemStack stack)`  
Removes the specified stack from the pool  

`removeLootTableEntry(String tableName) `  
Removes the specified loot table entry from the pool  

`removeEntry(String entryName)`  
Removes the specified entry from the pool  

`addItemEntry(IItemStack iStack, int weight, int quality, String[] functions, String[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.
Only supports JSON format conditions and functions.  
weight, quality, functions and conditions are explained on the MC Wiki page linked in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started).  

`addItemEntry(IItemStack iStack, int weight, int quality, LootFunction[] functions, LootCondition[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.
Only supports conditions & functions created using the Conditions & Functions helper classes, respectively.

`addItemEntryMixed(IItemStack iStack, int weight, int quality, any[] functions, any[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.
Supports mixing JSON format conditions & functions with conditions & functions created using the Conditions & Functions helper classes, respectively.

`addItemEntry(IItemStack stack, int weightIn, int qualityIn)`  
Equivalent to `addItemEntry(stack, weightIn, qualityIn, "", "");`  

`addItemEntry(IItemStack stack, int weightIn)`  
Equivalent to `addItemEntry(stack, weightIn, 1);`  

`addLootTableEntry(String tableName, int weightIn, int qualityIn, String[] conditions)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions and conditions.  
weight, quality, functions and conditions are explained on the MC Wiki page linked  in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started). Only supports JSON format conditions.

`addLootTableEntry(String tableName, int weightIn, int qualityIn, LootCondition[] conditions)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions and conditions. Only supports conditions created using the Conditions helper class.  

`addLootTableEntryMixed(String tableName, int weightIn, int qualityIn, any[] conditions)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions and conditions.
Supports mixing JSON format conditions with conditions created using the Conditions helper class.

`addLootTableEntry(String tableName, int weightIn, int qualityIn)`  
Equivalent to `addLootTableEntry(tableName, weightIn, qualityIn, "");`  

`addLootTableEntry(String tableName, int weightIn)`  
Equivalent to `addLootTableEntry(tableName, weightIn, 1);`  

**Condition and function formatting**  
Conditions and functions should be supplied to methods as arrays of JSON strings and/or [helper class methods](https://github.com/Leviathan143/LootTweaker/wiki/Helper-Classes). Do not supply the conditions as part of a parent tag.  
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
