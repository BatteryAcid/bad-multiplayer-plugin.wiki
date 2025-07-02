# Usage Instructions

Notes:  
- [Example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/tree/main/examples/basic_multiplayer)
- Assumes game has the following scene flow: [MainMenu -> Loading -> Game]
  - Since this currently is made for match based games, it supports a menu overlay between matches versus changing to a whole new scene.

# Usage

There are main components to make this plugin work:

1. [BADMP](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd) (Autoloader)
    - The main way to access the plugin's functionality.
2. [BADMatchHandler](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/bad_match_handler.gd) (Node)
    - Provides methods for common functionality like readying a player before the match, getting the player's spawn point, or connecting menu signals to access match specific items, etc.

TODO: for BADMatchHandler:  
- Create a script, extend from `BADMatchHandler`, and attach it to a `Node` in your game scene.


***


### Set Game Scenes

> [!NOTE]
> This plugin assumes your game has a _main menu_, _loading_, and _game scene_.

Inform `BADMP` which scenes correspond to the main, loading and game scenes respectively.
- This code should run before you access any multiplayer functionality.
- In the example, this is in the `_ready()` function of the `main` scene script. The same `main` scene that represents the main menu set below.

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main.gd)
```GDScript
    BADMP.add_scene(BADSceneManager.MAIN, "res://examples/basic_multiplayer/main.tscn")
    BADMP.add_scene(BADSceneManager.GAME, "res://examples/basic_multiplayer/game.tscn")
    BADMP.add_scene(BADSceneManager.LOADING, "res://examples/basic_multiplayer/loading.tscn")
```

The plugin assumes two entry points to start a game:
- host_game
  - This is where you want
- join_game




# Troubleshooting

_Why do I have lag?_
- For games that synchronize player movement and action, you will likely need some form of lag compensation.
  - You may not notice latency issues until you move away from local testing. Always make sure to test this early on and integrate your lag compensation from the beginning. This will save you a lot of headaches!
  - [Netfox is an excellent solution for this!](https://github.com/foxssake/netfox)
