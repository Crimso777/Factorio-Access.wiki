# About launcher features - Last updated February 5th, 2024.

Factorio Access uses its own launcher for managing the game and individual save files. This is because the official graphical game menus have limited OCR access because many parts rely on graphical features such as sliders or icons. The launcher is being improved alongside mod development and has a number of features itself. These are explained on this page in detail.

# Game configuration
## Configuration at the first launch
When you first run the launcher, it offers to configure its language to use your system language. Next, it offers to configure game settings to required for the mod to work, and also some recommended settings. You can decide for each setting individually or you can approve all changes in one step. The launcher then edits the game's "config.ini" file to save the new settings.

## Configuration after the first launch
If you want to configure the game differently, you can directly edit or delete your "config.ini" file. It is located inside the folder named "config", under the main Factorio data folder. If you delete this file, the mod launcher will create it again and go through the recommended settings with you again.

You can also edit the config file yourself line by line using a text editor such as Notepad. In this file, if a line has a semicolon character at the start, it is a comment only and the game ignores it. Some of the comments offer basic info about the settings, but generally you need to know what you are doing. When editing this file, if you want to explore the proposed mod settings and their explanations again, you can find the relevant files inside the "config changes" folder, which has the following path under the main Factorio data folder: "mods\FactorioAccess\config_changes".

# Creating a new game
You can create a new Freeplay Mode game from the launcher. This is the most popular Factorio game mode by far, and it is the only supported mode. For every new game, a new world map is generated using a randomly chosen map seed number. You can generate the same map again if you use the same seed number. There are also several map settings that can be chosen, but to make the setup easier, you can simply choose from among the map presets.

## Map presets
* The recommended map preset for new players is "Compass Valley", which is a custom peaceful map that generates with the same seed every time. This makes geography-based discussions a lot easier. Every other map preset uses a random seed by default.
* The "No enemies" map preset removes enemies entirely from the world, so that you do not need to worry about combat at all. This preset uses default settings for every other aspect of map generation.
* The "Peaceful" map preset makes enemies not attack you unless you attack them first, and they do not expand their bases. This makes combat mostly optional. This preset uses default settings for every other aspect of map generation.
* The "Default" preset is the officially recommended way to play the game. Enemies are aggressive and they slowly expand their bases. The aggression includes reacting to your presence nearby and to your pollution when it starts to reach their bases.
* The "Rich resources" preset is like the default preset but resource patches are more bountiful. All other settings including enemy settings are as default.
* The "Rail world" map preset creates a map that makes it important to use trains. Enemies are aggressive but they do not expand their bases, so you only have to defeat each base once. Furthermore, it makes resource patches larger and further apart.


## Details about individual map settings
This section is still being written. A lot of these options will not make much sense to inexperienced players, but veteran players may enjoy tuning them as they wish.

# Continuing a singleplayer game
You can load existing or imported save game files from this part of the launcher. Saved games are listed in terms of recency, with the latest on top. These games include worlds that you can rename while exiting a game session, and they also include copies of the demo maps.

# Multiplayer game setup
This section is still being written but you can find the basic info in the wiki home page FAQ section
