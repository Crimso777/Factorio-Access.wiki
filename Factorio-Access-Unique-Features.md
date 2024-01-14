# About Factorio Access unique features list - Last updated in December 2023
Some features of the Factorio Access mod are unique to it. In general, the mod design aims to keep the experience as vanilla as possible and so these unique features are meant to be alternatives to the vanilla features that depend on vision. All such unique features are or will be listed and explained on this page. Note that some of these features have custom sounds and visualizations of their own so that they can be identified more easily.

# General
## Custom factorio launcher
Factorio Access has its own launcher that uses a text-based multiple choice menu system. The launcher menu supports map creation, savegame loading, and multiplayer setup. It is smoother to use than the main menu of the game, even with full OCR support, because the vanilla game menus rely on some none-button features such as sliders and text fields. The launcher is also how the game connects with the vocalizer.

## Extra item info
Pressing the "Y" key when examining an item in the character menu reads a short description of it. This feature is thanks to the team writing and integrating the short descriptions for every item. The feature is meant to provide the kind of information that is normally obtained through visual observation of the item and its behavior.

## Universal belt immunity
This feature make players not get moved by belts by default instead of doing it using special in game equipment. It is needed because the mod relies on the player location being constant for some of its features. Also, this feature prevents the unnecessary confusion related to being moved by a belt that you did not notice.

## Walking over pipes and under single-tile electric poles.
In vanilla, you cannot walk over pipes and you need to navigate around them or move parts of them underground. Therefore, walking on pipes is already a feature in some popular Factorio mods, and it saves every player from a lot of trouble when building pipe systems. We believe that this mod would greatly benefit from it too while simply joining the trend. Meanwhile, walking past one-tile electric poles is already easy in smooth walking mode, and so we wanted to make it easy to do in every walking mode, and so we removed the already-small collision boxes.

## Electric network info tools
The mod includes tools that point to the nearest electric pole for you. These features work as the alternative to visually searching for nearby electric poles. The mod also reads electric network data that is normally given in a graphical menu.

# Navigation
## Map coordinates
The coordinate grid in Factorio is usually not explained to the player, who instead has visual a map of the world. Factorio Access uses the coordinates extensively, for giving the absolute or relative positions of objects. The origin point of the coordinate grid is the spot by the spaceship crash site where you begin the game.

## Telestep walking
One of the walking modes in the mod is telestep mode, where tapping a direction key moves the character precisely one tile in the selected direction. This keeps the character and the cursor aligned to the grid. In addition, in this mode the terrain type of an empty tile being checked is read out. This mode is an alternative to the default walking setting of smooth walking, which is also available in the mod.

## The scanner tool
The scanner tool is a unique device that scans entities around the player and reads them out in a navigable audio list. The scanner list can be sorted by entity category and it normally lists entities according to their distance from the player character. 

The scanner feature is an alternative to viewing surrounding areas by zooming out or using the visual map. Note that selecting an entity with the scanner does not center the camera view onto it but instead the entity is visually highlighted and the virtual cursor is moved over to it.

We have added basic visual effects to the scanner so that you can see when it runs and what it highlights.


## The B stride tool
The B stride tool, like the scanner tool, identifies and lists nearby entities. However, it specifically identifies buildings and not resources. You can change the focus between buildings spatially using direction keys, instead of going up and down a list. 

This feature too is an alternative to viewing surrounding areas by zooming out or using the visual map. 

## Teleportation and fast travel
The player is able to teleport to the cursor's location, which might be a couple tiles away, or at a scanned object far away. In addition, the player has access to a fast travel menu where they can set and name specific locations to teleport to. Teleportation includes a sound effect and a basic animation of jumping through portals in the ground.

Teleportation is the alternative to visually checking your path or map in order to run between locations. This is especially important in a crowded factory, when you are unable to squeeze between machines when playing in Telestep walking mode. Teleporting also has some game-changing advantages such as jumping over barriers and lakes. A player who does not want to overly rely on teleporting can place their own restrictions. They can for example choose to teleport only to places they have previously walked to, and they can avoid teleporting when in combat.

The fast travel menu also has the benefit of saving locations of interest to visit again later, which is an alternative to the vanilla game's map pins feature.

# Menus
Most if not all menus created for the mod indicate that they are open by drawing an icon both on the player's graphical interface and above the player character on the map. This is for easy visual following of the mod-specific menus being used.

## The character menu
The inventory screen is structured the same in both Vanilla and Access, but in the mod its slots are navigated using arrow keys instead of the mouse. The same applies for interacting with slots of building inventories.

The mod switches from the inventory to the crafting menu when you press TAB while the graphical interface for both menus are always shown side by side.
Players of the mod can cycle through the crafting recipe lists and the tabs of the audio menu using the arrow keys. This change is not reflected by the graphical menu (it is not supported by the API). The situation is similar for the crafting queue.


## The technology menu
The technology menu is also accessed from the character menu, although the graphical interface for the vanilla tech tree is not shown. Therefore a player may be browsing technologies while the screen shows only the character inventory. The current technology menu in the mod simply lists which technologies are available, locked, or completed. For each technology in the three lists, information such as the cost, the prerequisite technologies, and the description can be learned. Players can check ongoing research progress by pressing T. Meanwhile, the visual technology tree can be accessed and navigated using the graphical buttons as usual. We are planning to add some visualization to the mod's technology menu in the future.


## Chest inventories
Currently, chests in the mod have inventory row lengths of 8 so that they can be navigated easily, due to having capacities that are multiples of 8. This does not match with the vanilla chest GUI inventory rows that have a length of 10.

## Warnings menu
The warnings menu opens alongside the production tab when you press P, although nothing about production is read here. The menu allows navigating between buildings that are giving warnings using a list like the scanner results list.

This feature is highly similar to viewing the graphical interface for warnings, including the feature that focuses the camera on an entity that gives a warning.


## Transport belt analyzer menu
This tool allows reading the contents of an entire transport belt by interfacing with a single tile of it. It is able to read what items are on a transport belt's lanes, both upstream and downstream from the selected location.

This feature is an alternative to visually observing the transport belt contents.


## Offshore pump placement menu
In the mod, when you try to place an offshore pump near water, the game automatically find and lists valid locations, starting from those nearest to you. Upon selecting an option, the pump is automatically placed. 

This feature is an alternative to to the visual overlay that shows which pump placements are valid.

# Building and mining
## Building previews
In the mod, a building can either be dropped directly in front of the character, or it can be precisely placed using the cursor. When the building is held by the cursor, it is always held by its top left corner, even though the current graphical preview does not match the functional preview in terms of the position and rotation. We are working on fixing that.

In addition, the mod offers the option to nudge placed buildings, by essentially rapidly picking them up and putting them down one tile to the side.

These building features are effectively the same as building using a mouse-controlled cursor.


## Build lock mode
In this mode, items are placed down behind the player as they walk or as they move the cursor. This is the alternative to building by dragging the cursor using the mouse.

## Mine lock mode
In this mode, items are mined as they are touched by the cursor. This is the alternative to mining by dragging the cursor using the mouse.

## Group mining and obstacle clearing
When you press SHIFT + X on an empty tile, this feature lets you instantly mine up trees, rocks, and ground items within a 5 tile radius . It also clears away tree stumps and scorch marks. Hunting down the precise locations of these objects is time consuming without visual assistance and so this feature provides a shortcut for that. 

## Instant mining tool
In vanilla mode you are able to rapidly pick up buildings using the mouse cursor when you hold down the mining button. This feature follows the same logic by having the player instantly pickup any buildings touched by the cursor while they have the cutting tool in hand.

# Rails and trains

## Train menu
The train menu of the mod gives information about the structure and contents and schedule of a train. In vanilla, this information can be obtained from visual observation and sidebar menus and the graphical train menu. Similarly, the train menu allows examining and editing train schedules like in the vanilla menu. 

## Instant train scheduler
The mod currently allows you to build a basic train schedule in one click. It makes the train add all reachable train stations to its schedule with a predetermined waiting time. This is a simplified alternative to building complex train schedules with the vanilla graphical menu.

## Train stop menu
In vanilla mode, you can rename train stops from the graphical menu. The mod menu for them allows this tool. 

In addition, the mod has advanced train schedule building features to the train stop menu. This is instead of the train schedule building options in the vanilla train menu. The idea is that you reach a train stop with a train and then at the stop you set its wait conditions. 

## Rail analyzer
This feature reads the next entity ahead along a rail. It is a simple alternative to visually observing what is ahead on the rail. The tool also gives precise distance information so that trains can be manually aligned with stations.

## Rail building tools
The vanilla rail planner tool is mouse-based and not accessible via scripts. Therefore the mod has its own rail building tools. You can place vertical or horizontal rail pieces freely, and then there are building menus to add curved rails, rail signals, train stops, rail forks, and the like. There is also the rail appender tool to simply extend forward an end rail.

## Rail signal placement
In the mod, pairs of rail chain signals can be placed on straight rails. Signal blocks can be designed accordingly. Single units of chain signals or any number of regular rail signals cannot be placed freely. This means that one-way rails cannot be set freely, but the systems designed in the mod have a minimal likelihood for deadlocks. This is desirable because sorting through deadlocks requires visual problem solving and we do not yet have tools that would be alternatives to this. 

Meanwhile, we have recently added rail bypasses as structures that can be built. The bypasses include one-way regular rail signals, and so the benefits of one-way rails can be accessed in a limited but deadlock-free manner.

## Train naming
The mod allows you to name every train so that you can easily tell them apart. This is the alternative to changing the color of a train in vanilla gameplay. It works by renaming every locomotive of a train to save the train name.

## Rail crossing alerts
When you stand on or by a rail tile, this feature gives audio cues when trains are moving around you, towards you, or towards the rail near you. The audio alerts let you know that you should get off the rails. They work as an alternative to checking the map or observing the surroundings in order to see if a rail is safe for crossing.

## Train honking
The mod makes trains honk when you are manually driving towards a closed rail signal or when you are on a train that has other trains in its rail signal block. This serves as audio warning about possible train collisions, as an alternative to visual observation of trains and signals.

## Stop on Red mod integration
The mod release packages now include the mod Stop on Red by DaveMcW. The mod makes manually driven trains brake when approaching closed rail signals. This serves as a safety feature, as an alternative to visual observation of signals.

# Combat

## Enemy proximity alert sound
Depending on how close a player is to the nearest enemy, an alert sound plays. This is an alternative to visually tracking enemies.

## Building damaged or destroyed alert sounds
These audio alerts read out damaged or destroyed building locations, as an alternative to the visually drawn arrows and icons used to show damaged or destroyed buildings in the vanilla game.

# [Return Home](https://github.com/Crimso777/Factorio-Access/wiki)