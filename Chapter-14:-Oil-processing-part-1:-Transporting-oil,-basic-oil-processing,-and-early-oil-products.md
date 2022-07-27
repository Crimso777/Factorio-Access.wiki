# [Previous page: "Chapter 13: Fluid handling part 2: Flow rates, storage tanks, fluid wagons, pumps, and barrels"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-13%3A-Fluid-handling-part-2%3A-Flow-rates%2C-storage-tanks%2C-fluid-wagons%2C-pumps%2C-and-barrels)

# Obtaining and transporting oil
Oil is extracted from the ground using pumpjacks, which can only be built on top of oil pools that are found already exposed in oil fields. Every oil pool has a yield percentage which translates to how much oil is extracted in each cycle of the pumpjack. This yield decreases as the pool gets drained, but it never reaches zero, meaning that you are guaranteed a trickling supply of crude oil in the late game, although usually it becomes inefficient enough for you to seek additional oil fields.

Unlike all the starting ores, oil fields are located far from the crash site by design. Therefore, the first challenge with oil processing is arranging the logistics to get it back to your base. There are three main options available for transporting oil: Building a long pipeline, building a long train line, or building a long transport belt. Alternatively, you may prefer to do your oil processing by the oil field itself, although this would mean having transport various oil products back to the base instead of just crude oil. 

The oil pipeline option is generally the cheapest one. For the pipeline, a single pipe with no pumps on it is sufficient at the start. In order to keep the oil flow high, it is recommended to use long stretches of underground pipes as much as possible, because underground segments do not count towards the pressure drop that occurs as pipes get longer. Afterward, if needed, occasional pumps can be added along the pipeline. For a train line, oil can be transported in fluid wagons, or put in steel barrels that go into cargo wagons. The train line can be automatic or manual. For the transport belt, the oil must be put in steel barrels.

The second main challenge with obtaining oil is getting power to your oil fields in order to make the pumpjacks work. One option for this is to have long power lines running alongside your pipeline or train line, which is quite doable with big electric poles. The other option is to generate power locally at the oil fields. Solar panels are quite feasible in this use case because even when they don't work at night, they tend to be enough to keep your oil supply going. Alternatively, you can turn some of the local oil into solid fuel to run a local steam engine plant.

# Oil processing overview
Oil processing in Factorio begins at the oil refinery building, which can do either basic oil processing or advanced oil processing or also coal liquification. Afterward, the fluids produced at the oil refinery are piped into chemical plants, which produce further fluids and/or oil products to be used around the factory. Many oil processing recipes require water and so it is generally recommended to build your petrochemical area near a water source or to build a water pipeline to it. Basic oil processing is sufficient by itself throughout the mid game but the late game recipes require products obtained via advanced oil processing.

# Oil refinery
The oil refinery is a 5x5 building that consumes a lot of power (around half a steam engine's worth). It consists of several pipes, tanks, and a smokestack that blasts out black smoke during operation. It has two input pipes on its back with a tile of space between them and three output pipes along its front, with a tile of space in between adjacent outputs. A single oil refinery has decent production rates in general, but as with anything else in Factorio, it is useful to have multiple of them.

# Basic oil processing
Basic oil processing is the first available refinery recipe, and it turns an input of crude oil into an output of petroleum gas that is accessible from one of the output pipes at corner of the front face. This recipe does not require water. After using basic oil processing for early chemical science production, one is able to unlock advanced oil processing, but one can continue with basic oil processing to cover most of their oil product needs, if they prefer.

# Chemical plant
A chemical plant is a 3x3 building that works just like an assembling machine, but it involves chemical processes that can input and/or output fluids via pipes. The building has a large storage tank, various pipes, and a smokestack that blasts out smoke while the building is operating. Its two input pipes are along its back with one tile of space in between them, and its two output pipes are similarly across its front with a tile of space in between them. The building consumes half as much power as an oil refinery. For chemical plant recipes, the input pipe for each fluid is at a fixed corner of the building that cannot be swapped, although the building can be rotated to face four directions. Apart from making oil products, chemical plants are also useful for cracking purposes after unlocking advanced oil processing.

# Basic oil products
Oil products are generally produced in chemical plants. The first available oil products in Factorio are sulfur, plastic, solid fuel, and explosives. Sulfur is made from petroleum gas and water. It is used in making chemical science packs, and it can be further processed to make sulfuric acid, which can be used to make batteries and other things. Plastic is made from coal and petroleum gas, and it is used in making advanced circuits and various composite materials. Solid fuel is a processed fuel that can be made from various fluids including petroleum gas. It has higher energy density than coal and performs better in vehicles. Explosives are used for clearing cliffs and producing various heavy armaments. There are some other oil products in Factorio, but they require advanced oil processing.

# Setting Up an area for basic oil products
Generally, it is practical to set up oil processing in consecutive rows, as done with assembling machines. In essence, the refineries and chemical plants replace the assembling machines and the pipes replace the transport belts. In this explanation we will start with a crude oil pipe entering the area from the north and build towards the south. Most recipes have only one ingredient, so basic oil processing is fairly straightforward. The complete area requires a supply of crude oil, water, coal, copper plates, and iron plates. The area produces sulfur, sulfuric acid, batteries, and plastic. The area needs to be at least 30 tiles high and 15 tiles wide.

1. Producing petroleum gas. Add a small underground segment to the crude oil pipeline using pipes to ground, at least one high, so that you can cross over the pipe. 

2. Next, build a horizontal pipe segment for the crude oil that is ten to fifteen long and centered on the southward exit. 

3. Using cursor mode, place two oil refineries directly south of the pipe without a gap. The refineries need to be facing south (todo: verify direction) and they can be touching or not. The horizontal pipe can be extended to add more refineries. The horizontal pipe extending beyond the limits of the refineries will ensure that at least one part of the pipe interfaces with the refinery crude oil inputs.

4. Place small or medium electric poles along the north side of the horizontal pipe. Their supply area reaches over the pipe and covers the refineries.

5. Select the oil refineries using cursor mode and set their recipes to basic oil processing. If everything is set up correctly, you will hear the building operate for a few seconds with the sound of rushing fluids and smoke being blasted from the chimney. If unsuccessful, check that there is oil in the pipe, that there is power in the electric poles, and that the refineries have the correct rotations.

6. Along the south walls of the refineries, the petroleum gas outputs are on the west corners. In order to access all outputs together, add a new horizontal pipe running along the south walls of the refineries without a gap, covering the entire row. This pipe will begin filling with petroleum gas immediately and the refineries will resume operation.

7. To one end of the new pipe, place a storage tank. The best place to place it is on the north side, in line with the refineries. It will be used to monitor the gas levels in the system. 

8. Producing sulfur. The sulfur production will be on the west side, due to the orientation of chemical plants that produce sulfur. Place a chemical plant south of the petroleum gas pipe, without a gap, at the west end of the pipe. Rotate the chemical plant to make it face east (todo: verify direction).

9. Lay down the third horizontal pipe, exactly three units along the south wall of the chemical plant. Then extend it one more tile to the west. This will be a water pipe.

10. On the west wall of the chemical plant, make the north and south pipes wrap around the corners so that they can interface with the two chemical plant inputs. Make sure to leave the middle west tile empty so that the two pipes do not connect to each other. If petroleum gas has entered the southern pipe, it needs to be flushed out or the pipe must be rebuilt from scratch.

11. Bring down a power from the west side of the refineries and then set the chemical plant to produce sulfur. If everything is set up correctly, you should hear the plant function. The same setup can be copied to the east and west to produce more sulfur although a single plant is usually enough.

12. Producing sulfuric acid. Add an underground pipe facing north to the western corner of the water pipe so that pipe has a vertical segment that you can cross over. The gap needs to be 5 tiles high.

(The rest of this entry is being written).



# [Next page: "Chapter 15: Electricity part 2: Larger electric poles, solar power, and accumulators"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-15%3A-Electricity-part-2%3A-Larger-electric-poles%2C-solar-power%2C-and-accumulators)