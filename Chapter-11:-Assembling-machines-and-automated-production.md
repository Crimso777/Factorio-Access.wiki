# [Previous page: "Chapter 10: Transport belts part 2: Underground belts and splitters"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-10%3A-Transport-belts-part-2%3A-Underground-belts-and-splitters)



# Assembling machine
The assembling machines is the key component for automating production in your factory. It is a 3x3 square machine with turning cogs and other parts sticking out of it. Inserters can access the machine from any of the twelve tiles around it and long handed inserters can access it from one tile further away.

An assembling machine can be configured manually to produce one recipe at a time. When set, the machine will keep trying to craft the recipe as long as it has power, ingredients, and output space. It accepts one batch of items at a time and has no crafting queue. Unlike crafting by hand, assembling machines cannot start with basic materials and do intermediate crafting steps themselves, so they must be given the exact ingredients for their recipes.

Assembling machines rely on electric power and can have items inserted or removed from any of their nine tiles. The machine can hold up to a stack of each input and output. Level 1 assembling machines craft at half the speed of handcrafting. Higher level assembling machines craft faster and can use modules and process fluids but they consume much more power.


# Automation logic in Factorio
The main reason to automate production in Factorio is because of how long it takes to craft complex items by hand. Building a larger factory and conducting research requires producing thousands of items, and getting machines to do at least some of that for you makes it possible to accomplish a lot more in less time. Furthermore, some recipes such as engine unit production or chemical recipes, can only be crafted in machines. 

There are different parts of the factory that could be automated: The mining and smelting of ores, the supply of coal to boilers for power, the production of commonly used intermediate items like electronic circuits, the entire production chains for science packs, and the production of machines that are placed when building the factory. 


# Setting up automated production
The three machines needed to start automated production are inserters, transport belts, and assembling machines. Inserters facilitate the input and output of ingredients and products, belts handle the automatic transport, and assembling machines do the crafting. While a level one assembling machine crafts only half as fast as the engineer, multiple machines can be run in parallel as long as they are sufficiently supplied. The easiest way to set up multiple assemblers with the same recipe is to arrange them in rows. The number of machines per row depends on the overall production rate that you are aiming for and also the production ratios of different recipes.

The machines also need to be powered, and so several electric poles are also needed. Other things that help with automation include chests, which can serve as item buffers; automated trains, which provide an alternative to transport belts; and logistic robots, which again provide an alternative to transport belts, in the late game.


# Simple rows of assembling machines and belts
An assembling machine can be accessed from all four sides, but when arranged tightly in rows, they are accessible mainly from two opposite sides, where transport belts run in parallel to the machine rows. A regular inserter can be used to access a belt that is one tile apart from the assembler, and a long handed inserter can be placed next to the regular inserter and reach over the first belt to access a second belt next to it. By applying this design on both sides, a row of assembling machines has easy access to four different transport belts. If each belt is reserved for a different item, this means a row of assembling machines can easily be set up to craft a recipe with up to three input ingredients and one output product.

An important concern for this design with rows is where to fit in the electric poles. The simple solution is to place all the assembling machines with one tile of space in between and to place a small electric pole in exactly the middle between every two assembling machines, although this prevents you from walking in between the machines unless you use smooth walking mode. Alternatively, the machines can be placed with a tile of space in between them and electric poles can be placed next to the inserters, one at the upper corner of each machine and one at the lower corner, although this arrangement uses far more electric poles than strictly necessary.

This two-belts-per-side technique can be used to create rows of furnaces too, with the same logic entirely. You can tightly fit two furnaces wall-to-wall in between two electric poles and have all their inserters powered. Alternatively, you can put one electric pole per furnace, next to the output inserter, and leave zero or one tile of space between every two furnaces.


# Intermediate level rows of assembling machines and belts
While the simple two-belts-per-side technique is generally enough, there are tricks to allow access to more items. Firstly, transport belts can be set up with sideloading junctions such that they have different items on their left and right lanes, which means that the four accessible belts can reliably carry up to eight different items. Furthermore, tricks can be applied using underground belts such that each assembling machine in a row can access an additional five transport belts, bringing the total to nine belts, or eighteen different lanes, which is plenty for any recipe. 

The first underground trick involves partially moving underground either of the two transport belts that are nearest to the assembling machines. If a single tile of the nearest belt is moved to the underground, the tile can instead hold a second long handed inserter. This new inserter will be able to reach over the second nearest belt to a third belt, and still output into the assembling machine. The trick can be applied on both sides but it can not be repeated for belts that are further out, because the long handed inserters will no longer be able to reach into the assembling machines. 

The second trick involves spacing out the assembling machines and weaving extra parallel belts between them. The three-tile width of the assembler means that three different belts can be weaved this way. The underground entrance chutes are placed directly next to the assemblers and the exit chutes are placed on the other sides of the assemblers with one tile of extra space to put a regular inserter in. This allows a repeating pattern along the row of underground entrance, assembler, inserter, underground exit.


# Production ratios
Since different recipes can have different item counts and crafting times, they will also require different numbers of assembling machines in order to maintain every machine running without interruption. 

A good example of this is the recipe for electronic circuits: We see that one copper wire assembler produces 2 units of wire per every half second (assuming a crafting speed of 1). Meanwhile, one electronic circuit assembler requires 3 units of copper wire per every half second, which means you need 1.5 copper wire assemblers for every electronic circuit assembler, or three for every two.

Knowing these production ratios in advance helps a lot with setting up factory areas without having to worry about supply bottlenecks. 


# Quick examples of important production ratios
One stone furnace smelting iron is just fast enough to supply one stone furnace smelting steel.

One boiler produces enough steam for two steam engines.

Every two electric circuit assemblers require three copper wire assemblers.

Every science pack assembler is roughly at the same net production rate, except that chemical science pack assemblers are roughly half as fast as the rest. The precise required ratio is a mouthful: Ten automation, twelve logistic, ten military, twenty-four chemical, fourteen production, fourteen utility.

One iron gear wheel assembler is enough for ten automation science pack assemblers.

One inserter assembler and half a transport belt assembler are enough for twelve logistic science pack assemblers. This setup requires one electronic circuit assembler and two iron gear wheel assemblers.

Similar to how chemical science assemblers are relatively slow, the same can be said for advanced electronic circuit assemblers and engine unit assemblers, meaning that you usually need large numbers of these assembling machines.


# Production bottlenecks
An assembling machine will continue working as long it has power, ingredients, and output space. If the machine is often pausing from a lack of ingredients, it means you have a production bottleneck. While individual assemblers can report their momentary statuses, the overall situation of a row of assemblers can be understood by examining the state of its input belts. In general it is ideal to aim to oversupply every assembling machine so that all its input transport belts are backing up. Hence, any belt that is not backing up indicates a supply bottleneck. Such a bottleneck in a running factory is solved by finding empty belts and adding more machines to supply them with more inputs until they back up.

However, sometimes a transport belt itself is the bottleneck. This is identified by one end of a belt being completely full and its other end being completely empty, meaning that it cannot carry items fast enough to meet the demand from it. The bottleneck is solved by upgrading the belt or adding a new one in parallel.

Another possible bottleneck comes from inserters. This is more difficult to spot, but it can be identified by the inserter working without any pauses, which means that it never satisfies the demand from it, even for a moment. The bottleneck is solved by upgrading the inserter or adding a new one in parallel.


# Linking different production areas
While rows of assembling machines form great production areas, how these areas are linked is a different problem. It is wise to leave lots of space in between different areas in case the areas need to be expanded or something needs to pass between them. Popular ideas for linking areas include improvising with transport belts to make "belt spaghetti" or using the main bus technique.


# Main bus technique
The main bus is a popular technique for designing factories. Similar to how data buses run parallel to each other on an electronic circuit, the essential idea of the main bus is to have the transport belts for commonly used ingredients running parallel to each other in a long uninterrupted line that forms the center of the factory. The bus typically begins with groups of furnaces that output onto multiple belts that are reserved for metals, coal, and stone. Production areas are located on one or two sides of the main bus, usually with their transport belts running perpendicular to the direction of the bus. Splitters and underground belts are used extensively to split the bus belts to create branches that go off into the production areas. Similarly, output belts from production areas are brought to the bus to join it. An extensive main bus tends to be fifty tiles to a hundred tiles in thickness, and with two-tile-wide spaces in between the belts for different item types so that splitters and underground belts can be placed without creating too much commotion.


# Mall
The "mall" is the community-given name to an area with assembling machines that produce intermediate items and machines, specifically for you to use when building your factory, rather than being used for science production. There is no standard for which recipes a mall should contain, but popular recipes for a starter level mall include the most frequently used items such as iron gear wheels, electronic circuits, pipes, assembling machines, transport belts, underground belts, splitters, inserters, and long handed inserters. The assembling machines in malls typically have small output buffers to pick up the items from, such as chests with restricted inventories, or short transport belts that connect to nothing.


# [Next page: "Chapter 12: Factory Building Guidance"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-12:-Factory-Building-Guidance)