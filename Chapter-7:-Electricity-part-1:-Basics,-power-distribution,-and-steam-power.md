# [Previous page: "Chapter 6: Fluid handling part 1: Fluid behavior and pipes"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-6%3A-Fluid-handling-part-1%3A-Fluid-behavior-and-pipes)



# Electricity
Nearly every machine that is not a burner machine requires electricity to operate. Importantly, this includes labs, and so to start researching new technologies, you'll first need to start generating electricity. 

Electricity is generated and distributed only when machines are connected to power networks using electric poles. Every power network consists of one or more electric poles that are interconnected. The momentary electricity supply and demand is identical across a network.

Electrical machines consume power at different rates over time depending on the machine and whether they are operating or idle. At a given moment, if the total electricity supply in a system is higher than the demand, the electricity generating devices work to recharge any available batteries before they slow down and use less fuel. If the electricity demand is higher than the supply, all power-using machines slow down equally, at a rate according to the severity of the shortage.

The first available device for electricity generation is the steam engine, while later on technologies can be unlocked to obtain solar panels, power storage systems (accumulators), and nuclear power systems.


# Steam
Steam is evaporated water and it is the only means to generate power at the start of the game by producing it in boilers and releasing it in steam engines. It behaves just like other fluids in the sense that in flows in pipes and spreads out across fluid systems. Its temperature and pressure are stable over time regardless of the fullness of its pipes. It does not mix with other fluids and trying to do so results in a warning. 

# Boiler
A boiler is a 3x2 burner device that consumes burner fuels and produces steam. The boiler can be fed water at either of the pipe interfaces that are located at its back corners and are facing its shorter sides. Excess water can pass through the boiler from one short side to the other. When it has fuel, the boiler outputs steam at a pipe interface located at the middle tile of its wider front side and it makes a slight noise. It keeps going until it runs out of fuel or water, or its steam output is full. Meanwhile, inserters can feed fuel into a boiler from any side. One boiler produces enough steam over time to supply precisely two steam engines that are running at full capacity.


# Steam engine
Steam engines are 3x5 machines that generate power by releasing steam. The steam can be fed in through either of the pipe interfaces located at the middle tiles of its shorter sides, and the steam can also pass through them. 

When a steam engine has steam inside it and is connected to an electric system with nonzero power demand via electric poles, it will start to release steam exactly as much as needed and make hissing noises. Therefore the easiest way to test a steam engine is to place a small electric pole next to the wider side of the steam engine and to place any electric inserter next to the pole to create a small power demand. This demand-matching behavior of steam engines ensures that no steam is wasted.

A single steam engine can produce 900 kilowatts of power, which means one or two steam engines are enough for a basic early game electric system. However, eventually a base tends to require the power equivalent of dozens of steam engines and so other power sources may become more preferable.


# Instructions for setting up boilers and steam engines

1. Make sure to have a large clear area to set up the machines. Notably, choose a spot a little far from the water side so that there is space. 

2. You can determine that an area is clear by setting the scanner to read ALL entities and running it once. When sorted by distance, if the nearest entity is more than 10 tiles away, it means you have about 10 tiles of free space in a circle around you.

3. Place the 3x2 boiler without rotating it so that you know that the steam output is facing north and the water inputs are on the west and east sides.

4. Move to the south of the boiler, just next to it. 

5. Grab the 3x5 steam engine from your inventory and enable cursor mode so that you hold it freely and from the top left corner. Note that the graphical preview of cursor mode is incorrect.

6. Move the cursor to the upper middle tile of the boiler. The reader should identify this tile as the steam output.

7. Move the cursor 1 to the west so that the center of the steam engine preview is now aligned with the boiler steam output. Note that the graphical preview of cursor mode is incorrect.

8. Move the cursor north 5 tiles so that the entire length of the steam engine has passed the boiler and they are now end to end.

9. Try to place the steam engine. Ideally, this should work. If not, there may be obstacles in the area north of the boiler. You can go there and check with the scanner.

10. Assuming you set up the offshore pump nearby, connect water pipes to the boiler from its east or west side, from the inputs on the southern corners. 

11. Add wood or coal to the boiler. If everything is correct, you should now hear the boiler work for a few seconds until the steam storage fills up.

12. To test the steam engine, add a small electric pole directly east or west of it. Then add a regular electric inserter next to the electric pole to create a tiny continuous electric demand. If everything is correct, you should now hear the steam engine running nonstop at minimum speed.

Extras:

13. While you are there, why not add a second steam engine above the first one, since one boiler supports two steam engines? One again with the steam engine in hand, find the northern steam output of the first steam engine. This time the output is also an input, since steam can pass through the engine. Move one tile west and five tiles north and place the engine. Make sure it is connected to the electric grid by placing a small electric pole near it, north of the first electric pole.

14. On a tile directly south of the boiler, place a burner inserter facing south. Below the inserter place a chest so that you can have a large fuel supply in it to feed the boiler. Note that the inserter will not insert more than five units of fuel at a time but will keep refueling the boiler until the chest is empty. Instead of a chest, or leading to the chest, you can also add a transport belt carrying coal from a coal patch.



# Electric poles
Factorio has electric poles of various types, although only small electric poles are available at the start. Each electric pole type has a limited supply area around it and a limited connection area around that. Machines with at least one of their tiles located in the supply area of an electric pole will automatically be able to supply or receive power from the pole's network. Meanwhile, if the connection areas of any two electric poles overlap, they will automatically connect with each other using copper wires that appear for free. In Vanilla Factorio, any power pole can handle any amount of power.

# Small electric pole
The small electric pole is the first available variant. Its size is 1x1 and its supply area is 5x5, centered on the pole, which means that machines need to be either directly next to the pole or 1 tile away including diagonals. The wire reach is listed as 7.5 tiles, which means that small electric poles can be slightly spaced out such that their supply areas do not overlap while they remain connected. This is useful for carrying power across long distances, but in general it is useful to have only up to 4 empty tiles between any two small electric poles, so that everywhere around them is powered.

# Tips for building with electric poles
* The preview of an electric pole states whether or not it is connected, which refers to whether it is connected overhead to any other electric poles.
* It is possible to have a disconnected electric network where two or more electric poles are connected to each other, but not to the main electric grid where your steam engines are connected. The best way to figure this out is to hover the cursor over an electric pole. If there is a grid connection, the pole with definitely have more than zero kilowatts running through it because even idle machines draw a tiny amount of power.
* If you want a continuously powered area, there needs to be four tiles between every two small electric poles.
* It is enough for only a corner of a building to be powered for the whole building to count as powered.
* If you want to carry electricity across a medium distance, spacing out the poles as far as they go is useful. 
* To place a line of electric poles in a spaced out way, the best tactic is to walk in parallel to the row where the poles are placed and to turn sideways each time to place them. For example, say you want to extend your electric grid eastward. Stand north of the last placed pole. Keep walking east with the pole in hand until it says "not connected". At this point, place the next pole on your south, which will be half tile closer, making it connected. Repeat this.

# [Next page: "Chapter 8: Technology tree, labs, and science packs"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-8%3A-Technology-tree%2C-labs%2C-and-science-packs)