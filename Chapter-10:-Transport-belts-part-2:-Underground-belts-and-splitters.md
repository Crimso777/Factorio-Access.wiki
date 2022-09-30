# [Previous page: "Chapter 9: Inserters part 2: Electric inserters"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-9%3A-Inserters-part-2%3A-Electric-inserters)



# Transport belt types and capacities
While a regular transport belt (yellow) can move 15 items per second, fast transport belts (red) move 30 and express transport belts (blue) move 45. An alternative to using faster belts is using multiple slower belts in parallel with splitters used to balance them.

# Underground belts
Underground belts are items that allow you to build straight belt segments underground. The advantage of having belts go underground is that they can pass under obstacles without colliding with them, and multiple underground belts on the same tile will not collide with each other either. They can also pass under water, so essentially they just teleport items from the entrance to the exit with a few seconds of a delay. 

The item that is named the underground belt is actually a 1x1 underground belt entrance chute with its front face having a belt going into it and its back face disappearing into the ground. The chute can be rotated face any of 4 directions before being placed. Rotating it after placing it flips its direction to make it an exit chute instead, with its front face having a belt moving outside instead of inside. 

Underground segments are formed automatically and for free when you place an entrance chute and an exit chute in a valid configuration. The exit chute must be rotated to face the opposite direction as the belt it is part of, but it flips itself for you if placed correctly, and a successful connection is announced by the cursor as "connected to X tiles in Y direction". For tier one (yellow) underground belts, the underground segment can be up to four tiles long before becoming invalid.

The surface tiles above the underground belt segments are free for building something else, and are often used to run perpendicular belts that would otherwise collide with the belt segment that is now underground. The underground segments can also pass under cliffs, ore patches, and water bodies without a problem.


# Splitters
Splitters are belt-based multi-purpose machines that allow creating complex belt systems with high throughputs. They are two tiles wide and can face four directions, with the back side having two belts entering (inputs) and the front side having two belts exiting (outputs). They always preserve the lanes of items on the input and output belts and their functions include the splitting, merging, balancing, and filtering of belts. Except for filtering, the current function of a splitter is automatically defined by which inputs and outputs are being used, without any additional configuration being needed. Unused inputs do nothing and unused outputs simply hold a few items like the end unit of a regular belt segment.


# Splitter Splitting
The primary usage for a splitter is evenly splitting the contents of one or two input belts onto two output belts. This way, items flowing in from one source can be sent to multiple destinations. If the two input belts have different items, the two outputs usually get a mixture of both, while respecting the original input lanes. If you set one of the outputs as the priority, the splitter will direct all items to it until it is full, which makes remaining items go to the other output. If both inputs and both outputs are being used, the function of the splitter is better described as balancing.

# Splitter Merging
If a splitter has two input belts and one output belt, it will evenly merge the contents of the two belts, while respecting the original lanes. If a lane on the output belt is full, items moving on corresponding lane for both the input belts will stop. If you set one of the inputs as the priority, the splitter will collect all the items it can from there and it will take from the other input only to fill spaces that may get left when the priority input belt is not compressed.

An alternative to splitter merging is sideloading junctions, which are simpler but they force all contents of one belt on the nearer lane of the other belt, which halves the overall throughput and mixes lanes contents.


# Splitter Balancing
A common use for splitters is balancing the item flow on two belts that are reserved for carrying the same item. The splitter is placed on a point where the two belts are running side-by-side. From the splitter’s perspective, there are two inputs and two outputs. By taking the items equally, the splitter ensures that both inputs are being used. By distributing output items equally the splitter ensures that both outputs are being fed. Hence the belts become balanced.

Balancing is necessary for the even distribution of a limited supply input resources to multiple high-demand outputs. On the other hand, it is not a problem if the output demands are low such that the output belts are backing up anyway.

Balancing with splitters is not limited to only two belts. Many in the Factorio community have been developing fancy multi-splitter combinations that allow perfectly balancing all sorts of transport belt combinations. 


# Splitter Filtering
This feature is yet to be added to Factorio Access. A splitter can be set up to reserve one of its two outputs to a specific item, while all other items are directed to the other output. This is very useful for sorting out belts that have various items on them or that have their lanes get mixed up. Note that one output being full will likely block the other output too because the splitter has no internal buffer, and this can cause the input belts to get blocked.



# [Next page: "Chapter 11: Assembling machines and automated production"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-11%3A-Assembling-machines-and-automated-production)