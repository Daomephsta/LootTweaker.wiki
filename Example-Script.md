**Example script**
>import loottweaker.vanilla.loot.LootTables;  
>import loottweaker.vanilla.loot.LootTable;  
>import loottweaker.vanilla.loot.LootPool;  
>
>//Get the sheep loot table and store it for later use  
>val sheep = LootTables.getTable("minecraft:entities/sheep");  
>
>//Get pool1 from the sheep loot table and store it for later use  
>val pool1 = sheep.getPool("main");  
>
>//Add a new pool called "appleLoot" and store it for later use  
>val appleLoot = sheep.addPool("appleLoot", 1, 1, 1, 1);  
>
>//Remove Mutton from "pool1"  
>pool1.removeItemEntry(\<minecraft:mutton\>);  

This example script will prevent sheep from dropping mutton.