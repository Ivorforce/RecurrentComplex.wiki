If you want information about the mod's functionality itself, look up [the wiki](http://minecraft-recurrent-complex.wikia.com/wiki/Minecraft_Recurrent_Complex_Wiki). 

This page is a guide for using Recurrent Complex as a dependency.

## Light dependency

Using this mod as a light dependency is very simple. 

You simply need to have Recurrent Complex installed, and place your structures in the correct directories, e.g. 
* _assets/<modid>/structures/genericStructures_
* _assets/<modid>/structures/silentStructures_
* _assets/<modid>/structures/inventoryGenerators_

They should be loaded by Recurrent Complex automatically.

## Useful Classes (Hard dependency)

* **StructureHandler** for registering and retrieving structures
* **InventoryGenerationHandler** for registering and retrieving inventory generators
* **WorldGenStructures** for generating a structure generically