# [Previous Page: Rocket Construction and the Late Game](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-20%3A-Rocket-Construction-and-the-Late-Game)

# Nuclear Power Intro

Nuclear power is a relatively complex but highly effective way to generate electricity. In a nutshell, nuclear power requires you to mine and process uranium to create fuel cells, which are consumed by nuclear reactors. The reactors put out heat, which is transferred to heat exchanger units via special solid heat pipes. The heat exchangers, similar to boilers, take heat and water to create steam, but at high temperature. The high temperature steam is consumed to generate power at steam turbines, which are essentially high temperature steam engines.

All these processing steps are worth the effort because a single nuclear reactor produces enough heat to produce 40 megawatts of electricity by itself, while putting multiple reactors side by side multiplies their effectiveness. For example, four reactors arranged in a 2 by 2 square produce a total of 480 megawatts of heat instead of the 160 megawatts they would have produced individually. 

Nuclear material in vanilla Factorio does not damage players. Nuclear power is doable in Factorio Access but more work needs to be done to bring access to information such as temperatures.


# Mining and processing uranium
To mine uranium ore, you need an electric mining drill that is supplied with sulfuric acid. The acid requires oil and iron to produce, so it likely needs to come from your oil processing area. Usually it is a good idea to connect to uranium mines with trains, where one fluid wagon carries sulfuric acid to the mine and one or more cargo wagons carry the uranium ore back.

Uranium ore is processed inside a centrifuge. One centrifuge needs 4 electric mining drills to keep it continuously working. The refining process has a 99.3% chance to produce 1 unit of uranium-238 and a 0.7% chance to produce 1 unit of uranium-235. While the second material is rare, you only need small amounts of it anyway. In fact, one centrifuge is usually enough to keep one nuclear reactor continuously supplied.

The processed uranium-238 and uranium-235 are then processed along with iron plates inside a regular assembling machine and this produces uranium fuel cells.

# Nuclear reactor
The nuclear reactor is a large and expensive 5 by 5 building that consumes uranium fuel cells to generate heat. One uranium fuel cell is consumed by a nuclear reactor in exactly 5 minutes. During this time, the reactor continuously generates heat, which increases its temperature. In Factorio, this type of generated heat is never lost to the environment. The temperature of the nuclear reactor begins at 15 degrees centigrade and can increase all the way up to 1000 degrees centigrade, after which excess heat is dumped without damaging anything. The reactor itself also takes no damage from overheating, but this makes it vulnerable against any other form of damage. If a nuclear reactor is damaged too much by other sources while it is above 900 degrees in temperature, it will explode violently and destroy everything within 10 to 100 tiles, including other reactors that may also explode if overheated.

The heat pipe connections of the nuclear reactor are at the corner and middle tiles, with 3 connections per side. If two reactors are side by side such that they share 3 connections, both of them receive a neighbor bonus which produces the heat produced by another 40MW per reactor. Every shared side will give another neighbor bonus such that a reactor can produce 160MW by itself when 3 sides have neighbors, and also 200MW with 4 neighbors, although being completely surrounded makes it impossible to reach the reactor with inserters.

# Heat pipes
Heat pipes connect like regular pipes although they are more like solid metal rods. They are used to collect heat from reactor connections and deliver heat to exchanger connections. Heat itself does not behave like a fluid. Instead, it moves incrementally and gradually across every heat connection, depending on the temperature difference. Heat pipes also end up storing heat, and can go up to 1000 degrees centigrade without taking damage. However, as heat is being produced and consumed across a pipe, there is a limit to how much heat can flow through. The limit is decreased by the distance from the reactors and the number of heat exchangers consuming heat along the way. On the other hand, making heat pipes thicker, by running multiple pipes side by side, provides more heat throughput and pushes up the limit.


# [Next Page: None yet]()