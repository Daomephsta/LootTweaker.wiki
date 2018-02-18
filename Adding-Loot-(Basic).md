<p align="center"> [[&lt;&lt;Previous|Removing Loot]] <b>Adding Loot (Basic)</b> [[Next&gt;&gt;|Adding Loot (Advanced)]] </p>

----
In this tutorial you will learn the basics of adding loot to a loot table. This tutorial covers the weight system and the different types of loot entries. Conditions and functions are covered in the next tutorial.

**A basic overview of loot generation**
To generate loot from a loot table, each pool in the table is asked to generate loot. Each pool then checks that all the conditions attached to it output true. If they do, it calculates a number **t** based on the `rolls` & `bonus_rolls` parameters of that pool and the player's luck. The pool then generates a list of all the entries it contains with conditions that all output true. **t** entries are picked from this list and their loot generated, which entries are picked is influenced by the `weight` & `quality` parameters of each entry and the player's luck.

**Weight, quality & luck**
