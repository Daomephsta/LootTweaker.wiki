Methods on the documentation pages follow the format `name(arguments)`, where `arguments` is a comma separated list of items that follow the format `argType argName`.

### Common argument types
* IItemStack - An item stack with metadata, size & NBT data. This is the Java representation of something like this `<minecraft:apple>`. [More info](https://crafttweaker.readthedocs.io/en/latest/#Vanilla/Items/IItemStack/#iitemstack)
* String - A string of characters, such as `"Alice"`, `"Bob"` or `"Hello World!"`.
* int - An integer from -2^31 to 2^31 - 1. [More info](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)
* float - A decimal number. [More info](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)
* IData - Raw JSON or NBT, also a form of [map/associative array](http://crafttweaker.readthedocs.io/en/latest/#Vanilla/Data/IData/#idata). [More info](http://crafttweaker.readthedocs.io/en/latest/#AdvancedFunctions/Associative_Arrays/)

### Arrays
Arrays look the same as types, except the type of the array is followed by '[]'. For example an array of strings would be 'String[]'. Arrays hold multiple objects of the same type. For example a String[] might look like this `["Alice", "Bob", "Charlie"]`. An int[] might look like this `[1, 2, 3, 4, 5]`. [More info](http://crafttweaker.readthedocs.io/en/latest/#AdvancedFunctions/Arrays_and_Loops/)

### Optional arguments
If an argument has @Optional before it (e.g @Optional String name), it's optional. If you do not specify a value, LootTweaker will generate one. For example,
`addItemEntry(IItemStack stack, int weightIn, @Optional String name)` can be called in 2 ways:
* `pool.addItemEntry(<minecraft:apple>, 5, "not_an_orange");`
* `pool.addItemEntry(<minecraft:apple>, 5);`
