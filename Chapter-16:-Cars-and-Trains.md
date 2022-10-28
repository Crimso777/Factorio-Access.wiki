# [Previous page: "Chapter 15: Electricity part 2: Larger electric poles, solar power, and accumulators"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-15%3A-Electricity-part-2%3A-Larger-electric-poles%2C-solar-power%2C-and-accumulators)


# Vehicles
In Factorio you can build and ride a variety of vehicles including cars and trains. They are powered by burner fuels, like coal, that are consumed to make vehicles accelerate. More processed fuels offer bonuses to the acceleration and top speed of burner vehicles. Picking up the vehicles deletes partially consumed fuels.

# Vehicle Controls
Most vehicles are driven in the same way. Place the crafted vehicle with LEFT BRACKET and insert fuel using the shortcut of taking the fuel into your hand and inserting it into the selected vehicle with CONTROL + LEFT BRACKET. 
Enter or exit the vehicle using the ENTER key. Accelerate using W and brake or accelerate in reverse using S. Steer to the left and right using A and D.
In addition, you can learn the vehicle's current heading, speed, and co-ordinates by pressing K, and you can get info about the vehicle using L.
 
# Car
A car is a burner vehicle can be driven on walkable surfaces. It can go much faster than the engineer can run, but it can be difficult to steer and is very easy to crash because of all the obstacles across the world. It is driven with W A S D.

The car has a machine gun on its roof that has a 50% higher rate of fire and two tiles longer range when compared to a handheld submachine gun. You can add ammo to the car the same way you add fuel. The car's trunk has 80 inventory slots of storage and inserters can interact with a car as with a chest. It can also be moved on top of transport belts.
 
Colliding with objects is a common concern with cars, whether accidental or intentional. Both the car and the object collided with may take damage. The damage is dependent on the speed of the car and the health of the target; small biters and trees can be safely rammed but colliding with big biters can easily destroy the vehicle and its contents. If the car is destroyed, its inventory is destroyed with it, though the player gets ejected and not killed.
 
# Introduction to Railways in Factorio
The railway is an iconic transport method in Factorio that is primarily used to carry items over long distances in large quantities and with speed. A railway system consists mainly of straight rails, curved rails, and trains. A train consists of any number of locomotives, cargo wagons, and fluid wagons and it can be operated either manually or automatically.

Railway systems, especially automatic ones, can also contain train stations and rail signals. One can also build railway junctions where different rails can split or merge or intersect. Rails can be laid on top of walkable surfaces and they cannot curve sharply, which makes the turns require a lot of space. Since rails and railway vehicles require steel plates to craft, setting up a rail line can be expensive but the efficiency it brings is often satisfying.



# Current Accessibility of Railways
The accessibility of trains is being developed in three main phases. As of now, Phase One is (nearly) released, with a focus on basic rail building and manual train driving.

In terms of building a railway network, this normally requires the precise placement of different rail types in correct rotations. Factorio uses a rail planner tool to make this process much easier. Meanwhile, the Factorio Access mod offers own rail planner system to make railway building more accessible. The mod includes tools such as the rail appender tool and the railway structure builder menu. Note that only the defined structures can be built, which makes the mod restrictive, but in exchange this allows for the structures built to connect easily and reliably. Many of the structures are minimal in design and can be extended or connected up with other structures. The structure library will be expanded to offer more options as development continues and community feedback is received.

In terms of driving trains, manual driving is fully supported. In addition, to make the driving experience better, information functions have been added, such as learning the heading and coordinates of a train or learning about the upcoming structures on the rail that you are driving on. While Factorio normally supports naming train stops and locomotives, in this mod you will additionally be able to name rail junctions and intersections in order to identify them with more ease.

In terms of automatic trains, this feature will be added in the future. Its first version will involve sub-automatic trains, which drive by themselves to a selected train stop when you are on board. Later on regular automatic trains with train scheduling and condition checking will be added. This will allow easily setting up simple automatic rail networks.

In terms of rail hazard safety, we are still discussing what can be done, as this will be required when regular automatic trains become available.

In terms of managing rail signals and complex automatic rail networks, we are still figuring out how to make this accessible and community feedback is needed. For now, rail signals will be added to all structures automatically in order to prevent automatic trains from crashing, but there are no guarantees about trains getting deadlocked, which is when trains do not crash but end up hopelessly waiting for each other to give way.



# Rail types
A rail unit consists of a pair of steel beams placed over iron or wooden slabs on top of a gravel bed. Factorio has three types of rails: Straight, diagonal, and curved. In addition, some rails are designated as end rails or junction rails.

Straight rail units are 2 by 2 in size and can only be placed on evenly numbered coordinates. They allow horizontal or vertical travel, which means they have 2 possible rotations in total. 

Diagonal rail units are technically also straight rails, and they have the same size and even coordinate requirements, but they also have different placement rules: A diagonal is either "rising", which means a train would go North on it when traveling from West to East, or it is "falling", which means a train would go South on it when traveling from West to East. Furthermore, a diagonal rail can either be the "left type" or the "right type" and these types have to be placed one-after-the-other to build a full diagonal rail. Hence diagonal rails have a total of 4 possible rotations.

Curved rail units are 4 by 8 in size, and they form a gradual curve of 45 degrees without filling up the entire 4 by 8 rectangle. Because of this nature, placing a curved rail unit costs 4 rail items from your inventory. Curved rails have 8 possible rotations, with each rotation having a straight end and a diagonal end.

Normally a rail unit is connected to exactly two other rail units, one at the front and other at the back. If there is only one connection, that means this rail is an end rail, marking the end of a rail track and containing a train stopper. End rails are significant as anchor points for building various railway structures. 

If a rail unit has more than 2 connections, that means it is a junction rail, and at least one of the exit directions is a curved rail. A train may choose its exit direction upon reaching this real.

If a straight rail is a few meters within a train stop and in the correct direction, it is a station rail, which makes it announce where vehicles would align on top of it with respect to the station.



# Rail Building
The Factorio Access Rail Planner offers 3 ways to build rails or rail structures. They are meant to be used together.

The first available option is placing straight rails directly, like with other structures. With the rail in hand you can place it by pressing CONTROL + LEFT BRACKET. This is required for starting a new rail segment in an area. This feature supports only straight rails.

The second option is the rail appender tool, which is the default building option. Pressing LEFT BRACKET with a rail in hand will look for a nearby end rail and place down the rail in hand to extend it. This tool is great for extending straight or diagonal rails but it does not place down or extend curved rails.

The third option is the railway structure building menu, for building structures such as turns, stations, intersections, and junctions. The menu is opened by pressing SHIFT + LEFT BRACKET on a rail in front of you. Then you can go down the menu to select the structure of your choice and have it built with the selected rail as its anchor point. End rails offer far more options, and building a structure requires you to have enough of the required items in your inventory.

In later versions of the mod, a new available tool will be the rail corner connector tool, which will allow automatically connecting two end rails with a curved rail if they are 45 degrees apart from each other. Similarly there will be an automatic intersection connector tool for any end rail that ends next to another rail.



# Railway Structures
Railway structures are built using the rail builder menu. Structure types include turns, stations, intersections, and junctions. 

The simplest rail structures are turns of 45 or 90 degrees, created by identifying and placing the correct curved rails. Unlike other structures, turns simply become part of an ongoing rail segment, meaning that they require no special features like rail signals or a name. After the curved rails are placed, the first straight or diagonal rail to continue the segment is also placed automatically, as it is required for appending more rails or building further structures.

The simplest train station is a simple train stop, which can be placed on any vertical or horizontal rail. In the future more train station presets may become available, with machines such as inserters and electric poles being placed automatically.

Intersections are points where independent rail segments overlap each other without merging. Their significance comes from them being a crashing hazard because trains cannot tell if the intersections are open or closed to them. Rail signals can be added to give automatic trains and manual train drivers warnings about this. This is currently done automatically to any intersection that gets built. Intersecting rails can be at any angle to each other and so the future intersection connector tool will need to take this into account.

Finally, junctions are intersections where the rails also split and / or merge. There are all kinds of junctions but for now none of them are supported until the junction information tool is figured out. If a railway network has junctions and automatic trains, then rail signals are necessary to prevent crashes, and careful planning of rail signals is necessary to prevent deadlocks, where trains do not crash but end up hopelessly waiting for each other to give way.

# Railway Design Factors
The simplest railway consists of one train traveling back and forth on one track. This is one way to define a rail segment, which is formally defined as a continuous section of rail with no branches, signals, nor train stops on it. A railway system can be considered as simple as long as it does not contain any junctions. Otherwise, there are several design decisions to make when building or extending the system. These are listed below. 

* Automatic train support. If a network has only manual trains, it can have plenty of junctions and be managed without using rail signals. You just need to be careful about not parking trains in rail segments that will be needed by other trains. Meanwhile, if a network has automatic trains and no junctions, and if all intersections have signals, then the network will work without trouble as long as manual train drivers pay attention to the rail signals too. And finally, if a network has both automatic trains and junctions, then you need to be careful about deadlocks and crashes.

* Station types. Train stations can either have the terminus design where a train stop is at an end rail and the train leaves from the rail it entered. The alternative is the roll-on-roll-off, or RO-RO design, where the train enters from one direction and leaves from the other by going forward. The terminus stations are more compact and simpler to build for low traffic networks but they require their automatic trains to have locomotives on both ends. RO-RO stations require the exit rails to be routed separately and circle back to the rest of the network, but they are good for high-traffic networks with lots of parts.

* One-way rails or two-way rails. A rail segment by itself allows traveling on it in both directions. However, due to each rail supporting one train at a time, two-way rails are problematic for networks with multiple trains. You can solve this either by operating only one train at a time, or by using one-way rails. The simplest one-way rail system is a giant loop with RO-RO train stations. Alternatively, rails can be set as one-way using rail signals, and this may require traffic planning to prevent deadlocks. This usually results in pairs of one-way rails side-by-side forming the arteries of a train network and junctions that support pairs of rails going in and out.

* Distances between one-way rail pairs. If you use one-way rails, the amount of space between needs to be considered. The practical minimum space is having at least 4 tiles of space in between, because this is the minimum amount of space required to build a diagonal connection between two parallel rails. Meanwhile, 6 tiles of space is a requirement for being able to build roundabouts and other junctions that are not overly cramped. Larger distances are also an option, although they require a lot of space for the rail system unless the space in between the rails can be used meaningfully.

* A rail system that uses one-way rail pairs will also need to decide on where to go for right hand drive or left hand drive, referring to which of the two parallel rails in front of a train will be used for the forward direction. Right hand drive follows the idea that rail signals for the forward direction are always placed on the right hand side of a rail, while left hand drive has the advantage of signals ending up being placed in between the parallel one-way rails, saving a little space. Both approaches are found a lot on the community although right hand drive is favored a little more.

* Maximum train length. A rail system that uses multiple automatic trains also needs to be concerned about the maximum supported train length. If trains are too long, they occupy multiple areas at once and block multiple other trains at a time, sometimes causing deadlocks. To prevent this, networks are often designed with a maximum train length in mind and junctions are spaced apart accordingly.

* Bypasses and buffers. Any rail network with multiple trains can end up with a deadlock in the absence of bypasses and train buffers, which refer to the idea of having multiple paths through the network between any two points. A simple bypass along a two-way rail would be splitting it into a pair of one-way rails for a few meters and merging them back. This would allow trains coming from opposite directions to pass by each other. Similar ideas are used throughout complex networks to ensure that every train has a place to go or at least a place to wait at without blocking other trains. One popular approach based on this idea is designing the entire rail network as a grid of one-way rails, like with city blocks.



# Locomotives and wagons
Locomotives and wagons in Factorio are collectively also known as rolling stock or rail vehicles. Each vehicle can be boarded and unboarded by pressing ENTER. Each vehicle has the same size: A length of 6 tiles or 3 rails, and a width of 2 tiles, or 1 rail. In addition, a single tile of space is maintained between each vehicle when they get connected up. Each vehicle also has a front side and a back side, but this is significant only for locomotives.

A locomotive is a rail vehicle with engines that can push or pull other rail vehicles. It uses burner fuels to operate and it can hold up to 3 stacks of fuel at once. The fuel can be inserted by holding a stack of burner fuel in hand and dropping it into a cursor selected locomotive by pressing CONTROL + LEFT BRACKET. 

A locomotive can be manually driven both forwards and backwards using the keyboard. When driving, pressing W accelerates in the forward direction and pressing S brakes or accelerates backwards. Other than that, the A and D keys can be held down when approaching a junction to select the exit direction to take. In automatic mode, locomotives can only drive in the forward direction. Therefore many trains have locomotives at both ends, facing opposite directions. A single locomotive can pull a large number of wagons by itself but it gets slower. Therefore sometimes trains have multiple locomotives facing the same direction.

A cargo wagon is a rail vehicle with no engine and with a large inventory of 40 slots. It is essentially a large long steel container with wheels under it and doors on top of it. It can be loaded and unloaded using inserters when the doors are open, which is usually the case when a train has parked, such as in manual mode or at a station in automatic mode. 

A fluid wagon is a rail vehicle with no engine that has three large cylindrical fluid tanks on it. The three tanks are connected to each other and their combined capacity is twenty-five thousand units of fluid, which is the same as the capacity of a single fluid tank building. Fluid wagons can be loaded using pumps that are facing them and unloaded using pumps that are facing away from them. This only happens when a train has parked, such as in manual mode or at a station in automatic mode. 



# Train Building
A train in Factorio is defined by any number of rolling stock, also known as locomotives and wagons, that are connected to each other. Each train has a unique ID number that is changed when the train is modified, and each train has its own name, which also changes when a train is modified but can be set by the player too. 

A train can be built by placing locomotives and wagons side by side upon a rail. Every rolling stock vehicle is 6 tiles or 3 rails long and 2 tiles or 1 rail wide and so the player will need to walk along a rail track to keep building the train. Vehicles placed near each other will connect automatically, but otherwise you can connect a cursor selected vehicle by pressing G. Locomotives can be placed at either end of a train and also in the middle, although the mod has limited information support for locomotives that are not at the ends of a train. Locomotives can face both the forward and backward direction with respect to the rest of the train. A locomotive that is placed can be flipped by pressing SHIFT + R when facing the locomotive. If this does not work immediately, you may need to disconnect the locomotive before flipping it by pressing  SHIFT + G. After flipping it with SHIFT + R, be sure to reconnect it by pressing G.

Trains are often described in the community using number triplets such as 1-2-1 or 2-8-2, which refers to the number of front facing locomotives, the number of wagons, and the number of back facing locomotives respectively. Small trains such as 1-2-1 trains are popular and versatile, although train networks designs have been made ranging from tiny 1-1-0 trains, up to trains with over 100 vehicles.

A train can be renamed by opening the menu of any of its locomotives via LEFT BRACKET. Note that you have to name a train again if you modify it. The train menu also contains other information about the train, such as how many of each vehicle it has. 



# Train driving
Trains can be controlled manually using the keyboard from any locomotive or wagon, although we would recommend driving only from the locomotives at the ends of the train so that the mod’s information features work optimally. As with a single locomotive, the train as a whole is driven using W A S D, and you can enter or exit the train by pressing ENTER.

Pressing L gives additional information about the train such as its ID and its operating state, while opening the train menu has further info.

Pressing K reveals the current heading and coordinates of the train. 

Pressing J announces the rail structure ahead of the currently boarded locomotive, while pressing SHIFT + J does the same for the structure behind this locomotive. If there is a train stop nearby, the J key will assist in aligning with the stop by reporting the precise distance between it and the front vehicle of the train.

In the future the mod will also support sub-automatic and automatic train control, using the game’s train scheduling feature.



# Train Stations
A train station consists of a train stop, the rails before it, and any other machines around for loading or unloading trains. 

Train stops are necessary for setting up automatic trains. They work in only one direction and so must be rotated correctly when placed. Furthermore, they can only be placed on vertical or horizontal rails.  A train stop can be renamed by opening its menu with LEFT BRACKET.

Rails before a train stop are automatically identified as station rails. Moving the cursor on one will read the station space for the rail. This refers to which part of which wagon would align with the rail in question when a train is aligned with the train stop. This information can be used to determine where to place machines such as inserters for loading cargo wagons.

To load cargo wagons, place inserters that face away from the rail, next to the assigned station space, without any gaps. To unload cargo wagons, do the same with inserters facing into the rail.

To load a fluid wagon, a pumps need to be placed facing towards the rail, again without any gaps. Similarly, a pump facing away can unload.




# Rail Signals and Chain signals

Rail signals are electronic devices that divide rail networks into blocks in order to manage traffic. One block can span multiple rail segments and junctions, or be just a few meters long, depending on how the signals are placed. A regular rail signal is able to detect trains within the block in front of it and relay this information to automatic trains and manual drivers. The main idea is that a block with a train in it is considered as full and no other trains should be allowed to enter it. Therefore a train signal looking into a full block will tell incoming trains to stop and wait next to the signal until the block is free again. Based on this principle, if rail signals are placed appropriately across a rail network, trains will not run into each other or permanently block each others' way.

Rail chain signals are upgraded rail signals that look not only at the block next to them but also the blocks one step beyond that. They are extremely useful to add at the entrances and insides of junctions, because they stop a train from entering the junction and waiting inside it and blocking it up, unless the exit the train wanted to take is free already.

Rail signals can normally be manually placed and they report their information using to players colored lamps. In Factorio Access, rail signals are added to structures automatically and they can be read from a distance using the J key when driving a train. A sophisticated multi-train rail network requires a good understanding of signals and perhaps more junction options than the mod currently supports, and improving the accessibility of this feature is possible via community feedback and discussion.



# Tutorial: Building a Basic Railway
The aim in this tutorial is to build a basic railway from a smelting area in the main base to a mine area near a distant ore patch. This design uses a single rail line with a one-sided terminus train station at each end, and no junctions, and a single train with one locomotive on each end and one cargo wagon in the middle.

## Step 1. Build the train unloading station
* Find an empty space for the station. The space needs to be about 10 tiles wide and 20 tiles long. You will need about 12 rails, 1 train stop, 6 chests, 6 inserters, and some electric poles.

* For a train that is 3 vehicles long, you will need about 12 straight rails. Place the first rail by holding rails in hand and pressing CONTROL + LEFT BRACKET. This marks the base side corner of the train station.

* Walk over to the none-base side of the placed rail and use CONTROL + LEFT BRACKET to place the a second rail and repeat this for a third rail. This will allow the first rail’s end direction to be identified correctly.

* With a train stop item ready in your inventory, approach the first rail, and open the rail builder from it by pressing SHIFT + LEFT BRACKET. Navigate down the menu to select the “Train stop” and get it built by pressing LEFT BRACKET. Now the rails will be identified as station rails. You can press LEFT BRACKET on the train stop to open its menu and rename it.

* Walk to the other end of the rail and grab rails in hand. Use the appending tool to keep placing rails as you walk by pressing only LEFT BRACKET. Alternatively, you can enable build lock with rails in hand by pressing CONTROL + B. Your station rail will be long enough when the last placed rail is identified as the front part of station space 3, meaning that station spaces 0, 1, and 2, have been added for the three vehicles of the train. 

* Now to add the train unloading machinery, walk over to the middle rail of station space 1, where the cargo wagon is meant to park.

* Place inserters along the side of the rail. They need to face the rail in order to unload from a wagon there. The wagon has access to a total of 6 tiles distributed across the 3 or 4 rail units that define its station space in terms of parts such as the front, middle, and back. Some of the rails also include gap spaces that represent the single tile gaps between vehicles of a train. 

* Behind each inserter place a chest. The cargo wagon will unload into these chests which can altogether hold more items than the wagon can, forming a buffer. From these chests you can move the arriving ore into the factory using inserters and belts.

* Place electric poles around the inserters. Typically, you can fit 6 inserters in between a pair of medium electric poles that are aligned with the rail space gaps. Alternatively, you can remove one of the middle inserters and replace it with a small electric pole.

* The station is now ready.

## Step 2. Build the train
* Craft 2 locomotives and 1 cargo wagon.

* With the locomotive in hand, approach the train stop Find and face the station locomotive space middle part. Press LEFT BRACKET without standing on the rail to place the locomotive.

* Check that the locomotive and the train stop are facing the same direction. If not, rotate the locomotive by selecting it with the cursor and pressing SHIFT + R.

* Now find and face the middle part of station space 1. Grab the cargo wagon from the inventory and place it with LEFT BRACKET without standing on the rail. The cargo wagon should connect automatically with the locomotive.

* Now add the second locomotive to rail space 2 in a similar fashion. Note that the locomotive needs to be facing the opposite direction as the first locomotive. If this is not the case, press SHIFT + G on the locomotive to detach it from the cargo wagon. Then you can rotate it by pressing SHIFT + R on it. Finally you can reattach it by pressing G.

* The train should now be built. You can verify its vehicle counts or rename it from the train menu. Open the train's menu by pressing LEFT BRACKET on a locomotive and following the instructions. Notably, this menu is navigated using ARROW KEYS because W and S are used to drive. 

*If the train does not have the correct locomotive and wagon count, you can connect the vehicles together by walking along the train and pressing G.

* Add coal to the locomotives by grabbing a stack of coal from your inventory and dropping it into the cursor selected locomotives with CONTROL + LEFT CLICK. Each locomotive can hold up to 3 stacks of fuel.

* The train has been built!

## Step 3. Lay down the rails from the unloading station to the ore patch.

* Make sure you craft plenty of rails. One rail is 2 tiles long and so an ore patch that is 1000 tiles away will need at least 500 rails placed. You might also want to craft some cliff explosives. Note that you will also need electric power at the ore patch, so you can maybe bring some big electric poles with you or solar panels.

* Walk over to the rail at the end of the station. Use the scanner tool to locate the ore patch you want to reach. Depending on the direction of the ore patch, build a rail turn at this end rail, or simply extend it using the appender tool.

* Keep extending the rail towards the ore patch. Enabling the build lock with CONTROL + B is extra useful here. It may also be useful to scan for nearby obstacles such as lakes so that you can build around them.

* If you need to backtrack, rails and signals can be mined with X to pick them up. If you need to remove a structure, it needs to be mined piece by piece.

* An alternative to building around obstacles is to clear them. Trees and rocks can be mined or chopped away, cliffs can be removed with cliff explosives, and water can be covered with landfill although it costs huge amounts of stone. If you encounter enemy bases, non-peaceful enemies might attack rails and trains near their bases. 

* When you are 15 to 20 tiles away from the edge of the destination ore patch, you are close enough to build a station.


## Step 4. Build the loading station by the ore patch.

* The loading station requires the same materials as the unloading station and it has the same design except that the inserters face away from the rails instead of towards them. An additional thing you need at the ore patch is a power supply.

* Make sure that the final part of the rail is either vertical or horizontal so that a train stop can be placed.

* Extend the last part of the rail by 10 to 12 straight rail units using the rail appender.

* On the end rail, open the rail builder menu with SHIFT + LEFT BRACKET and then build the ore patch train stop. Open the train stop's menu with LEFT BRACKET and use it to rename the stop.

* Find the station rail marking the middle of station space one, and place the inserters that face away from the rail, along this space.

* Place a chest in front of each inserter and electric poles as before, although they might not connect to any power sources.

* If you have any solar panels, now is a good time to place them down in a nearby clear area.

* If you have electric poles, you can follow the rail back to the base without walking directly on it and place electric poles along the way. Build lock for small electric poles spaces them apart automatically.


## Step 5. Test drive the train.

* Back at the unloading station, make sure all locomotives are fueled and enter the locomotive facing away from the base. It is important to enter this particular locomotive because the locomotive you enter decides which direction is forward.

* Press W to drive forward a little. Then press J to verify that the second train stop lies at the end of this very long and uninterrupted rail segment. Press SHIFT + J to look at the other direction to see the nearby train stop behind the train. Note that the J key reports the distances as direct lines and does not account for the curving of the rails.

* Accelerate forward for a few more seconds. Press K to check your heading and speed. Keep the speed below 100 kilometers per hour unless the train stop is several hundred tiles away. When the train stop is less than 100 meters away, press S to slow down.

* When the train stop is within 25 meters, the J key will announce the distance left more precisely. Use the W and S keys to move the train until the J key announces that you are aligned with the train stop.

* Note that if the train is moving fast when it reaches an end rail it will stop suddenly but without damaging anything. This is an alternative way to park the train at a terminus station, and then you can pull it back by a few meters to align it.

* Once the train is aligned, you have parked it successfully, and the train is ready to load from the chests. If you have power set up, you can test loading the cargo wagon by putting a test item into one of the chests.

*You can verify the contents of the cargo wagon by checking it with the cursor or pressing RIGHT BRACKET on it.

* You can similarly drive back to the other station by entering the other locomotive.

# Quick reference for Controls for Rails and Trains

## Rail Building and Examining

-Place a straight rail in hand: CONTROL + LEFT BRACKET with rail in hand

-Append rail in hand to a nearby or selected end rail: LEFT BRACKET with rail in hand. Also accepts RIGHT BRACKET.

-Open the rail structure builder menu: SHIFT + LEFT BRACKET and follow the menu. Note that end rails and straight rails have more options. Structures include turns, train stops, and some junctions.

-Get the first entity ahead in direction 1: LEFT BRACKET with empty hand.

-Get the first entity ahead in direction 2: RIGHT BRACKET with empty hand.


## Train Building and Examining

-Place rail vehicles: LEFT BRACKET on an empty rail. Locomotives snap into place at train stops. Nearby vehicles connect automatically upon placing.

-Manually connect rail vehicles: G

-Disconnect rail vehicles: SHIFT + G

-Rotate rail vehicles: SHIFT + R, but they must be disconnected first.

-Open train menu: LEFT BRACKET

-Add fuel to a locomotive: With fuel in hand, CONTROL + LEFT BRACKET

-Check cargo wagon top 5 contents: RIGHT BRACKET

-Examine cargo wagon contents: RIGHT BRACKET. Note that they can for now be added or removed only via cursor shortcuts or inserters.

## Train Driving

-Enter or exit train: ENTER

-Accererate forward: W

-Break or accererate backward: S

-Train info: L

-Train heading, speed, and position info: K

-Read rail entity ahead of train: J. Note: This feature cannot yet read other trains on the same rail. Implementing rail signals may be required.

-Read rail entity near or behind the train: SHIFT + J

-Read precise distance to a nearby train stop: J

-Open train menu: LEFT BRACKET. Note that the train menu gives some basic info, allows renaming the train, and reviewing its vehicle counts.


# [Next page: "Chapter 17: Modules"](https://github.com/Crimso777/Factorio-Access/wiki/Chapter-17%3A-Modules)