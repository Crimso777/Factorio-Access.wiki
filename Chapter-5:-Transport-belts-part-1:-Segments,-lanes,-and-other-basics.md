# [Previous page: "Chapter 4: Inserters part 1: Inserter logic and burner inserters"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-4%3A-Inserters-part-1%3A-Inserter-logic-and-burner-inserters)



# Transport belt
Transport belts are single-tile machines that can transport items automatically. They are flat conveyor belts that uniquely require no energy source and are actively running in one direction when placed. They can face any of four directions and have two parallel lanes on them. Multiple belt units placed end-to-end can form large belt segments that seamlessly connect if they are all facing the same direction. In the context of this guide, we will refer to one belt segment as one or more consecutive transport belt units that are added end-to-end in a straight line.

# Items on belts
Items on belts exist as non-stacking entities just like items on the floor and they can also be picked up by an engineer standing next to or on top of the belt (by pressing “F”). Items on a belt will travel along the belt's direction until they stop either by reaching the end of their lane without falling onto the floor or by bumping into other items that are already stopped, hence forming queues along the belt’s two lanes. A belt unit can hold up to four items per lane and a belt segment that has no empty spaces left on it is said to be compressed. Items can be placed on and off of belts only via inserters, with the exception of mining drills being able to drop ores directly onto them. Inserters always place on the lane that is farther away from them and drill always place on the lane that is nearer to them. Inserters can pick up from both lanes with priority being given to the nearer lane.

# Transport belt system
Transport belt segments can be arbitrarily long. Meanwhile, transport belts can form corners where they turn at right angles and they can form loops or also form sideloading junctions where they pour items onto each other. Furthermore, they can be combined with underground belts and splitters to make complex belt systems. If an area has many belts going all over the place without any particular alignment, the popular term used among engineers to describe it is "belt spaghetti". A common concern in belt systems is lane management because certain interactions between belts and inserters cause items to change lanes. Therefore, unless you dedicate only one item type per belt, special care is needed to keep different items on their correct lanes. Another concern for systems with multiple items per belt is the belt being filled up with unused items and preventing the transport of other items. This can be resolved partially using item filtering methods.

# Transport belt corner
Belts can form corners and sideloading junctions by themselves. A corner is formed automatically when you place a belt unit such that you have the end of one segment pouring onto the start of another segment. The receiving belt unit becomes curved so that items going around corners preserve their lanes. The lanes on the corners run at different speeds such that items on both lanes go around the corner at the same time despite covering different distances. This temporary speed-up can make it difficult for slower inserters on corners to grab items.

# Transport belt sideloading
A sideloading junction is formed if you have two belt segments that both pour onto the beginning of a third belt segment from opposite sides. A sideloading junction can also be formed if you have one or two belt segments that pour onto the middle of another belt segment rather than its beginning. Importantly, the items being poured at these junctions fall onto the nearest lane only. Since the contents of both lanes of the pouring belts are forced onto the same lane when sideloading, the lanes end up mixing. Items being poured wait for the items that were already on the belt before dropping. Due to this behavior, half of a belt being poured waits for its other half as two lanes get forced onto one, which effectively halves the capacity of the belt being poured.

A sideloading junction is useful when you have two belts with one item type each that you want to pour onto a single belt with a lane each for the two items. If you want to merge different belts without sideloading or losing any capacity, a splitter can be used instead of a sideloading junction.


# Transport line analyzer tool
This tools provides overviews of all the items currently on a transport belt, including individual lanes and parts of the belt that are upstream or downstream from the unit being analyzed. The analyzer also announces which lane is on which side of the belt, which helps with determining how you can build your sideloading junctions.

Press LEFT BRACKET to open the interface of a selected transport belt unit. This will read the ID number assigned to the entire belt that this unit is a part of. Press TAB to switch between different information tabs. Use W A S D to navigate between the two lane options within the same tab.


# Building tips for transport belts
If you need a long and straight transport belt, you can stand on the belt start, rotate the belt item in hand to face the direction you want, and then enable build lock mode with CONTROL + B. The belt will be placed on every tile you step off from. If you decide to decide direction, make sure to also rotate the item in hand to face the same direction.

If you want to build a belt corner or sideloading junction, building in cursor mode makes it much easier to keep track of which unit is where on the ground.


# [Next page: "Chapter 6: Fluid handling part 1: Fluid behavior and pipes"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-6%3A-Fluid-handling-part-1%3A-Fluid-behavior-and-pipes)