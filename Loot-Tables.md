**Methods**  
There are several methods that can be called on a LootTable. They are listed and briefly explained below. The documentation format is explained [here](https://github.com/Leviathan143/LootTweaker/wiki/Method-Documentation-Format).  

`clear()`  
Removes all loot from the loot table. This includes any loot added by a script before this command was run  

`addPool(String poolName, int minRolls, int maxRolls, int minBonusRolls, int maxBonusRolls)`  
Adds a new pool with the name `poolName`. The rest of the parameters are explained on the MC Wiki page I linked in [Getting Started](https://github.com/Leviathan143/LootTweaker/wiki/Getting-Started). Returns the created pool.  


`removePool(String poolName)`  
Removes the pool with the name `poolName`   

`getPool(String poolName)`  
Returns the LootPool with the name `poolName`  

Look at [Loot Pools](https://github.com/Leviathan143/LootTweaker/wiki/Loot-Pools) to see what you can do with a LootPool.

*Pool Names*  
Pools you add have whatever name you give them. The first default pool in a table is named main. Successive pools are named in the format poolX, where X is a number that starts at 1 and increments for each pool.  
You should avoid using the words "main" or "pool" in your pool names, otherwise LootTweaker may think they are default pools and they will not behave the way you expect. If you want to know whether a name will cause this problem, you can use any regex matcher with the regex string (?:^(?:main$|pool[1-9]+)$)+  