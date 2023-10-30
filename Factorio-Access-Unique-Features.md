# Factorio Access Unique Features
Some features of the Factorio Access mod are unique to it. In general, the mod design aims to keep the experience as vanilla as possible and so these unique features are meant to be alternatives to the vanilla features that depend on vision. All such unique features are or will be listed and explained on this page. Note that some of these features have custom sounds and visualizations of their own so that they can be identified more easily.

# General
## Custom Factorio Launcher
Factorio Access has its own launcher that uses a text-based multiple choice menu system. The launcher menu supports map creation, savegame loading, and multiplayer setup. It is smoother to use than the main menu of the game, even with full OCR support, because the vanilla game menus rely on some none-button features such as sliders and text fields. The launcher also facilitates the in-game vocalizer.

## Extra item info
Pressing the L key when examining an item in the character menu reads a short description of it. This feature is thanks to the team writing and integrating the short descriptions for every item. The feature is meant to provide the kind of information that is normally obtained through visual observation of the item and its behavior.

## Universal belt immunity
This feature make players not get moved by belts by default instead of doing it using special in game equipment. The mod relies on the player location being constant for some of its features. Also, this change prevents the unnecessary confusion related to being moved by a belt that you did not notice.

## Walking over pipes and under single-tile electric poles.
Walking on pipes is already a feature in some popular Factorio mods, and it saves the player from a lot of trouble when building pipe systems. We believe that this mod would greatly benefit from it too. Meanwhile, walking past one-tile electric poles is already possible in smooth walking mode and so we wanted to make it easy to do in every walking mode.

## Electric network info tools
The mod includes tools that point to the nearest electric pole or the nearest electric pole with power flowing through it. These features work as the alternative to visually searching for nearby electric poles. 

# Navigation
## Map coordinates
The coordinate grid in Factorio is usually not explained to the player, who instead has visual a map of the world. Factorio Access uses the coordinates extensively. You are able to check the current coordinates of the cursor or the vehicle you are riding by pressing K. The origin point of the coordinate grid is the spot by the spaceship crash site where you begin the game.


## The scanner tool
The scanner tool is a unique device that scans entities around the player and reads them out in a navigable audio list. The scanner list can be sorted by entity category and it normally lists entities according to their proximity to the player character. 

The scanner feature is an alternative to viewing surrounding areas by zooming out or using the visual map. Note that selecting an entity with the scanner does not center the camera view onto it but the entity is visually highlighted.


## The B stride tool
The B stride tool, like the scanner tool, identifies and lists nearby entities. However, it specifically identifies buildings and not resources. You can change focus between buildings spatially, using the arrow keys corresponding to directions, instead of going through a list. 

This feature too is an alternative to viewing surrounding areas by zooming out or using the visual map. Note that selecting an entity with the scanner does not center the camera view onto it.


## Teleportation and fast travel
The player is able to teleport to the cursor location. The cursor is able to go to faraway entities via the scanner list. In addition, the player has access to a fast travel menu where they can save their current location as somewhere to teleport back to later.

Teleportation is the alternative to visually checking your path or map in order to get between locations. This is especially important in a crowded factory, when you are unable to squeeze between machines when playing in Telestep walking mode. Telporting also has some game-changing advantages such as jumping over barriers and lakes. A player who does not want to overly rely on teleporting can place their own restrictions. They can for example choose to use only the fast travel feature, and only for places they have previously walked to. As for navigation assistance, players can pave roads to mark out areas and for easy running.

# Menus
## The character menu
The inventory screen is structured the same in both Vanilla and Access, but in the mod it is navigated using arrow keys instead of the mouse. The same applies for interacting with building inventories.

The crafting menu is also the same but players of the mod can cycle through the crafting tabs using the arrow keys and the audio menu. Therefore the tabs of the visual interface are not changed, even though the visual buttons are not used. The same applies to the crafting queue.


## The technology menu
The technology menu is also accessed from the character menu, although the graphical interface for the vanilla tech tree is not shown. Therefore a player may be browsing technologies while the screen shows only the character inventory. The current technology menu in the mod simply lists which technologies are available, locked, or completed. For each technology in the three lists, information such as the cost, the prerequisite technologies, and the description can be learned. Players can check ongoing research progress by pressing T. Meanwhile, the visual technology tree can be accessed and navigated using the graphical buttons as usual.


## Warnings menu
The warnings menu opens alongside the production tab when you press P, although nothing about production is read here. The menu allows navigating between buildings that are giving warnings using a list like the scanner results list.

This feature is highly similar to viewing the graphical interface for warnings, including the feature that focuses the camera on an entity that gives a warning.


## Transport belt analyzer menu
This tool allows reading the contents of an entire transport belt by interfacing with a single tile of it. It is able to read what items are on a transport belt's lanes, both upstream and downstream from the selected location.

This feature is an alternative to visually observing the transport belt contents.


## Offshore pump placement menu
In the mod, when you try to place an offshore pump near water, the game automatically find and lists valid locations, starting from those nearest to you. Upon selecting an option, the pump is automatically placed. 

This feature is an alternative to to the visual overlay that shows which pump placements are valid.


## Train menu
The train menu of the mod gives information about the structure and contents and schedule of a train. In vanilla, this information can be obtained from visual observation and sidebar menus and the graphical train menu.


# Building
## Building previews
In the mod, a building can either be dropped directly in front of the character, or it can be precisely placed using the cursor. When the building is held by the cursor, it is always held by its top left corner, even though the current graphical preview does not match the functional preview in terms of the position and rotation. We are working on fixing that.

In addition, the mod offers the option to nudge placed buildings, by essentially rapidly picking them up and putting them down one tile to the side.

These building features are effectively the same as building using a mouse-controlled cursor.


## Build lock mode

In this mode, items are placed down behind the player as they walk or as they move the cursor. This is the alternative to building by dragging the cursor using the mouse.

## Mine lock mode
In this mode, items are mined as they are touched by the cursor. This is the alternative to mining by dragging the cursor using the mouse.

## Group mine
For some entities, this command lets you mine all matching entities nearby. It works for tasks such as cutting trees quickly, which is easier to do precisely when you have visual assistance.

# Rail systems
## Rail analyzer
This feature reads the next entity ahead along a rail. It is a simple alternative to visually observing what is ahead on the rail. The tool also gives precise distance information so that trains can be manually aligned with stations.

## Rail building tools
The vanilla rail planner tool is mouse-based and not accessible via scripts. Therefore the mod has its own rail building tools. You can place vertical or horizontal rail pieces freely, and then there are building menus to add curved rails, rail signals, train stops, and the like. There is also the rail appender tool to simply extend forward an end rail.

## Rail signal placement
In the mod, pairs of rail chain signals can be placed on straight rails. Signal blocks can be designed accordingly. This means that one-way rails are currently not supported but at the same time the systems designed in the mod would have a minimal number of deadlocks. This is desirable because sorting through deadlocks requires visual problem solving and we do not yet have tools that would be alternatives to this.

## Instant train scheduler
The mod currently allows you to build a train schedule in one click. It makes the train add all reachable train stations to its schedule with a 5 minute waiting condition. This is a simplified alternative to building complex train schedules with the vanilla graphical menu. We are planning to improve the mod's scheduling tools in the future.

## Train naming
The mod allows you to name every train so that you can easily tell them apart. This is the alternative to changing the color of a train in vanilla gameplay.

## Rail crossing alerts
When you stand on or by a rail tile, this feature gives audio cues when trains are moving around you, towards you, or towards the rail near you. The audio alerts let you know that you should get off the rails. They work as an alternative to checking the map or observing the surroundings in order to see if a rail is safe for crossing.



# [Return Home](https://github.com/Crimso777/Factorio-Access/wiki)