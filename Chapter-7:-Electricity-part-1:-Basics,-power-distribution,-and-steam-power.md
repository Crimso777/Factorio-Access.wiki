# [Previous page: "Chapter 6: Fluid handling part 1: Fluid behavior and pipes"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-6%3A-Fluid-handling-part-1%3A-Fluid-behavior-and-pipes)



# Electricity
Nearly every machine that is not a burner machine requires electricity to operate. Importantly, this includes labs, and so to start researching new technologies, you'll first need to start generating electricity. Electric energy needs to be distributed using power poles and every set of interconnected power poles forms one electrical system, which can be monitored by clicking on any of its power poles.

Electrical machines consume power at different rates over time depending on the machine and whether it is operating or idle. At a given moment, if the total electricity supply in a system is higher than the demand, the electricity generating devices work to recharge any available batteries before they slow down and use less fuel. If the electricity demand is higher than the supply, all power-using machines slow down equally, at a rate according to the severity of the shortage.

The first available device for electricity generation is the steam engine, while later on technologies can be unlocked to obtain solar panels, power storage systems (accumulators), and nuclear power systems.

# Electric poles
Factorio has electric poles of various types, although only small electric poles are available at the start. Each electric pole type has a limited supply area around it and a limited connection area around that. Machines with at least one of their tiles located in the supply area of an electric pole will automatically be able to supply or receive power from the pole's network. Meanwhile, if the connection areas of any two electric poles overlap, they will automatically connect with each other using copper wires that appear for free. In Vanilla Factorio, any power pole can handle any amount of power.

# Small electric pole
The small electric pole is the first available variant. Its size is 1x1 and its supply area is 5x5, centered on the pole, which means that machines need to be either directly next to the pole or 1 tile away including diagonals. The wire reach is listed as 7.5 tiles, which means that small electric poles can be slightly spaced out such that their supply areas do not overlap while they remain connected. This is useful for carrying power across long distances, but in general it is useful to have only up to 4 empty tiles between any two small electric poles, so that everywhere around them is powered.

# Steam
Steam is evaporated water and it is the only means to generate power at the start of the game by producing it in boilers and releasing it in steam engines. It behaves just like other fluids in the sense that in flows in pipes and spreads out across fluid systems. Its temperature and pressure are stable over time regardless of the fullness of its pipes. It does not mix with other fluids and trying to do so results in a warning. 

# Boiler
A boiler is a 3x2 burner device that consumes burner fuels and produces steam. The boiler can be fed water at either of the pipe interfaces that are located at its back corners and are facing its shorter sides. Excess water can pass through the boiler from one short side to the other. When it has fuel, the boiler outputs steam at a pipe interface located at the middle tile of its wider front side and it makes a slight noise. It keeps going until it runs out of fuel or water, or its steam output is full. Meanwhile, inserters can feed fuel into a boiler from any side. One boiler produces enough steam over time to supply precisely two steam engines that are running at full capacity.

# Steam engine
Steam engines are 3x5 machines that generate power by releasing steam. The steam can be fed in through either of the pipe interfaces located at the middle tiles of its shorter sides, and the steam can also pass through them. 

When a steam engine has steam inside it and is connected to an electric system with nonzero power demand via electric poles, it will start to release steam exactly as much as needed and make hissing noises. Therefore the easiest way to test a steam engine is to place a small electric pole next to the wider side of the steam engine and to place any electric inserter next to the pole to create a small power demand. This demand-matching behavior of steam engines ensures that no steam is wasted.

A single steam engine can produce 900 kilowatts of power, which means one or two steam engines are enough for a basic early game electric system. However, eventually a base tends to require the power equivalent of dozens of steam engines and so other power sources may become more preferable.


# [Next page: "Chapter 8: Technology tree, labs, and science packs"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-8%3A-Technology-tree%2C-labs%2C-and-science-packs)