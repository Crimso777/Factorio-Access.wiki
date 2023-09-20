# Nuclear Power Intro

Nuclear power is a relatively complex but highly effective way to generate electricity. In a nutshell, nuclear power requires you to mine and process uranium to create fuel cells, which are consumed by nuclear reactors. The reactors put out heat, which is transferred to heat exchanger units via special solid heat pipes. The heat exchangers, similar to boilers, take heat and water to create steam, but at high temperature. The high temperature steam is consumed to generate power at steam turbines, which are essentially high temperature steam engines.

All these processing steps are worth the effort because a single nuclear reactor produces enough heat to produce 40 megawatts of electricity by itself, while putting multiple reactors side by side multiplies their effectiveness. For example, four reactors arranged in a 2 by 2 square produce a total of 480 megawatts of heat instead of the 160 megawatts they would have produced individually. 

Nuclear material in vanilla Factorio does not damage players. 


# Mining and processing uranium
To mine uranium ore, you need an electric mining drill that is supplied with sulfuric acid. The acid requires oil and iron to produce, so it likely needs to come from your oil processing area. Usually it is a good idea to connect to uranium mines with trains, where one fluid wagon carries sulfuric acid to the mine and one or more cargo wagons carry the uranium ore back.

Uranium ore is processed inside a centrifuge. One centrifuge needs 4 electric mining drills to keep it continuously working. The refining process has a 99.3% chance to produce 1 unit of uranium-238 and a 0.7% chance to produce 1 unit of uranium-235. While the second material is rare, you only need small amounts of it anyway. In fact, one centrifuge is usually enough to keep one nuclear reactor continuously supplied.

The processed uranium-238 and uranium-235 are then processed along with iron plates inside a regular assembling machine and this produces uranium fuel cells.

# Nuclear reactor
One uranium fuel cell is consumed by a nuclear reactor in exactly 5 minutes. During this time, the reactor continuously generates heat, which increases its temperature. In Factorio, this type of generated heat is never lost to the environment. The temperature of the nuclear reactor begins at 15 degrees centigrade and can increase all the way up to 1000 degrees centigrade, after which excess heat is dumped without damaging anything. The reactor itself also takes no damage from overheating, but this makes it vulnerable against any other form of damage. If a nuclear reactor is damaged too much by other sources while it is above 900 degrees in temperature, it will explode violently and destroy everything within 10 to 100 tiles, including other reactors.

