If you want information about the mod's functionality itself, look up [the wiki](http://minecraft-recurrent-complex.wikia.com/wiki/Minecraft_Recurrent_Complex_Wiki). 

This page is a guide for using Recurrent Complex as a dependency.

## Light dependency

Using RC as a light dependency means that it will work without RC being installed, but if it is installed, your mod will register its structures in it. This is very useful if you want to take advantage of RC's generation features, but don't want to force your fans to download it necessarily.

You simply need to have Recurrent Complex installed, and place your [structures](http://minecraft-recurrent-complex.wikia.com/wiki/Guide:_Building_a_Structure) in the correct directories, e.g. 
* _assets/modid/structures/genericStructures_
* _assets/modid/structures/silentStructures_
* _assets/modid/structures/inventoryGenerators_

They should be loaded by Recurrent Complex automatically. You can find more information about the directory structure [here](http://minecraft-recurrent-complex.wikia.com/wiki/File_Management).

## Hard dependency

If you plan to use RC as a hard dependency, these might be classes worth looking into: 

* **StructureHandler** for registering and retrieving structures
* **InventoryGenerationHandler** for registering and retrieving inventory generators
* **WorldGenStructures** for generating a structure generically