Editing structures can take veeeery long, and making them integrate into the terrain well can be even harder. This mod adds some tools to smoothen the experience a bit for you.

Should you need more, don't be afraid to suggest them to me. :)

## Selection

Your player has a visible selection used for different things. Use the block selector items, or /selectSet to select things.  
To select an area, get yourself a (floating) block selector, and right click for position 1, and shift right click for position 2.  
It is used for the following things:

* **/selectFill** fills the area completely with any block - also random compositions of metadata
* **/selectFillSphere** fills the area in the inner spheroid with any block - also random compositions of metadata. Use this for those annoying spheres or circles
* **/selectNatural** is useful for adding a good basis of naturalFloor and negativeSpace blocks (explained below) for your structure
* **/selectReplace** can be used to replace all blocks of a certain type with another
* **/selectCopy** copies the selection to the internal clipboard
* **/selectMove** moves the selection, and its contents, to any position
* **/selectDuplicate** duplicates the selection, and its contents, to any position

## Commands

* **/strucReload** reloads all structures from the 'structures' directory on the fly
* **/strucGen** generates a structure randomly like the world generator would do it
* **/strucImport** generates a structure from source, so that you can edit it again
* **/strucExport** exports the current selection to a structure - you can also use a name to copy/overwrite a certain structure's world data
* **/strucEdit** edits a certain structure's configuration without changing its world data
* **/strucPaste** pastes the selection from the internal clipboard
* **/biomedict** lists any biome types' biomes, or any biome's biome types (Useful for structure generation info)

## Items and Blocks

* **naturalFloor:** Upon generation, this will ensure that your structure has a decent basis to stand on. Usually, you want to place this directly below your structure, with a little bit of fuzzy offset to it. The type of the block is selected from the surrounding blocks and the biome it is in, so it's fairly reliable. Keep in mind this can also be stone, so if you need grass, place grass on top, and use the natural floor below.

* **negativeSpace:** Upon generation, this block is simply 'ignored' - it fills in what was there in the world previously. If you use air, the structure will overwrite everything with air - if you instead use only negative space, it will look like your structure doesn't even exist. Just play with it for some time, and use the other structures as an example to see how it's best used.

* **naturalAir:** Generates a natural-looking pocket of air around it. If you need a lot of air above your structure, this is the way to go. This is especially useful for generating underground caves for some randomization in shape.

* **Inventory Generators:** Fills chests and similar with random items on generation. You can look up more information [here](https://github.com/Ivorforce/StructureGen/wiki/Designing-a-good-inventory-generator)

* **Structure Block:** If you want to use a structure, or one of many, in your builds, place one of these down, and right click to edit. It will generate the structure from the lower corner out into +X, +Y, and +Z. If you want it to choose between multiple structures, separate them with commas. Example: TowerGreen,TowerGreen,TowerRed will give TowerGreen 1 2/3 chance of spawning, and TowerRed a 1/3 chance.

* **Maze Generation Block:** In for some fun? Use this if you want a fully randomized dungeon with passages and stuff. [Here is the full information about it](https://github.com/Ivorforce/StructureGen/wiki/Maze-generation).