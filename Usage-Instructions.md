# Usage Instructions

Notes:  
- [Example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/tree/main/examples/basic_multiplayer)
- Assumes game has the following scene flow: [MainMenu -> Loading -> Game]
  - Since this currently is made for match based games, it supports a menu overlay between matches versus changing to a whole new scene.

# Usage

There are main components that you will use to make this plugin work:

1. [BADMP](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd) (Autoloader)
    - The main way to access the plugin's functionality.
2. [BADMatchHandler](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/bad_match_handler.gd) (Node)
    - Provides methods for common functionality like readying a player before the match, getting the player's spawn point, or connecting menu signals to access match specific items, etc.

TODO: for BADMatchHandler:  
- Create a script, extend from `BADMatchHandler`, and attach it to a `Node` in your game scene.



### Define Game Scenes

This plugin assumes you will build a main menu, loading, and game scene. 

The plugin assumes two entry points to start a game:
- host_game
  - This is where you want
- join_game

# Troubleshooting

_Why do I have lag?_
- For games that synchronize player movement and action, you will likely need some form of lag compensation.
  - You may not notice latency issues until you move away from local testing. Always make sure to test this early on and integrate your lag compensation from the beginning. This will save you a lot of headaches!
  - [Netfox is an excellent solution for this!](https://github.com/foxssake/netfox)
