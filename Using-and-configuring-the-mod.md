1. [Download and install Minecraft Forge](http://www.minecraftforge.net)
2. [Download the mod](http://www.minecraftforum.net/topic/563257-172-ivorius-mods-drugs-statues-flags-boxes-of-doom-hamsters/)
3. Place the mod in your mods directory (Located in the Minecraft data directory, where 'screenshots' are located as well)
4. That's it! This setup will allow you to use all the tools included, and generate all default structures.

## Confguration

In the Minecraft data directory, there is a directory called 'config', containing the file 'structuregen.cfg'. You can freely edit that file to configure the mod.

## Using more structures

If you get a hold of someone's structures, and want them to generate, simply place them in the corresponding directories.  
The base directory 'structures' is located in the Minecraft data directory. It contains the following subdirectories:

* **genericStructures:** [Structures](https://github.com/Ivorforce/StructureGen/wiki/Designing-a-good-structure) that will generate in the world. 
* **silentStructures:** Structures that will be registered without generating. This is useful for structure parts of, for example, mazes, or you simply want to move or import structures from other worlds. All exported structures land here initially.
* **inventoryGenerators:** [Inventory Generators](https://github.com/Ivorforce/StructureGen/wiki/Designing-a-good-inventory-generator) that can be used for structures.

Those directories are searched and loaded when you start the game. To reload, run the command ['/strucReload'](https://github.com/Ivorforce/StructureGen/wiki/Helpful-tools) ingame.