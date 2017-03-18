Before you start using LootTweaker, I recommend reading [this](http://minecraft.gamepedia.com/Loot_table). It explains everything you need to know about loot tables.  

**Getting Started**  
The first thing you'll need to do is import these three classes into your script:  
loottweaker.vanilla.loot.LootTables  
loottweaker.vanilla.loot.LootTable  
loottweaker.vanilla.loot.LootPool  

Next I recommend reading [this](http://minetweaker3.powerofbytes.com/wiki/Tutorial:Basic_Recipes#Using_variables). LootTweaker was designed to be used with vars and vals.  

The first thing you need to do is get the table you want to modify, and assign it to a val so you can use it later. I'll use the pig loot table as an example.  
`val pig = LootTables.getTable("minecraft:entities/pig");` 
This method returns a LootTable. Look at [Loot Tables](https://github.com/Leviathan143/LootTweaker/wiki/Loot-Tables) to see what you can do with a LootTable.  
I highly recommend learning how to use `[[/mt loottables|Commands]]` as well.