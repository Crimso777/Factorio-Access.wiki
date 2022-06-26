# Welcome to the wiki

Welcome to the Factorio Access wiki! This page discusses what Factorio is about, how to install Factorio and add the Factorio Access mod to it, and what the Factorio Access controls are. After that the basics of Factorio are introduced, including topics like resources, research, and machines. Entries in this wiki start from the basics and then include various details. More mechanics are unlocked in the game as you go deeper through the research tree, but for now the wiki is limited to the early game. The wiki is also a work in progress so we will continue making improvement and your suggestions and feedback are welcome! Discussions about the wiki can be made on Factorio Access Discord server!

While entries in the wiki can be read individually, but they have also been placed under chapters that are ordered by how soon you are expected to encounter the subject of each entry.



# Factorio intro

Factorio is a game where you build your own factory piece by piece. You assume the role of an engineer whose spaceship has crashlanded onto an alien planet called Nauvis. There are various ores, trees, rocks, and lakes around you. In addition, sometimes there are dispersed communities of large alien ground insects collectively known as “biters”.

Your ultimate goal is to build yourself a new rocket so that you can leave the planet. However, your engineering database does not have the technology available for building a rocket. In fact, you have hardly any technologies available to you at all! Therefore, you will first have to set up some self-sufficient research labs and unlock all the technologies you need, one by one.

The good news is that you are a very skilled engineer who can craft a lot of things quickly by hand, and you also know enough basic crafting recipes to get your first lab running.

The first thing you will need to do is to mine some metals and start smelting them. You have some fuel burning machines available to you at the start and a steady coal supply would be useful. You will need to gather some resources and do some crafting by hand. This way you can build your first electric power system, which will support your first research labs. As you do research, you will unlock new technologies that will help you automate the production of further research, and other technologies that will unlock new mechanics.



# Installing Factorio and Factorio Access

To install the full version, follow the instructions below for the .zip file install.

To update to the most recent patch, follow the instructions below for the patch install.


## .zip file install

1. Download "Factorio Access.zip"
2. Open the .zip file and copy its contents
3. Navigate to the folder you have factorio installed.  It should already contain a /bin folder, a /data folder etc.  
4. Paste the files into your factorio folder
5. That's it!  You are now ready to run launcher.exe in admin mode
6. If you are a jaws user you may want to copy Factorio.jkm from the .zip into your JAWS settings folder in your user appdata. An example file path is `C:\Users\Crimso\AppData\Roaming\Freedom Scientific\JAWS\2022\Settings\enu\`



## Patch install

1. Download control.lua, data.lua, and config.ini 
2. Navigate to your Factorio folder
3. Go to mods/FactorioAccess_0.0.1
4. Paste both control.lua and data.lua in this folder
5. Navigate back to your factorio folder
6. Go to the /config folder
7. Paste config.ini into this folder
8. All done!  You can now run launcher.exe in admin mode to play the game with the new patch


# Factorio Access controls

Movement:  W A S D

note: When you change direction, your character doesn't immediately move a tile in that direction.  Think of it like turning your head before taking a step.

Change movement mode: CONTROL + W

Note the 3 movement types are as follows:

   1- Telestep: Press a direction to turn in that direction, then continue pressing in that direction to move

   2- Step-By-Walk:  This mode is similar to Telestep, however the player character will physically take steps in the direction chosen.  The biggest difference is footsteps.

   3- Smooth-Walking: In this mode the character will move similarly to in a sighted game.  The player will be notified if they run into something, but otherwise will not be notified of entities they are passing.  Very fast, and great for getting around!

Mine: X

Open a building's menu: [

Open Inventory: E

Speak cursor coordinates: K

Place building: [

Rotate: R

Note: If you have something in your hand, you will rotate that.  Otherwise you will rotate the building your cursor is over.

Additional Note:  The first time you press the rotate key, it will simply say the direction a building is facing.  Subsequent presses will actually rotate the building

Cursor mode: I

Increase cursor size: CONTROL + I

Decrease cursor size: CONTROL + SHIFT + I

note: You must be in cursor mode for the size of the cursor to make any difference

Jump cursor to character: J

Teleport player to cursor: shift T

Quickbar: Any number key

Recalibrate: CONTROL + END

Note: If you zoom in and out frequently, you should also recalibrate in order for certain actions like mining and opening buildings to work

Scan for nearby entities: END

navigate scanned entity list: PAGE UP and PAGE DOWN

Change scanned category:  CONTROL PAGE UP and CONTROL PAGE DOWN

Change Sorting mode for scanned list: SHIFT + PAGEUP and SHIFT + PAGEDOWN

Repeat scanned entry: HOME

Move cursor to scanned target: CONTROL + HOME

Note: This only works while in cursor mode

Time of day and current research: T

Save game: F1

While in a menu:

Note: Many functions are implemented only in the inventory screen, such as shift tab and item information.  Soon these features will be in building menus, but for now it is expected behavior

Change tabs within a menu: tab/shift tab

Select Item: [

Coordinates of current inventory slot: K

Crafting components required: K

Item information: L

Craft 1 item: [

Craft 5 items: ]

Craft as many items as possible:  shift [

Unqueue 1 item:  [

Unqueue 5 items: ]

Unqueue all items:  shift [

Smart Insert/Smart Withdrawal: SHIFT + LEFT BRACKET


note: This will insert an item stack, or withdraw an item stack from a building.  It is smart because it will decide the proper inventory to send the item to.  For instance, smart inserting coal into a furnace will attempt to put it in the fuel category, as opposed to the input category.

In item selector:

Press Left-Bracket or s to select a category.

Press W to jump to previous category level

Press A and d to select a category from the currently selected tier.

Set Quickbar #: CONTROL any number



# Chapter 1: Gameplay basics

## Items
Everything you do in Factorio is related to items. You either need to acquire them, store them, move them, process them, or use them. Engineers, chests, and machines can hold various items, each with their own inventory. In addition, items can be placed on the ground as small individual entities and some items such as machines can be deployed at full size.

## Inventory
The engineer has a fairly large inventory that can hold thousands of items. The inventory is divided into a few dozen slots, where each slot can only hold a single item type at a time. Items of the same type are stacked together into the first available slot. Once a stack is full, items of the same type will start filling a new slot. Maximum stack sizes vary per item. As notable examples, ores have a stack size of 50, and metal plates have a stack size of 100. Also, the engineer's inventory is automatically sorted by item type.

Other entities in the game have inventories too. For example, chests can hold lots of different items of any type, while machines tend to have inventory slots reserved for items with special functions, like a furnace having one slot each for the ore input, smelted output, and fuel.

## Machines and buildings
Machines are the entities you build to help you move and make items and various machines are needed to eventually build a rocket. Most machines can be crafted by hand and be carried in stacks just like other items. Machines can vary in size from 1x1 to 9x9 when placed, with the larger machines often being called buildings despite them not being enterable. Therefore the guide may use the terms machine and building interchangeably.

Most machines require energy to work, either in the form of burner fuels or in the form of electricity.

At the start of the game, the machine recipes available to you include several burner devices, as well as transport belts, labs, and also the machines used for setting up steam power.

## Technology and Progression
The first few hours of Factorio are about getting your bearings and then setting up your first electricity production and your first science labs. After that, the big picture of your progress is best represented by how far you have advanced through the technology tree, which has several partially-interconnected branches that eventually lead up to unlocking the rocket silo that builds space rockets. Therefore, progress in Factorio is dependent on doing research, and doing research is dependent on keeping your labs supplied with electricity and research equipment. The research equipment is in the form of science packs, which are experiment kits that are crafted using various items. Since subsequent technologies require greater and greater numbers of science packs to research, the engineer needs to build up a a collection of support buildings, which tends to evolve into a large automated factory. 

As research continues, almost every new technology unlocked introduces new items or systems that tend to be required for the production of more advanced science packs. Therefore at heart of Factorio's progression is the engineer alternating between the phase of unlocking new systems and playing around with them, and the phase of using the newest systems to research and unlock the next systems. Meanwhile, the engineer's overall technology level can be referenced using which science pack is currently required by the labs. There are five main science pack types that are unlocked mostly in order, while the military science packs emerges early on in the game as an optional parallel path to follow. As for pinpointing where you are along the tech tree, while there is limited consensus about this, the early game of Factorio is often said to cover progress from the start up until when you begin oil processing. Similarly, the late game is said to begin when you have started the production of all five main science packs and the construction of the space rocket (which is a separate, final task) looms on the horizon.


# Chapter 2: Resources and mining

## Resources
You can find several resources around you on Nauvis. First of all, you can salvage parts of your shipwreck. Then you have trees and rocks that you can chop or mine, and lakes with fish in them. Finally, there are patches of various ores.

## Ores
Ores can be found in large patches on the ground. Ore can be mined by hand or using a mining drill, and sometimes these patches are covered by trees. Ore patches can be directly next to one other, but their ore tiles will never mix.

## Mining
Ores can be mined by hand at ore patches, one piece at a time, while some ores can be collected from mining large rocks. Alternatively, ores can be mined using mining drills, which include the smaller and slower burner mining drills and the larger and faster electric mining drills. A mining drill can only be placed if its collection area contains any ores and it will keep mining ores one piece at a time until their collection area is depleted. If there are multiple types of ore patches within a mining drill's collection area, it will produce multiple ore types, which can cause problems unless the ores produced are separated using some sort of filtering.

## Iron
Iron ore can be smelted in furnaces to get iron plates, which are the key raw material for crafting almost anything. Smelting five iron plates yields one steel plate, and steel is needed for a lot of things too. In Factorio, you can never have enough iron.

## Copper
Copper ore can be smelted in furnaces to get copper plates, which are mostly turned into copper wire, used to craft power poles and various circuits.

## Coal
Coal can be mined and directly used as a fuel in any burner device like furnaces, boilers, and vehicles. Coal is also used for making plastic and various explosives.

## Stone
Stone is used to craft basic furnaces, stone bricks, and landfill. Bricks are needed to craft walls, paths, concrete, and some buildings and machines.

## Uranium
Uranium is a mid-game resource used for nuclear applications, including energy and weapons. Mining uranium ore requires an electric mining drill that is being fed sulphuric acid via pipes. Chemical science must be unlocked to process uranium in centrifuges.

## Oil
Oil is a resource that spawns in patches as well, with each patch having a handful of oil pools. Uniquely, instead of mining drills it requires pumpjacks to extract, and pumpjacks output directly into pipes. While the pumpjacks lose yield over time, they never completely run out.

Oil spawns far away from the starting area by design and it can be transported as a fluid using pipes or trains. It can also be put in barrels to be transported in item form.

Oil processing is unlocked in the mid-game and it is necessary to do chemical science and later science. Oil-derived products include lubricant, solid fuel, sulfur, and plastic.

## Water
Lakes of water come in all shapes and sizes on Nauvis. Water can be extracted infinitely from any water tile using an offshore pump, which uniquely requires no fuel or electricity and it outputs vast amounts of water into pipes.

You can’t pass through water bodies, except for shallow water, which does not appear with default settings.

## Tree
Trees can be found alone or in groups of varying sizes. They can easily be chopped to give you wood. There is no way to regrow them.

## Rock
Rocks can be found in some areas. They can be mined to give you large amounts of stone at once. Huge rocks also give you good amounts of coal, which can help a lot at the start of the game.



# Chapter 3: Basic burner devices.

## Burner devices.
These devices are usually the first machines you use before you set up electricity. They operate by consuming burner fuels, which include wood, coal, and various processed fuels such as solid fuel. Due to energy content differences, coal lasts twice as long as wood and processed fuels last even longer. The burning of a partially consumed fuel is halted while a burner device is idle, hence no fuel is wasted unless the device is picked up. The burner devices that are important at the start of the game are stone furnaces, burner mining drills, burner inserters, and boilers. Other burner devices include vehicles.

## Stone furnace.
Stone furnaces require a fuel and a smeltable resource, such as iron ore, and output a smelted resource after a few seconds. The furnace can hold up to a stack of each three item types. Inserters can be used for automatically add or remove items.

## Burner mining drill.
A burner mining drills is a 2x2 machine that consumes fuel to work. It can only be placed on ore patches and its collection area is the four tiles directly under it. A mining drill's output chute drops mined ores on the tile in front of it, and the drill can be rotated to face any of four directions.

Items on the floor do not stack and will block your drills, but you can place a chest or a transport belt in front of the drill to have it output to them instead. You can also place furnaces or other drills in front of drills.



# Chapter 4: Inserters part 1: Inserter logic and burner inserters.

## Inserter basics.
Inserters are single-tile machines that can take and place items automatically. They are essentially robotic arms with grippers and they operate by swinging back and forth. They can face four directions.  In Vanilla Factorio, almost every inserter takes from the tile in front of it and places on the tile behind it. The only exception to this is the long-handed inserter, which takes from exactly 2 tiles ahead and places on the tile exactly 2 behind it. Inserters can take from or place into any machine, as well as transport belts and chests, which makes them essential to nearly all automated systems.  Most inserters can hold only one item at a time but with technology upgrades the base capacity can reach three items. All inserters use electricity, with the exception of burner inserters.

Inserters are particularly useful for moving items between machines and chests. In addition, they are great for moving items on and off of transport belts, where the inserters always place items on the lane farther away from them and can take items from both lanes with priority being given to the nearest. Note that slower inserters are sometimes not fast enough to catch items that are moving on faster transport belts, or items going around corners.

## Inserter logic.
Usually an inserter automatically picks up only the items that are relevant to its destination machine. For example, an inserter feeding a lab will only pick up science packs. Furthermore, inserters deliberately stop after placing only a handful of items into their destination machines so that items can remain on the source tile (like a belt or a chest) for other inserters to pick up too. This restriction does not apply to filling and/or emptying chests and/or belts to each other. Meanwhile, multiple inserters emptying the same source tile will usually take turns in picking up items so that the sources are equally shared.

## Burner inserter.
Burner inserters (grey) use burner fuels to move and they can automatically refuel themselves if they pick up a burner fuel from a belt or a chest while their fuel level is low (but they cannot take fuel out of other burner devices to refuel themselves). For reference about their fuel consumption rate, one piece of coal provides enough fuel for fifty seven swing cycles. When newly placed, burner inserters begin operating with a tiny amount of free energy inside them. Meanwhile, the problem of having to constantly refuel burner inserters makes it difficult to use them at large scales unless they are moving burner fuels. An ideal place to use them is when feeding coal to boilers or refueling burner mining drills that produce coal. They are the slowest of all inserters and fuel-inefficient compared to electrical inserters.



# Chapter 5: Transport belts part 1: Segments, lanes, and other basics.

## Transport belt.
Transport belts are single-tile machines that can transport items automatically. They are flat conveyor belts that uniquely require no energy source and are actively running in one direction when placed. They can face any of four directions and have two parallel lanes on them. Multiple belt units placed end-to-end can form large belt segments that seamlessly connect if they are all facing the same direction. In the context of this guide, we will refer to one belt segment as one or more consecutive transport belt units that are added end-to-end in a straight line.

## Items on belts.
Items on belts exist as non-stacking entities just like items on the floor and they can also be picked up by a nearby engineer (by pressing “F”). Items on a belt will travel along the belt's direction until they stop either by reaching the end of their lane without falling onto the floor or by bumping into other items that are already stopped, hence forming queues along the belt’s two lanes. A belt unit can hold up to four items per lane and a belt segment that has no empty spaces left on it is said to be compressed. Items can be placed on and off of belts only via inserters, with the exception of mining drills being able to drop ores directly onto them. Inserters always place on the lane that is farther away from them and drill always place on the lane that is nearer to them. Inserters can pick up from both lanes with priority being given to the nearer lane.

## Transport belt system.
Transport belt segments can be arbitrarily long. Meanwhile, transport belts can form corners where they turn at right angles and they can form loops or also form sideloading junctions where they pour items onto each other. Furthermore, they can be combined with underground belts and splitters to make complex belt systems. If an area has many belts going all over the place without any particular alignment, the popular term used among engineers to describe it is "belt spaghetti". A common concern in belt systems is lane management because certain interactions between belts and inserters cause items to change lanes. Therefore, unless you dedicate only one item type per belt, special care is needed to keep different items on their correct lanes. Another concern for systems with multiple items per belt is the belt being filled up with unused items and preventing the transport of other items. This can be resolved partially using item filtering methods.

## Transport belt corner.
Belts can form corners and sideloading junctions by themselves. A corner is formed automatically when you place a belt unit such that you have the end of one segment pouring onto the start of another segment. The receiving belt unit becomes arced so that items going around corners preserve their lanes. The lanes on the corners run at different speeds such that items on both lanes go around the corner at the same time despite covering different distances. This temporary speed-up can make it difficult for slower inserters on corners to grab items.

## Transport belt sideloading.
A sideloading junction is formed if you have two belt segments that both pour onto the beginning of a third belt segment from opposite sides. A sideloading junction can also be formed if you have one or two belt segments that pour onto the middle of another belt segment rather than its beginning. Importantly, the items being poured at these junctions fall onto the nearest lane only. Since the contents of both lanes of the pouring belts are forced onto the same lane when sideloading, the lanes end up mixing. Items being poured wait for the items that were already on the belt before dropping. Due to this behavior, half of a belt being poured waits for its other half as two lanes get forced onto one, which effectively halves the capacity of the belt being poured.

A sideloading junction is useful when you have two belts with one item type each that you want to pour onto a single belt with a lane each for the two items. If you want to merge different belts without sideloading or losing any capacity, a splitter can be used instead of a sideloading junction.



# Chapter 6: Fluid handling part 1: fluid behavior and pipes.

## Fluid.
Factorio has various fluids such as water, oil, or sulfuric acid. Each fluid type has a precise temperature that does not change by itself over time for the sake of simplicity. Fluids can be held and transported mainly using pipes. Later in the game, other fluid handling options are unlocked, such as large storage tanks, steel barrels or fluid wagons on trains.

 A network of pipes and other pieces that all connect to each other is called a fluid system. In a fluid system with no pumps, the fluid will gradually spread out by itself to get equally distributed across the entire network in terms of fullness percentage.

Fluids are not supposed to mix with each other and so many actions that would lead to this are automatically denied. For example, a pipe unit cannot be placed directly between two pipe units that contain different fluids.


## Pipe.
Regular pipe units are 1x1 and are placed on the surface. They automatically connect with adjacent pipe units or pipe interfaces in up to four directions at the same time. There is no way to make adjacent regular pipes not connect up, which often leads to the requirement of spacing apart pipelines that contain different fluids. The engineer is unable to walk over or through regular through pipes.

## Pipe to ground / underground pipe.
Pipe to ground units are 1x1 and are also placed on the surface. They have fronts, which are the only faces where other pipes can connect, and they have backs which disappear into the ground. These pipes to ground allow you to build underground pipe segments. The underground segments must be straight and they are defined when the back faces of two pipes to ground are facing each other. Underground pipe segments are built for free and can be up to 10 tiles long and they can overlap with each other without mixing fluids. The engineer is able to walk and place other things over underground pipe segments.



# Chapter 7: Electricity part 1: basics, power distribution, and steam power.

## Electricity.
Nearly every machine that is not a burner machine requires electricity to operate. Importantly, this includes labs, and so to start researching new technologies, you'll first need to start generating electricity. Electric energy needs to be distributed using power poles and every set of interconnected power poles forms one electrical system, which can be monitored by clicking on any of its power poles.

Electrical machines consume power at different rates over time depending on the machine and whether it is operating or idle. At a given moment, if the total electricity supply in a system is higher than the demand, the electricity generating devices work to recharge any available batteries before they slow down and use less fuel. If the electricity demand is higher than the supply, all power-using machines slow down equally, at a rate according to the severity of the shortage.

The first available device for electricity generation is the steam engine, while later on technologies can be unlocked to obtain solar panels, power storage systems (accumulators), and nuclear power systems.

## Power pole.
Factorio has power poles of various types, although only small power poles are available at the start. Each power pole type has a limited supply area around it and a limited connection area around that. Machines with at least one of their tiles located in the supply area of a power pole will automatically be able to supply or receive power from the pole's network. Meanwhile, if the connection areas of any two power poles overlap, they will automatically connect with each other using copper wires that appear for free. In Vanilla Factorio, any power pole can handle any amount of power.

## Steam engine.
Steam engines are 3x5 machines that generate power by consuming and releasing steam, which can be fed in through their two opposite ends using pipes, and the steam can also pass through them. A single steam engine can produce 900 kilowatts of power, which is enough for a basic early game system, but eventually a base tends to require the power equivalent of dozens of steam engines.

## Boiler.
A boiler is a 3x2 burner device that can be fed water from its left and right sides using pipes, and the water can also pass through it. The boiler outputs steam at its front side. The steam behaves as a fluid that needs to be transported using pipes. Steam can be used in some chemical processes and to generate power. One boiler produces enough steam over time to supply precisely two steam engines that are running at full capacity.



# Chapter 8: Technology tree, labs, and science packs.

## Technology and science packs.
Technologies are unlocked by doing research by consuming science packs into your labs. Technologies are ordered in a tree, where each technology offers a new recipe or bonus and possibly access to later technologies. Subsequent technologies require more time and additional types of science packs to research.

Science packs represent research equipment and supplies that can be used in labs. They are crafted using various components and they are consumed by labs in large quantities for research. Science packs look like Erlenmeyer flasks with a colored liquid inside, and players often refer to different packs by their liquid color.

Factorio has five main science packs, which are the ones needed to eventually unlock the rocket silo. Each new science pack type is a little more complex to craft, requiring more crafting steps and sometimes new gameplay mechanics. These main science packs in order of being unlocked are automation (red) science, logistics (green) science, chemical (blue) science, production (purple) science, and utility (yellow) science.

There are also two optional science packs. One of them is military (black) science, used to develop advanced weapons, mainly to use against biters. The other optional science pack is space (white) science, which requires launching a rocket (and so beating the game) before being used for upgrade-based technologies.

Your progress through the tech tree in Factorio is largely reflective of your progress through a Freeplay game. While there is not a strict consensus about it, the early game is often regarded as the pre-automation phase, the automation science phase, and about half of the logistics science phase, up until around when you begin oil processing. The inclusion of oil products leads to the tech tree to significantly branch out during the mid game, which can be considered as the later logistics science phase and the entire chemical science phase. From here you can pursue production science and utility science as independent avenues. The late game is often considered to begin when you are conducting both production science and utility science. The late game continues after launching your first rocket, if you prefer to keep going with the sentiment that "the factory must grow", always.

## Lab.
A lab is a 3x3 building that is dome-shaped and is full of various robots that conduct experiments. It requires electric power and science packs to operate, and it automatically starts consuming the relevant science packs to do research when the engineer has selected a technology to pursue. Multiple labs can run at the same time to speed up research as long as they are sufficiently supplied.

When being supplied via inserters, labs take only two of every science pack at a time. You can put an inserter between any two labs to make the first one feed the second one such that it has two of each science pack. By extending this logic, it is possible to arrange labs in a tree structure, with only the "root" lab having to collect science packs from chests or belts and every other lab would collect its pack from its neighbor until reaching the root. Larger trees of labs require more or faster inserters between labs in order to keep up with the science pack consumption rate.


## Automation science pack.
The automation science pack recipe is available from the start of the game as the first main science pack (red). Players on reddit sometimes call it “red science” because of the color of the liquid.

It is the simplest to make, requiring only copper plates and iron gear wheels. The most important thing it unlocks is the assembling machine, which is core to automating production. However, the automation science phase itself can largely be completed using hand crafting.

## Logistics science pack.
The logistics science pack is unlocked using automation science packs and is the second main science pack (green). This science pack’s recipe requires transport belts and inserters. When you build a factory setup to produce these items, the game is actually encouraging you to start automating all of your production by pushing you to make large amounts of these two items. It also shows you that the items required to build the factories themselves can all be automated, making your life much easier. Until the mid game the only available automatic production is done using inserters and transport belts after all!

Logistics science opens up several branches of the technology tree including fluid handling, trains, cars, transport belt components, solar power, basic modules, and basic personal equipment.

## Chemical science pack.
The third main science pack (blue) is the chemical science pack, and it tends to be a challenge for new players since it requires new resources. Firstly it requires steel, which needs a ton of iron plates. More critically, chemical science requires basic oil processing but oil is located far away from the starting area on purpose. Chemical science research leads to a wide variety of technologies, including robotics, lasers, nuclear power, and upgraded machines.

## Production science pack.
The fourth main science pack (purple) is the production science pack and it is unlocked via chemical science. It is expensive, requiring large quantities of circuits and steel. Production science unlocks advanced versions of existing machines, advanced uranium processing techniques, and beacons.

## Utility science pack.
The fifth and final main science pack (yellow) is the utility science pack and it is unlocked via chemical science, which means you do not have to have ongoing production science to get into utility science. It is the most complex science pack to craft because it requires advanced oil processing and assembling machines working with both solid and fluid ingredients. Utility science is required to unlock various advanced personal equipment and advanced robotics, including the rocket silo.

## Military science pack.
The military science pack (black) is unlocked early on, using automation and logistics science. It is needed to research advanced weapons such as tanks, combat robots, flame weapons, personal defenses, and advanced turrets.

## Space science pack.
The space science pack (white) is unlocked after the rocket silo, and it requires launching satellites to generate, meaning that you officially complete a freeplay game before getting into space science. Space science packs are not used to unlock any new machines but they are used for infinitely repeatable technology research.



# Chapter 9: Inserters part 2: Electric inserters.

## Electric inserters.
Electric inserters apply the same logic as burner inserters. The main difference is that they cannot refuel themselves and stop working when power cuts out, which makes them risky to use when feeding boilers for steam power. However, at low power, they continue to work very slowly. The recipes for all inserters begin with crafting a regular inserter.

## Regular inserter.
The most commonly used inserters are the regular electric inserter (yellow). They are adequate for the majority of use cases and they are an ingredient for making any other electric inserter. They are faster than burner inserters and also they use far less electric energy than burner inserters use fuel energy. Regular inserters are fast enough to keep up with fast transport belts and most assembling machine recipes in the early game.

## Long handed inserter.
Long handed inserters are inserters at regular speed with long reach. Instead of picking up from the tile in front and placing on the tile behind, long handed inserters uniquely pick up from the second tile in front and place on the second tile behind, without interacting with any objects on the nearest two tiles. This makes them very useful for feeding machines that are surrounded by several belts with different ingredients on them. While long handed inserters benefit from the base inserter capacity bonuses, they have no special variants.

## Fast inserter.
When faster transport belts and assembling machines or demanding recipes start getting involved, regular inserters may not be fast enough to supply your machines or even to pick up items from fast-moving belts. In such cases, you may prefer switching to pairs of regular inserters side by side or just using fast inserters (blue) which are unlocked using automation science. Fast inserters can grab from any transport belts and can resupply most machines quickly enough.

## Stack inserter.
For highly demanding inserter applications such as loading trains, fast inserters may not be enough. In such cases, you can switch to stack inserters (green), which are both fast and have extra hand capacity by default. Stack inserters are unlocked with logistics science with a capacity of two items and their capacity can be increased up to twelve items via subsequent research upgrades.

## Filter inserter and stack filter inserter.
If you want to make an inserter pick up only specific items that you define, then you can use a filter inserter (purple), which is a special type of fast inserter. The default mode for inserter filtering is whitelisting, where you can define up to five filter slots to specify items that the inserter will pick up when encountered. If you switch to blacklisting, then the inserter will move to pick up any items except for the ones set in filter slots. If you want filter inserters with higher capacity, there is the stack filter inserter (white) which is limited to a single filter slot while having the same capacity as a stack inserter.



# Chapter 10: Transport belts part 2: Underground belts and splitters.

## Transport belt types and capacities.
While a regular transport belt (yellow) can move 15 items per second, fast transport belts (red) move 30 and express transport belts (blue) move 45. An alternative to using faster belts is using multiple slower belts in parallel with splitters used to balance them.

## Underground belts.
Underground belts are items that allow you to build straight belt segments underground. The advantage of having belts go underground is that they can pass under obstacles without colliding with them and multiple underground belts on the same tile will not collide with each other either. The item that is named as the underground belt is actually a 1x1 underground belt entrance chute with its front face having a belt going into it and its back face disappearing into the ground. The chute can face any of 4 directions and it can also be flipped to become an exit chut instead, with its front face having a belt moving outside instead of inside.

Underground segments are formed automatically and for free when you place an entrance chute and an exit chute in a valid configuration. For tier one (yellow) underground belts, the underground segment can be up to four tiles long before becoming invalid. The surface tiles above the underground belt segments are not interacted with, and are often used to run perpendicular belts that would otherwise collide with the belt segment that is now underground.


## Splitters.
Splitters are belt-based multi-purpose machines that allow creating complex belt systems with high throughputs. They are two tiles wide and can face four directions, with the back side having two belts entering (inputs) and the front side having two belts exiting (outputs). They always preserve the lanes of items on the input and output belts and their functions include the splitting, merging, balancing, and filtering of belts. Except for filtering, the current function of a splitter is automatically defined by which inputs and outputs are being used, without any additional configuration being needed. Unused inputs do nothing and unused outputs hold a few items like the end unit of a regular belt segment.


## Splitter Splitting.
The primary usage for a splitter is evenly splitting the contents of one or two input belts onto two output belts. This way, items flowing in from one source can be sent to multiple destinations. If the two input belts have different items, the two outputs usually get a mixture of both. If you set one of the outputs as the priority, the splitter will direct all items to it until it is full, which makes remaining items go to the other output. If both inputs and both outputs are being used, the function of the splitter can be described as balancing.

## Splitter Merging.
If a splitter has two input belts and one output belt, it will evenly merge the contents of the two belts. If a lane on the output belt is full, items moving on corresponding lane for both the input belts will stop. If you set one of the inputs as the priority, the splitter will collect all the items it can from there and it will take from the other input only to fill spaces that may get left when the priority input belt is not compressed.


## Splitter Balancing.
A common use for splitters is balancing the item flow on two belts that are reserved for carrying the same item. The splitter is placed on a point where the two belts are running side-by-side. From the splitter’s perspective, there are two inputs and two outputs. By taking the items equally, the splitter ensures that both inputs are being used. By distributing output items equally the splitter ensures that both outputs are being fed.

Balancing with splitters is not limited to only two belts. Many in the Factorio community have been developing fancy splitter combinations that allow perfectly balancing all sorts of transport belt combinations.

## Splitter Filtering.
A splitter can be set up to reserve one of its two outputs to a specific item, while all other items are directed to the other output. This is very useful for sorting out belts that have various items on them or that have their lanes get mixed up. Note that one output being full will likely block the other output too because the splitter has no internal buffer.



# Chapter 10: Transport belts part 2: Underground belts and splitters.

## Transport belt types and capacities.
While a regular transport belt (yellow) can move 15 items per second, fast transport belts (red) move 30 and express transport belts (blue) move 45. An alternative to using faster belts is using multiple slower belts in parallel with splitters used to balance them.

## Underground belts.
Underground belts are items that allow you to build straight belt segments underground. The advantage of having belts go underground is that they can pass under obstacles without colliding with them and multiple underground belts on the same tile will not collide with each other either. The item that is named as the underground belt is actually a 1x1 underground belt entrance chute with its front face having a belt going into it and its back face disappearing into the ground. The chute can face any of 4 directions and it can also be flipped to become an exit chut instead, with its front face having a belt moving outside instead of inside.

Underground segments are formed automatically and for free when you place an entrance chute and an exit chute in a valid configuration. For tier one (yellow) underground belts, the underground segment can be up to four tiles long before becoming invalid. The surface tiles above the underground belt segments are not interacted with, and are often used to run perpendicular belts that would otherwise collide with the belt segment that is now underground.



# Chapter 11: Assembling machines and automated production.

## Assembling machines.
The assembling machines is the key component for automating production in your factory. It is a 3x3 square machine with turning cogs and other parts sticking out of it. It can be configured to produce one recipe at a time.

Assembling machines rely on electric power and can have items inserted or removed from any of their nine tiles. The machine can hold up to a stack of each input and output. Level 1 assembling machines craft at half the speed of handcrafting. Higher level assembling machines craft faster and can use modules and process fluids but they consume much more power.

## Automation logic in Factorio.
Editor's note: This entry is yet to be written. It is meant to focus on tips on building production chains and finding bottlenecks.



# Chapter 12: Cars and Trains.
## Burner vehicles .
Burner vehicles in Factorio include cars, trains, and tanks. They are powered by burner fuels, which get consumed when the vehicle is accelerating. More processed fuels offer bonuses to the acceleration and top speed of burner vehicles. Picking up the vehicles deletes partially consumed fuels.
 
## Car
A car is a burner vehicle can be driven on walkable surfaces. It can go much faster than the engineer can run, but it can be difficult to steer. It has a machine gun on its roof that has a 50% higher rate of fire and two tiles longer range when compared to a handheld submachine gun. The car's trunk has 80 inventory slots of storage and inserters can interact with a car as with a chest. It can also be moved on top of transport belts.
 
Colliding with objects is a common concern with cars, whether accidental or intentional. Both the car and the object collided with may take damage. The damage is dependent on the speed of the car and the health of the target; small biters and trees can be safely rammed but colliding with big biters can easily destroy the vehicle and its contents. If the car is destroyed, its inventory is destroyed with it, though the player gets ejected and not killed.
 
## Railway.
The railway is a popular transport method in Factorio that consists of trains, their wagons, and rails. They can also contain train stations and possibly rail signals and railway junctions where different rails can split or merge or cross. Trains on rail systems can be operated either manually or automatically, sometimes with the assistance of rail signals. Rails must be laid on top of walkable surfaces and they cannot curve sharply, which makes them require a lot of space. Since rails and rail vehicles require steel craft, setting up a rail line can be expensive. Despite the costs, trains are popular because they can move large quantities of items over large distances at high speeds and they allow engineers to travel between distant locations with low effort.
 
Railway construction is known to take time and experience master, especially if one wants to create an automatic rail network with high traffic and several intersections and interconnected stations. However, it is fairly easy to construct simple railways with low traffic and few or no intersections.
 
## Rail.
A rail unit is a piece of a track for trains to travel on in either of two opposing directions. It consists of a gravel floor under two parallel steel bars that are spaced and shaped such that the wheels of locomotives and wagons can securely travel on them. Rail units are two tiles thick and two tiles long and they can only be placed on evenly numbered coordinates on the map such that two rail units can never be exactly one tile apart. When rail units that are parallel to each other a placed side by side, they form a straight train track.
 
Building rail lines in Factorio is done with the rail planner, which uses the mouse. 
Note: Support for the rail planner has not yet been added to Factorio Access.
 
## Train.
A train in Factorio is a connected group of one or more locomotives and any number of cargo wagons and/or fluid wagons. The locomotives and wagons can be connected in any order, although typically it is advantageous to have a locomotive on one or both ends of the train and wagons in the middle.
 
Trains can either be controlled in manual mode by entering a locomotive and using arrow keys to drive, or they can be set to follow a preprogrammed schedule after when the technology for automatic rail transportation is unlocked. Every train has an interface that can be opened by clicking on any of its locomotives. The train interface will state the amount of fuel on the selected locomotive and the train schedule for the entire train. 


## Locomotive.
The locomotive is a burner vehicle that runs on rails. It is streamlined at the front to have lass air resistance, but wagons can still be connected on either side. A locomotive can travel forward on the rail automatically and it can travel both forward or backward when controlled manually. Every train needs at least 1 locomotive. A single locomotive can pull a large number of wagons by itself but larger wagon counts encourage adding extra locomotives for a train to speed up faster.
 
The locomotive contains three fuel slots for burner fuels and more processed fuels offer greater acceleration to locomotives while also lasting longer. Locomotives can be refueled using inserters when they are stopped. An engineer can ride a locomotive by pressing “Enter”.
 
## Cargo wagon.
A cargo wagon is a vehicle with no engine and with a large inventory of fourty slots. It is essentially a large long steel crate on wheels and doors on its top. It can be loaded and unloaded using inserters when it is connected to no train, or a manual train, or an automatic train that has stopped at a station. An engineer can ride in a cargo wagon by pressing “Enter” without controlling the train.
 
 
## Fluid wagon.
A fluid wagon is a vehicle with no engine that has three large cylindrical fluid tanks on it. The three tanks are inseparably connected and their combined capacity is twenty-five thousand units of fluid, which is the same as the capacity of a single fluid tank building.

Fluid wagons can be loaded using pumps that are facing them and unloaded using pumps that are facing away from them although they are very sensitive to alignment and activating the pump requires for the train to be either in manual mode or parked at a station in automatic mode.

## Train scheduling
This entry is yet to be written.





# Chapter 13: Fluid handling part 2: Storage tanks, pumps, fluid wagons, and barrels.
This chapter is yet to be written.



# Chapter 14: Oil processing part 1: Transporting oil, basic oil processing, and early oil products.

## Oil processing basics.
Oil processing begins at oil refineries. Basic oil processing is the first available recipe, and it turns oil into petroleum gas. Petroleum gas is moved through pipes to chemical plants. In there, petroleum gas is turned into either solid fuel, sulfur, or plastic bars. These products have various uses, but sulfur and plastic bars are needed for chemical science packs.

Editor's note: This entry is a stub that needs to be spread out and detailed.

## Chemical plants.
Chemical plants and 3x3 buildings that work just like assembling machines but they involve chemical processes that can input and/or output fluids via pipes. If their recipes involve multiple different fluids, the input area for each fluid is a specific corner of the building that cannot be switched, although the building can be rotated to face four directions.



# Chapter 15: Electricity part 2: Solar power, accumulators, and substations.
This chapter is yet to be written.



# Chapter 16: Personal equipment part 1: Basics and early equipment.
This chapter is yet to be written.



# Chapter 17: Modules.

## Modules basics.
Modules are devices that can be placed inside various machines to modify how they behave. Basic modules require circuits and advanced circuits to make. Higher tier modules have stronger effects and require processing units to make. There are three types of modules and the effects of multiple modules stack linearly.

## Efficiency modules.
Efficiency modules decrease the power consumption of machines. They also decrease the pollution output because it is directly proportional to the power consumption.  Efficiency modules make the most difference when used in the most polluting machines, which are electric mining drills, pumpjacks, oil refineries, and chemical plants. Tier 1 efficiency modules decrease power consumption and pollution by 30%. When multiple efficiency modules are used in the same machine, their maximum reduction effect is 80%.

## Speed modules.
Speed modules make machines run faster so that you can do more with fewer of them, but they also increase power consumption (and thus pollution). Tier 1 speed modules increase crafting speed by 20% and power consumption by 50%.

## Productivity modules.
Productivity modules have the most complex effects and they can only be used in recipes that produce items in the category of intermediate products. Their benefit is that they make machines use their input resources more productively such that occasionally the machines produces an extra output item for free. However, the drawbacks of productivity modules are that they slow down machine craftting speeds and they also increase the power consumption and they separately also increase the pollution modifier of the machine. A Tier 1 productivity module gives 4% productivity bonus, which means every 26th item produced is free. It decreases crafting speed by 5% and it inceases power consumption by 40% and the pollution modifier by 5%.



# Chapter X: Future topics

Note: The priority should be given to currently underfilled chapters.

List of future topics:

	- Logistics robots part 1: Personal logistics with logistics robots.

	- Blueprints.

	- Construction robots.

	- Nuclear power.

	- Logistics robots part 2: Logistics systems

	- Personal equipment part 2
