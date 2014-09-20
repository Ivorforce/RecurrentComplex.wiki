1. To make a structure integrate well into the surrounding area, you cannot simply place build and export it. 
If you don't know what any of these actually do, look up [Helpful Tools](https://github.com/Ivorforce/StructureGen/wiki/Helpful-tools) for a list.

1. Build the structure normally

2. If you have not done so already, excavate it so the structure's bounds are clearly defined. Do not cut it off too harshly - it shouldn't look like a cuboid. Rather, try a fuzzy circle-like approach that goes off 3-4 blocks from the structure, depending on what it is.

3. Select the area you excavated, and run the '/selectNatural' command on it. It does a pretty good job of filling in the obvious natural blocks. If it works for your structure, it can save you a lot of time from step 4.

4. Place the natural floor, natural air, and negative space blocks. Usually, you want natural floor directly under the building and in a small fuzzy area around it, and the negative space directly or slightly offset from the top, to the sides, and under (if necessary) the natural floor. Don't be afraid to use a lot of it; it makes for excellent integration to simply copy what is already there. You usually only need the natural air for underground structures, if you want the area to look like a cave.

5. Select the whole structure again, and use '/strucExport'. If you want to copy settings from a previous build, add the parameter 'MyAmazingPreviouslyBuiltStructure' to import its configuration.

### Structure Configuration

You are now in the structure configuration GUI.

* **Dependencies:** Mods used in the structure build (including generating items from tags). The structure will not generate if the dependencies are not fulfilled. Example: 'psychedelicraft,pandorasbox,yegamolchattels'

* **Generation Base:** Where the structure generates from. Use Y Shift values to move up or down from the base. If, for example, your house has a basement with height 5, and a floor of height 1, use 'Surface', and '-6, -6' for the shift.

* **Rotatable:** Specifies if the structure is 'simple' enough to be rotated. Only check this if you are absolutely sure it will not mess up your build. Directionless blocks like stone, grass, or fences are always supported, and simple blocks with direction are be, too - like torches, chests, or stairs. Some blocks might not be though - the best way to find out is to simply test it.

* **Mirrorable:** Specifies if the structure is 'simple' enough to be mirrored. This works similarly to 'rotatable', though it is even _less_ likely this is the case. Pretty much only directionless blocks support this, so use with care.

* **Generation Category:** The type of structure this is. Decoration (~each 20 biomes) should affect gameplay very little at most, adventure (~each 200 biomes) contains mobs and chests, and 'rare' (~1000 biomes) can be anything that should not be spawned very often.

* **Biomes:** The biomes/types that the structure spawns in. Specify either a biome ID directly to specify the generation weight in that biome, or a list of biome types to match any biomes of that type. Example: 'PLAINS,DESERT' will match only biomes with the PLAINS **and** DESERT tags - in vanilla, that would only be savanna biomes. 'River' will match only the river biome from vanilla Minecraft. Feel free to add biomes or biome types from your favourite mods, too, to make your structures generate safely in them.

* **Transformers:** Actions that will be applied to your structure on generation. You usually don't need to edit these, but be sure to check out the options in there - you can, for example, add use pillars rather than floor to hold up your structure, should it fit the style more.

Once done, just save the structure under your desired name. If you want to back up your changes while you look something up, or change some small things, just save it anyway - you can always edit the structure info only by typing '/strucEdit MyAmazingStructure', or just the structure blocks by selecting it and running '/strucExport MyAmazingStructure'.

You will find the saved structure in 'structures/silentStructures', and it will automatically reload the structure list after save, so you can immediately generate it by using '/strucGen MyAmazingStructure'.