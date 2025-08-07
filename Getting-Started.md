Use the `Documentation` sidebar to navigate the docs

# Motivation

This plugin provides a simple set of methods to host or join a game, respectively, regardless of network type. Eventually, the goal is to support additional networking options like Noray, Steam, WebSockets, etc. The plugin hides the typical boilerplate needed to manage players connecting and disconnecting from the game, and exposes common functionalities through a simple set of methods.

- Video guides here: TODO

# Installation

Install the extension from the `AssetLib` tab in the Godot editor, search for `BAD Multiplayer`:
* https://godotengine.org/asset-library/asset/4123
> Make sure you enable the plugin after installing!

# Overview

There are two main components that make this plugin work:

1. [BADMP](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMP) (Autoloader)
    - The main way to access the plugin's functionality.
    - [BADMP Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd)
2. [BADMatchActionHandler](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMatchActionHandler) (Node)
    - Provides methods for common functionality like readying a player before the match, getting the player's spawn point, or connecting menu signals to access match specific items, etc.
    - This also handles custom actions that the match may need like when a player is killed or after a player is respawned.
    - [BADMatchActionHandler Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/match_actions/bad_match_action_handler.gd)

# Before you start

- Assumes game has the following scene flow: 
  - `[MainMenu -> Loading -> Game]`
  - Since this currently is made for match based games, it supports a menu overlay between matches versus changing to a whole new scene.
- Default network is ENet (UDP) and [runs the server on port 8080](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/networks/enet_network.gd)
***

# Getting Started
1. [Follow the "Setup" Instructions for BADMP](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMP#setup)
2. [Follow the "Setup" Instructions for BADMatchActionHandler](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMatchActionHandler#setup)
3. [Check out the Getting Started example](https://github.com/BatteryAcid/bad-multiplayer-plugin/tree/main/examples/getting_started)
    - A very straightforward demonstration of how to get multiplayer up and running with the BAD Multiplayer plugin!
4. [Review the BADMP guide](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMP#guide) to get an idea of the available functionalities
5. [Check out how to use match actions](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMatchActionHandler#perform-custom-match-actions) to execute match-meta functionality as needed during the match. 
    - Like updating scores or hiding a panel when a player is killed or respawned, etc.


> [!TIP]
> To run the examples, clone this project, open the `main_menu` scene for the respective example, and hit the `Run Current Scene` button.

# Next Steps

Once you've got the `Getting Started` example working, check out the more advanced [Basic Multiplayer example](https://github.com/BatteryAcid/bad-multiplayer-plugin/tree/main/examples/basic_multiplayer):
  - a complete game that tracks score and how it determines the winner
  - demonstrates how to use BADMatchActions to handle custom actions during the match
  - how to build a menu for selecting different network types
  - how to setup a menu for use during game play
  - exercises more BADMP and BADMatchActionHandler functionalities


