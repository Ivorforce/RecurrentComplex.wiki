An inventory generator is an item that simplifies randomized inventory contents - e.g. chests, dispensers, or droppers.
There are a few default ones already registered - the ones that come with the mod are usually very safe to use, since they won't be removed at random. 

If you want to test a certain tag, simply shift-click any block that holds items, and it will generate a default set of its items in it. 

To actually use one in a build, just place any amount of tags in a chest, dispenser, or similar. Upon generation, the tag will be replaced with its generated items. You can also use tags in other tags to recursively utilize their generation.

Inventory generation tags work completely independently from the structures, so placing a tag in a chest, exporting the structure, and then later editing the tag again _will_ change the items that will generate in that chest. In that sense, it makes sense to use vanilla generation tags, since modders can modify them, and it thus creates a high mod compatibility.

## Tag Types

* **Single Item Generation Tag:** Generates a single item from the inventory generator (ignoring min and max items spawned from its configuration), in place of where the tag was.
* **Inventory Generation Tag:** Fills the inventory according to the configuration of the tag. 
* **Artifact Generation Tag:** Generates a single artifact - these have individual names, and are usually fairly powerful
* **Book Generation Tag:** Generates a random book. Some are generic, some are poems, and some might be full stories. 

## Custom Tags

If you want to edit an inventory generator, right click either its corresponding single item or inventory generation tag. It will open a GUI with its configuration.
You can also edit an existing inventory generator, but save it under a different name later to copy the initial settings, should you only want to slightly differ from it.

* **Name:** The filename and unique ID of the inventory generator
* **Dependencies:** Mods required to use this inventory generator. If the dependencies are not resolved, the inventory generator will not register. Example: 'yegamolchattels,psychedelicraft,pandorasbox'
* **Min / Max Items:** The amount of items the inventory generator will generate when the inventory generation tag is used.
* **Weight:** Generation weight of the item - in other words, the 'probability' that this stack will be chosen. If you have a sword with a weight of 100, and an apple with the weight of 50, the sword will spawn twice as often.