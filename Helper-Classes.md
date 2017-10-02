JSON can be verbose and difficult to write. The classes Conditions(loottweaker.vanilla.loot.Conditions) and Functions(loottweaker.vanilla.loot.Functions) can help. They allow you to generate simple conditions/functions.
If you wish to use complex conditions/functions or conditional functions you still have to write them in JSON however. The method documentation format is explained [here](https://github.com/Leviathan143/LootTweaker/wiki/Method-Documentation-Format).  

# **Conditions**
`LootCondition randomChance(float chance)`
Returns a *random_chance* condition with the specified chance.

`LootCondition randomChanceWithLooting(float chance, float lootingMult)`
Returns a *random_chance_with_looting* condition with the specified chance and looting multiplier.

`LootCondition killedByPlayer()`
Returns a *killed_by_player* condition that is true if the entity was killed by a player

`LootCondition killedByNonPlayer()`
Returns a *killed_by_player* condition that is true if the entity was killed by a non-player

`LootCondition parse(String json)`
Returns the passed JSON string as a LootCondition.

*entity_properties* and *entity_scores* do not have helper methods as they are too complex.

# **Functions**
`LootFunction enchantRandomly(String[] enchantIDList)`
Parses the supplied list of enchantment ids and returns an *enchant_randomly* function that uses the enchantments

`LootFunction enchantWithLevels(int min, int max, boolean isTreasure)`
Returns an *enchant_with_levels* function that uses the specified parameters

`LootFunction lootingEnchantBonus(int min, int max, int limit)`
Returns a *looting_enchant* function that uses the specified parameters

`LootFunction setCount(int min, int max)`
Returns a *set_count* function that uses the specified parameters

`LootFunction setDamage(int min, int max)`
Returns a *set_damage* function that uses the specified parameters

`LootFunction setMetadata(int min, int max)`
Returns a *set_data* function that uses the specified parameters

`LootFunction setNBT(String nbtAsJson)`
Parses the supplied JSON string into NBT and returns a *set_nbt* function that uses the specified NBT.

`LootFunction smelt()`
Returns a *furnace_smelt* function

`LootFunction parse(String json)`
Returns the passed JSON string as a LootFunction.

*set_attributes* does not have a helper method as it is too complex
