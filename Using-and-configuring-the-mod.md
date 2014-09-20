1. [Download and install Minecraft Forge](http://www.minecraftforge.net)
2. [Download the mod](http://www.minecraftforum.net/topic/563257-172-ivorius-mods-drugs-statues-flags-boxes-of-doom-hamsters/)
3. Place the mod in your mods directory (located in the Minecraft data directory, where you will also find the 'screenshots' directory)
4. That's it! This setup will allow you to use all the tools included, and generate all default structures.

## Feature Overview

Just so you aren't lost, here's a quick and concise overview as to what this mod actually does.

* Have additional structures generate in a newly generated world
* Add any number of structures to the automatic generation
* Export and import structures (between worlds)
* Easier building with special tools and commands
* Add randomized chest content to generating structures
* Generate structures within other structures
* Design complete 2D and 3D mazes

## Configuration

In the 'Mods' gui, you can select 'Recurrent Complex' and then click 'config'. Keep in mind some option changes require a restart of MC.

## File management

If you get a hold of someone's structures, and want them to generate, simply place them in the corresponding directories.  
The base directory 'structures' is located in the Minecraft data directory. It contains the following subdirectories:

* **genericStructures:** [Structures](https://github.com/Ivorforce/RecurrentComplex/wiki/Designing-a-good-structure) that will generate in the world. 
* **silentStructures:** Structures that will be registered without generating. This is useful for structure parts of, for example, mazes, or you simply want to move or import structures from other worlds. All exported structures land here initially.
* **inventoryGenerators:** [Inventory Generators](https://github.com/Ivorforce/RecurrentComplex/wiki/Designing-a-good-inventory-generator) that can be used for structures.

Those directories are searched and loaded when you start the game. To reload, run the command ['/strucReload'](https://github.com/Ivorforce/RecurrentComplex/wiki/Helpful-tools) ingame.