# [Previous page: "Chapter 12: Cars and Trains"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-12%3A-Cars-and-Trains)

# Storage tank
A storage tank is a 3x3 drum-shaped metal tank that stores up to 25000 units of a single type of fluid. It has two possible rotations. Two of its four corners have pipe interfaces at both faces of the corners. These interface corners are diagonal from each other and can be switched by rotating the tank. Hence it is possible to make a row of interconnected storage tanks if they have alternating rotations along the row.

As with pipes, fluids distribute themselves through storage tanks in a fluid system in terms of fullness percentage. Hence in a stabilized system if a storage tank has 5000 units of fluid in it, pipes in the same system have 20 units of fluid, all being 20% full. Meanwhile, if a non-empty storage tank is removed, the fluid inside tries to instantly redistribute itself into nearby empty tanks and pipes, but some of it still may be deleted.

# Fluid flow rates
While a fluid moves by itself through a fluid system such as a long pipeline, its flow rate decreases as the pipe length increases. The decrease in flow rate does not matter for pipelines with very few machines connected, but the difference becomes a problem if pipeline is super long and the fluid demand from the pipeline is high. The easiest solution to this problem is to move as much as possible as of the pipeline underground because underground pipe segments do not count towards the flow rate calculations. A second solution is building a second non-touching pipeline along the first to support a greater total flow volume. The third solution is placing pumps regularly along the pipeline, with pump between any 16 or so pipe units (including pipe to ground units but not underground segments).

# Pump
A pump is a 1x2 electric device that forces a fluid in a pipe to flow in one direction, and with increased pressure. It also is used to load and unload fluid wagons and is not the same machine as an offshore pump. It has a pipe interface in front of it and another behind it. No fluid flows through the pump if it is unpowered. If there is a limited amount of fluid in a system with a pump in it, usually most or all of the fluid will settle beyond the pump when the system stabilizes.

# Fluid wagon
A fluid wagon is a 6x2 train car with three small interconnected storage tanks on it. Like a regular storage tank it holds up to 25000 units of a single fluid. It can be loaded and unloaded using pumps.

For a pump to interface with a fluid wagon, it must be precisely placed next to where the wagon will sit on a straight rail. If the pump faces into the rail, it is able to load the wagon, and if facing away it can unload the wagon. The wagon has three spots where a pump can connect automatically when aligned and parked correctly. Correct parking requires the fluid wagon's train to be in automatic mode and properly docked to a nearby train station.

# Barrel
# This entry is yet to be written.


# [Next page: "Chapter 14: Oil processing part 1: Transporting oil, basic oil processing, and early oil products"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-14%3A-Oil-processing-part-1%3A-Transporting-oil%2C-basic-oil-processing%2C-and-early-oil-products)