**Example script**
>import loottweaker.vanilla.loot.LootTables;  
>import loottweaker.vanilla.loot.LootTable;  
>import loottweaker.vanilla.loot.LootPool;  
>
>//Get the sheep loot table and store it for later use  
>val sheep = LootTables.getTable("minecraft:entities/sheep");  
>
>//Get pool1 from the sheep loot table and store it for later use  
>val pool1 = sheep.getPool("pool1");  
>
>//Add a new pool called "appleLoot" and store it for later use  
>val appleLoot = sheep.addPool("appleLoot", 1, 1, 1, 1);  
>
>//Remove Mutton from "pool1"  
>pool1.removeItemEntry(<minecraft:mutton>);  
>//Add three apples to "appleLoot" with a "killed_by_player" condition  
>appleLoot.addItemEntry(<minecraft:apple> * 3, 20, 1, [], ["condition: killed_by_player"]);  

This example script will prevent sheep from dropping mutton. It will also cause sheep to drop 3 apples when killed by a player, the weight of the drop is 20 and the quality(Determines the effect of Luck) is 1.