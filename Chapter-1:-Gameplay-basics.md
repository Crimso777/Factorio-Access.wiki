# [Previous page: "Home"](https://github.com/Crimso777/Factorio-Access/wiki/Home)

# Starting the game
Be sure to have your screen reader running before starting the launcher. The game can be started by running launcher.exe inside the Factorio folder. This will open the custom starting menu. You can create a new savegame or continue an old one. Afterwards, the game will start loading, as indicated by the Factorio music riff. 

Loading time can take anywhere between 10 seconds and a few minutes, depending on your computer specs, whether the game was recently updated, and also the graphics settings. The game is ready to play when you start hearing ambient sounds.

Every game session must start with callibration. All you have to do is first press TAB and then press SPACE. Unfortunately, most other inputs during callibration can crash the game and require a restart.


# Navigation
The engineer can perceive the world using either the cursor, which is a representation of their attention, or by running the scanner, which is a smart tool that they carry on them at all times. The scanner tool perfectly identifies and reports entities within a medium distance.

The world is divided by the navigation system into a grid of square tiles, each about a meter wide. Every tile has coordinates. The zero, zero point of this grid is the tile you start on, just below the crashed spaceship. Pressing K will report the cursor coordinates, which usually is the tile that you are currently facing. Every entity has coordinates on the navigation grid. These coordinates can be used to locate entities or calculate distances between them. 

The engineer can walk around using W A S D. By default, this is in telestep mode, where the engineer turns or walks one tile per tap. As you walk, the cursor always moves to the tile in front of you and announces what is there. This way you can find entities around you. When you turn to a new direction, the cursor looks at the tile in front of you once again. You can walk over most tiles, such as dirt or grass. You will be warned about tiles that you cannot walk onto. 

You can toggle between different walking modes by pressing CTRL + W. Mode 1 is the telestep mode previously described. Mode 2 is like telestep mode but the engineer takes full steps instead of hopping. Mode 3 is smooth walking, where the engineer will move similarly to in a sighted game. The player will be notified if they run into something, but otherwise will not be notified of entities they are passing. Very fast, and great for getting around! Many instructions in the wiki assume you use Mode 1 or Mode 2 by default.


# The entity scanner
The engineer's portable scanner recharges using solar power such that it never runs low on power. It identifies and reports nearby entities. Run the scanner by pressing END. This will index all entities within about 100 tiles. The entity distances will update as you walk around but you will need to scan again to find new entities and refresh the ordering. You can cycle through the list using PAGE UP and PAGE DOWN or reread the currently selected entity by pressing HOME. If you hold CONTROL you can cycle through entity categories instead to filter the scan results list. If you hold SHIFT you can cycle between distance mode and counter mode. 

You can also press CONTROL + HOME to move the cursor to the selected entity, although cursor interactions are very limited for entities that are more than about 8 tiles away. The cursor can be returned by pressing J.


# Items
Everything you do in Factorio is related to items. You either need to acquire them, store them, move them, place them, process them, or use them. Engineers, chests, and machines can hold various items, each with their own inventory. Most item types can "stack", meaning that several of them can be put into a single item slot before another item slot is required. Items are initially in the form of item entities. Some items can also be deployed, like throwing grenades.

All items can exist as item entities. Item entities are smaller than one tile in size and can be placed on the floor by pressing Z when holding them and picked up by pressing F when standing near them. Individual item entities can also be moved by transport belts and inserters.


# Inventory
The engineer has a fairly large inventory that can hold thousands of items. The inventory is divided into a few dozen slots, where each slot can only hold a single item type at a time. Items of the same type are stacked together into the first available slot. Once a stack is full, items of the same type will start filling a new slot. Maximum stack sizes vary per item. As notable examples, ores have a stack size of 50, and metal plates have a stack size of 100. Also, the engineer's inventory is automatically sorted by item type.

Other entities in the game have inventories too. For example, chests can hold lots of different items of any type, while machines tend to have inventory slots reserved for items with special functions, like a furnace having one slot each for the ore input, smelted output, and fuel.


# Interacting with the world with the cursor
The surface of Nauvis has various natural entities scattered around it and the engineer can fill it with additional artificial entities. As the engineer walks around, the entities pass in and out of their reach. The engineer is able to focus on one nearby entity at a time, and their focus is represented by the cursor. As the engineer moves around the world, they notice the entities immediately next to them and the cursor selects the last noticed entity. When an entity is selected, a number of interactions may be possible, such as mining it or opening its inventory. A mined entity gets picked up after holding X for a few seconds and the relevant items enter the inventory. Sadly, there is no sound feedback about an entity being slowly picked up.

The engineer can also access their own inventory at any time, and select any item from it to hold with the cursor. An item held in the cursor has some interaction options as well, such as place-able machines being rotated and placed this way. Items picked up from the inventories of machines are also held by the cursor. An item is picked up from an inventory by navigating to its slot via W A S D and then pressing LEFT BRACKET. An item in hand is returned to the inventory by pressing SHIFT + Q.

Another way to use the cursor is in cursor mode, which allows moving around the cursor without moving the engineer. Since the cursor can reach several tiles away, this may be useful for interacting with machines within reach while there are obstacles immediately in front of the engineer. The cursor can then be returned to the engineer.

For more about controls, see the [readme file](https://github.com/Crimso777/Factorio-Access#readme).





# Crafting
Crafting in Factorio is the process of combining ingredient items to make product items after a specified amount of time. It can be done anywhere without and requiring specific tools or a workbench. You can only craft an item if you know its recipe, which requires having the necessary technology unlocked. It has to be done manually until automation is unlocked, by selecting the recipe from the crafting menu and hitting. If sufficient resources are available, the selected recipe is added to the manual crafting queue. Items reserved for crafts in the queue are removed from the inventory and the new item is added to the inventory once its crafting is complete. Recipes in the crafting queue can be unqueued before they are completed, which fully refunds the ingredients. You can also queue or unqueue multiple instances of a recipe at once.

Manual crafting has the advantage of the engineer automatically adding to the crafting queue of all intermediate recipes if they decide to craft a complex item, as long as they are holding enough raw materials to eventually make the final item. However, the issues with manual crafting are that the engineer can work on only one recipe at a time and some recipes can only be crafted by specialized machines. Assembling machines are the key machines for automated crafting and they are unlocked shortly after setting up electricity and research. Each machine can run in parallel, although they can be configured to run only one recipe repeatedly until they are manually reconfigured. More information about assembling machines and automated crafting is available in Chapter 11.


# Machines and buildings
Machines are the entities you build to help you move and make items. To eventually launch a rocket you'll need a lot of them. Most machines can be crafted by hand and be carried in stacks just like other items. Machines can vary in size from 1x1 to 9x9 when placed, with the larger machines often being called buildings, despite them not being enterable. Therefore the guide may use the terms machine and building interchangeably.

Most machines require energy to work, either in the form of burner fuels or in the form of electricity.

At the start of the game, the machine recipes available to you include several burner devices, transport belts, labs, and the machines required for setting up steam power.

Every machine has a number of inventory slots, which are usually filtered to allow only items related to their functions. The slots can store large amounts of items such as a stack each. When picking up a machine with items in it, the items will usually enter your inventory first, but if your inventory becomes full the machine and the remaining items stay where they are or spread across the ground in item form.


# Machine statuses
Every production machine or building works continuously until it runs out of either energy, ingredients, or output space. A machine that is operating without issues, it is in "working" (green) status and also makes an audible sound as it runs. If a machine's output is full or if it has partial power, it has a warning (yellow) status about these issues, but it does not necessarily require attention and is able to keep running. If the machine is missing ingredients or is completely out of energy, it has a severe warning (red) status and may require attention because it ceases operation until the issue is resolved.


# Technology and progression
The first few hours of Factorio are about getting your bearings in your world and getting used to the Factorio Access controls. You'll want to set up automatic mining of iron, coal and stone, but you'll be required to manually mine those until you've put a burner mining drill on each of them. Iron and copper ore have to be smelted into plates to be usable for recipes. Then comes setting up steam power, and after that your first science lab. One of the first technologies unlocked is automation, which makes assembling machines available so that you can build systems to automatically produce later items for you at larger scales.

The big indicator of your progress in Factorio is how far you have advanced through the technology tree, which has several partially-interconnected branches that eventually lead up to unlocking the rocket silo that builds space rockets. Therefore, progress in Factorio is dependent on doing research, and doing research is dependent on keeping your labs supplied with electricity and research equipment. The research equipment is in the form of science packs, which are experiment kits that are crafted using various items. Since subsequent technologies require greater and greater numbers of science packs to research, the engineer needs to build a lot of machines, with the ultimate goal being a fully automated factory.

As research continues, almost every new technology unlocked introduces new items or systems that tend to be required for the production of more advanced science packs. Therefore, at heart of Factorio's progression is the engineer alternating between the phase of unlocking new systems and playing around with them, and the phase of putting them to use to create new science packs in order to be able to research even more advanced systems. Meanwhile, the engineer's overall technology level (and progress level) can be referenced using which science pack is currently required by the labs. There are five main science pack types that are unlocked mostly in order, while the military science packs emerges early on in the game as an optional parallel path to follow. As for more general terms, while there is limited consensus about this, the early game of Factorio is often said to cover progress from the start up until when you begin oil processing, a little before you start producing the third main science pack. Similarly, the late game is said to begin when you have started the production of all five main science packs and the construction of the space rocket (which is a separate, final task) looms on the horizon.



# [Next page: "Chapter 2: Resources and mining"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-2%3A-Resources-and-mining)