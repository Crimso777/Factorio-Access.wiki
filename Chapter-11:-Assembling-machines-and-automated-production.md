# [Previous page: "Chapter 10: Transport belts part 2: Underground belts and splitters"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-10%3A-Transport-belts-part-2%3A-Underground-belts-and-splitters)



# Assembling machine
The assembling machines is the key component for automating production in your factory. It is a 3x3 square machine with turning cogs and other parts sticking out of it. Inserters can access the machine from any of the twelve tiles around it and long handed inserters can access it from one tile further away.

An assembling machine can be configured manually to produce one recipe at a time. When set, the machine will keep trying to craft the recipe as long as it has power, ingredients, and output space. It accepts one batch of items at a time and has no crafting queue. Unlike crafting by hand, assembling machines cannot start with basic materials and do intermediate crafting steps themselves, so they must be given the exact ingredients for their recipes. The inventory slots inside a configured assembling machine are all reserved for particular ingredients or products of the machine's recipe.

Assembling machines rely on electric power and can have items inserted or removed from any of their nine tiles. The machine can hold up to a stack of each input and output. Level 1 assembling machines craft at half the speed of handcrafting. Higher level assembling machines craft faster and can use modules and process fluids but they consume much more power.


# Automation logic in Factorio
The main reason to automate production in Factorio is because of how long it takes to craft complex items by hand. Building a larger factory and conducting research requires producing thousands of items, and getting machines to do at least some of that for you makes it possible to accomplish a lot more in less time. Furthermore, some recipes such as engine unit production or chemical recipes, can only be crafted in machines. 

There are different parts of the factory that could be automated: The mining and smelting of ores, the supply of coal to boilers for power, the production of commonly used intermediate items like electronic circuits, the entire production chains for science packs, and the production of machines that are placed when building the factory. 


# Setting up automated production
The three machines needed to start automated production are inserters, transport belts, and assembling machines. Inserters facilitate the input and output of ingredients and products, belts handle the automatic transport, and assembling machines do the crafting. While a level one assembling machine crafts only half as fast as the engineer, multiple machines can be run in parallel as long as they are sufficiently supplied. The easiest way to set up multiple assemblers with the same recipe is to arrange them in rows. The number of machines per row depends on the overall production rate that you are aiming for and also the production ratios of different recipes.

The machines also need to be powered, and so several electric poles are also needed. Other things that help with automation include chests, which can serve as item buffers; automated trains, which provide an alternative to transport belts; and logistic robots, which again provide an alternative to transport belts, in the late game.

# Concept: Rows of assembling machines
An assembling machine can be accessed from all four sides, but when arranged in rows, they are accessible mainly from two opposite sides, where transport belts run in parallel to the machine rows. A regular inserter can be used to access a belt that is one tile apart from the assembler, and a long handed inserter can be placed next to the regular inserter and reach over the first belt to access a second belt next to it. By applying this design on both sides, a row of assembling machines has easy access to four different transport belts. If each belt is reserved for a different item, this means a row of assembling machines can easily be set up to craft a recipe with up to three input ingredients and one output product. 

However, transport belts can be set up with sideloading junctions such that they have different items on their left and right lanes, which means that the four accessible belts can actually reliably carry up to eight different items, which is enough for nearly every recipe in the game.

The assembling machines on the rows could be placed tightly in order to fit the most assembling machines in an area, or the machines can be spaced apart so that you can walk or apply direct insertion in between them.

The next chapter features more concepts and techniques and tips about factory design.


# [Next page: "Chapter 12: Factory Building Guidance"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-12:-Factory-Building-Guidance)