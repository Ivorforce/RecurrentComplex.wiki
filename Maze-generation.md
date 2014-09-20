Mazes are an advanced type of structure - make sure you master the other areas first before attempting this.

... not that it's that hard or slow to make one, and it's also very awesome, but it might be difficult to wrap your head around the first time.

### Step 1: Decide on a certain style

Your maze needs a base room size (don't worry, you can have bigger rooms, too - this is the basic tile size all rooms are based upon), a certain style (like where exits are located and how they connect), and also certain dimensions (is your maze 2D? 3D?). 

### Step 2: Build the components

A maze consists of a lot of structures generated next to each other - they're called components. 
If you want to spare a lot of work, make sure as many components as possible are marked as 'rotatable' (and actually _are_ rotatable...), so the structures can face any direction for the maze.

To make sure the maze gets no random holes, you need an initial set of components. If those are all added and rotatable, it will ensure your maze will always generate well. 
Here's what you might need:

* **Default 2D maze:** You need 5 basic components, Dead End (1 exit), Corridor (2 exits opposite to each other), Turn (2 exits next to each other), 3-way (3 exits), and Crossing (4 exits). 
* **Default 3D maze:** Oh boy, 3D mazes. Well, what you need is each type of the 2D maze's set - 4 times. Once for 'no exits up or down', once for 'walkway down', once for 'walkway up', and once for 'walkway up AND down'. That's 20 components to start with. 

### Step 3: Make the containing maze structure

By now, you have to decide on the maze's exact dimensions - how many rooms are places next to each other on the X-Axis, Y-Axis, and Z-Axis. This works like [building a normal structure](https://github.com/Ivorforce/StructureGen/wiki/Designing-a-good-structure), just that you have a huge hole in the middle. Be sure to count the blocks in the center and mark off the bounds of the maze.

After you're content, place the maze block in the lowest corner of the maze area. (-X, -Y, -Z). Right click it to edit the configuration.

It's usually advisable to fill the whole of the maze area with negative space, to give the maze components the option to keep existing terrain.

### Step 4: Edit the maze data

First, you can simply input the things you have already decided on - room size and maze dimensions. You can also specify a generation shift to move the maze a bit in each direction.

You can also already directly enter the maze's exits - in rooms. If you want the place to enter from a certain room, and perhaps also exit from another, add these to the maze exits. It could be that the exits don't actually connect - that's a downside to complete randomization. To avoid this, increase the weight of rooms with many exits, and you will likely be fine :)

### Step 5: Add the components

Enter the section of the components, and one by one, enter the ones you need. The structure name is the one you exported it as, the weight specifies its probability to spawn, the rooms are the 'slots' in the maze that are occupied, and the exits show to what sides you have openings to walk into other rooms.   
If you, for example, have a room twice the size of a normal room, it will have the rooms '0,0,0', '1,0,0', '0,0,1' and '1,0,1'. For the exits, walk back to the structure, and see at what spot (room) and to what direction they face. 

### Step 6: Test dat shiz

Export the structure, and simply generate it. If you have not made any mistakes, it should work flawlessly. Otherwise, go back and adjust the correct steps.

### Step 7: Add more special rooms

**Now** you can go wild with what you really want your maze to contain. Feel free to go crazy with big rooms, hidden exits, and whatever else.

You can also make the structure bigger than specifically allowed to make it 'intersect' with the neighbors (always keep the same expansion to each side - it will center itself automatically). This can be dangerous, but also quite powerful if done right - you could make the door show what room you are entering, for example.

From this point on, you are completely free. You can edit any of these steps to adjust it. You can also add more than one maze to a structure, or even connect them with pre-defined exits for interesting setups.

When exporting, just place all the components in 'silentStructures', and the maze structure in 'genericStructures' to make it generate properly. 