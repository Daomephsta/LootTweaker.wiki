Before getting started, I recommend reading [this](http://minecraft.gamepedia.com/Loot_table). It explains everything you need to know about loot tables.  

**Getting Started**  
The first thing you'll need to do is import these three classes into your script:  
loottweaker.vanilla.loot.LootTables  
loottweaker.vanilla.loot.LootTable  
loottweaker.vanilla.loot.LootPool  

Next I recommend reading [this](http://minetweaker3.powerofbytes.com/wiki/Tutorial:Basic_Recipes#Using_variables). LootTweaker was designed to be used with vars and vals.  

The first thing you need to do is get the table you want to modify, and assign it to a val so you can use it later. I'll use the sheep loot table as an example.  
`val sheep = LootTables.getTable("minecraft:entities/sheep/black");` 
This method returns a LootTable. 

**LootTable methods**  
There are several methods that can be called on a LootTable. They are listed and briefly explained below.  

`clear()`  
Removes all loot from the loot table. This includes any loot added by a script before this command was run  

`addPool(String poolName, int minRolls, int maxRolls, int minBonusRolls, int maxBonusRolls)`  
Adds a new pool with the name `poolName`. The rest of the parameters are explained on the MC Wiki page I linked at the top.

`removePool(String poolName)`  
Removes the pool with the name `poolName`   

`getPool(String poolName)`  
Returns the LootPool with the name `poolName`  

*Pool Names*  
Pools you add have whatever name you give them. The first default pool in a table is named main. Successive pools are named in the format poolX, where X is a number that starts at 1 and increments for each pool.  
You should avoid using the words "main" or "pool" in your pool names, otherwise LootTweaker may think they are default pools and they will not behave the way you expect. If you want to know whether a name will cause this problem, you can use any regex matcher with the regex string (?:^(?:main$|pool[1-9]+)$)+  

**LootPool methods**  
There are several methods that can be called on a LootPool. They are listed and briefly explained below.  

`addConditions(String[] conditions)`  
Parses the condition string array and adds the conditions to the pool  

`removeItemEntry(IItemStack stack)`  
Removes the specified stack from the pool  

`removeLootTableEntry(String tableName) `  
Removes the specified loot table entry from the pool  

`removeEntry(String entryName)`  
Removes the specified entry from the pool  

`addItemEntry(IItemStack iStack, int weight, int quality, String[] functions, String[] conditions)`  
Adds the specified stack to the pool with the specified weight, quality, functions and conditions.  
weight, quality, functions and conditions are explained on the MC Wiki page linked at the top.  

`addItemEntry(IItemStack stack, int weightIn, int qualityIn)`  
Equivalent to `addItemEntry(stack, weightIn, qualityIn, "", "");`  

`addItemEntry(IItemStack stack, int weightIn)`  
Equivalent to `addItemEntry(stack, weightIn, 1);`  

`addLootTableEntry(String tableName, int weightIn, int qualityIn, String[] conditionsIn)`  
Adds the specified loot table to the pool as an entry, with the specified weight, quality, functions and conditions.  
weight, quality, functions and conditions are explained on the MC Wiki page linked at the top.  

`addLootTableEntry(String tableName, int weightIn, int qualityIn)`  
Equivalent to `addLootTableEntry(tableName, weightIn, qualityIn, "");`  

`addLootTableEntry(String tableName, int weightIn)`  
Equivalent to `addLootTableEntry(tableName, weightIn, 1);`  

**Example script**
>import loottweaker.vanilla.LootTables;  
>import loottweaker.vanilla.loot.LootTable;  
>import loottweaker.vanilla.loot.LootPool;  
>  
>val sheep = LootTables.getTable("minecraft:entities/sheep");  
>val pool1 = sheep.getPool("pool1");  
>sheep.addPool("appleLoot", 1, 1, 1, 1);  
>val appleLoot = sheep.getPool("appleLoot");  
>  
>pool1.removeItemEntry(<minecraft:mutton>);  
>appleLoot.addItemEntry(<minecraft:apple> * 3, 20, 1, [], ["condition: killed_by_player"]);  
This example script will prevent sheep from dropping mutton. It will also cause sheep to drop 3 apples when killed by a player, the weight of the drop is 20 and the quality(Determines the effect of Luck) is 1.