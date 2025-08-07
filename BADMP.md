> [Source Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd)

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

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main_menu.gd)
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

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main_menu.gd)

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

# Dedicated Server

If you want to build a dedicated server, use the `BADMP.is_dedicated_server()` check when your main scene starts:

> [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/main_menu.gd)
```GDScript
if BADMP.is_dedicated_server():
    print("Starting dedicated server build")
    # NOTE: only supports ENet dedicated server builds
    BADMP.host_game(BADNetworkConnectionConfigs.new(BADMP.AvailableNetworks.ENET, "localhost"))
```

***

# Guide

Using the BADMP autoload is the main way to use this plugin. It exposes some common functionality for match based multiplayer games.

### Hosting and Joining Games
```GDScript
# Usage documented above
host_game(network_configs: BADNetworkConnectionConfigs)
join_game(network_configs: BADNetworkConnectionConfigs)
```

### Performing Match Actions
```GDScript
# Executes the action identified by the passed in BADMatchActionInfo. 
perform_match_action(match_action_info: BADMatchActionInfo)
```

### Utilities
```GDScript
# State utilities that use the state held by the Match Action Handler implementation
is_game_over()
get_match_state()
set_match_state(state: String)
is_match_state_active(state_to_check: String) -> bool

# Returns the next spawn location as provided by the Match Action Handler implementation
# of [get_spawn_point]. So keep that in mind when you override the [get_spawn_point] function.
# This could be an area of improvement, maybe not rely on the [get_spawn_point].
get_next_spawn_location(player_name: String)

# Terminates connection and loads the main menu scene.
exit_gameplay_load_main_menu()

# Check to see if the current build is running as a `Dedicated Server`
is_dedicated_server()

# TODO: stores the game_id for use with `Noray` or similar systems where you need an ID to join a game.
# Not currently supported, but stubbed out for future use.
set_game_id(available_network: AvailableNetworks, game_id: String) 

# There are setter/getter functions for the various managers used behind the scenes. 
# They can be used if you wish to set a custom implementation of any of the managers.

```


