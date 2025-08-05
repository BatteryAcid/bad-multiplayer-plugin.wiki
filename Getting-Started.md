# Before you start
  
- [Example implementation available here](https://github.com/BatteryAcid/bad-multiplayer-plugin/tree/main/examples/basic_multiplayer)
- Assumes game has the following scene flow: 
  - `[MainMenu -> Loading -> Game]`
  - Since this currently is made for match based games, it supports a menu overlay between matches versus changing to a whole new scene.

# Installation

Install the extension from the `AssetLib` tab in the Godot editor, search for `BAD Multiplayer`:
* https://godotengine.org/asset-library/asset/4123

# Overview

There are two main components that make this plugin work:
- BADMP (Autoloader)
- BADMatchActionHandler (Node)



1. [BADMP](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMP) (Autoloader)
    - The main way to access the plugin's functionality.
    - [BADMP Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd)
2. [BADMatchActionHandler](https://github.com/BatteryAcid/bad-multiplayer-plugin/wiki/BADMatchActionHandler) (Node)
    - Provides methods for common functionality like readying a player before the match, getting the player's spawn point, or connecting menu signals to access match specific items, etc.
    - This also handles custom actions that the match may need like when a player is killed or after a player is respawned.
    - [BADMatchActionHandler Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/match_actions/bad_match_action_handler.gd)

***

# Setup

Complete the following steps:
> Make sure you enable the plugin after installing!

1. [Set Game Scenes](#set-game-scenes)
2. [Setup Host and Join game paths](#setup-host-and-join-game-paths)

> [!TIP]
> If you want to run a Dedicated Server check here:
> [Dedicated server support](#dedicated-server)

## Set Game Scenes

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

## Setup Host and Join game paths

The plugin assumes two entry points to start a game:

```GDScript
    # Example Host ENet configs. ENet port defaults to 8080, in this plugin.
    var configs_host = BADNetworkConnectionConfigs.new(BADMP.AvailableNetworks.ENET, "localhost")
    BADMP.host_game(configs_host)

    # Example Join ENet configs for a client
    var configs_join = BADNetworkConnectionConfigs.new(BADMP.AvailableNetworks.ENET, "localhost", 8080)
    BADMP.join_game(configs_join)
```

These functions will establish a host/dedicated-server or join a game based on selected network type.
- This is nice because it doesn't matter what network type is selected, it uses the same function call.
- The only difference is the options that are passed in: `BADNetworkConnectionConfigs` 

> [!NOTE]
> Currently only ENet (local or dedicated server) or Offline is supported. Noray is coming soon, with plans to support Steam Multiplayer Peer in the near future!

Once you build out your menu system for selecting a network type (or maybe you'll only support one), the buttons to start a host (or dedicated server) or join a game should be wired to call `BADMP.host_game(configs)` or `BADMP.join_game(configs)` respectively.

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main.gd)

```GDScript
# Host example
func _on_host_options_submitted(configs_host: BADNetworkConnectionConfigs):
    print("On host configs submitted")
    BADMP.host_game(configs_host)

# Join example
func _on_join_options_submitted(configs_join: BADNetworkConnectionConfigs):
    print("On join configs submitted")
    BADMP.join_game(configs_join)
```

## Dedicated Server

If you want to build a dedicated server, use the `BADMP.is_dedicated_server()` check when your main scene starts:

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main.gd)
```GDScript
if BADMP.is_dedicated_server():
    print("Starting dedicated server build")
    # NOTE: only supports ENet dedicated server builds
    BADMP.host_game(BADNetworkConnectionConfigs.new(BADMP.AvailableNetworks.ENET, "localhost"))
```

# Troubleshooting

_Why do I have lag?_
- For games that synchronize player movement and action, you will likely need some form of lag compensation.
  - You may not notice latency issues until you move away from local testing. Always make sure to test this early on and integrate your lag compensation from the beginning. This will save you a lot of headaches!
  - [Netfox is an excellent solution for this!](https://github.com/foxssake/netfox)


***

### TODO: 
- BADMatchHandler:  
    - Create a script, extend from `BADMatchHandler`, and attach it to a `Node` in your game scene.
- Review common BADMP functions:
    - is_game_over
    - player_respawned
    - player_killed (may change this to player action)
    - get_next_spawn_location
    - exit_gameplay_load_main_menu
- Future:
    - how to add more scenes
    - how to add more network types



