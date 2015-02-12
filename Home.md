If you want information about the mod's functionality itself, look up [the wiki](http://minecraft-recurrent-complex.wikia.com/wiki/Minecraft_Recurrent_Complex_Wiki). 

This page is a guide for using Recurrent Complex as a dependency.

## Light dependency

Using RC as a light dependency means that it will work without RC being installed, but if it is installed, your mod can take advantage of it.
There is a number of communication messages you can send RC - all found and documented in [RCCommunicationHandler](https://github.com/Ivorforce/RecurrentComplex/blob/master/src/main/java/ivorius/reccomplex/RCCommunicationHandler.java). To find out how to send FMLIntermodComm messages, please refer to the class itself

RC will also automatically search any existing mods for structure files and similar, and register them in the registry without you having to add a single line of code.
You simply need to have Recurrent Complex installed, and place your [structures](http://minecraft-recurrent-complex.wikia.com/wiki/Guide:_Building_a_Structure) in the correct directories, e.g. 
* _assets/modid/structures/genericStructures_
* _assets/modid/structures/silentStructures_
* _assets/modid/structures/inventoryGenerators_

They should be loaded by Recurrent Complex automatically. You can find more information about the directory structure [here](http://minecraft-recurrent-complex.wikia.com/wiki/File_Management).

## Hard dependency

If you plan to use RC as a hard dependency, these might be classes worth looking into: 

* **StructureRegistry** for registering and retrieving structures
* **GenericItemCollectionRegistry** for registering and retrieving inventory generators
* **WorldGenStructures** for generating a structure generically