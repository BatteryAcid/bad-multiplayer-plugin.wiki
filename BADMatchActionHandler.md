> ⭐️ Currently named BADMatchHandler ([there's an issue to fix name](https://github.com/BatteryAcid/bad-multiplayer-plugin/issues/6))
>
> [Source Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/match_actions/bad_match_action_handler.gd)

The `BADMatchActionHandler` is a Node/Tool used to manage Player setup when connecting or disconnecting to/from the game. Also facilitates the execution of custom actions that may happen during game play. This Node will be added to your game play scene. To be used alongside a `MultiplayerSpawner`.

- [Get started here](#setup)
- [For complete usage details, review the **Usage Overview** section below](#usage-overview)


***

# Setup

Complete the following:

1. In your `game` scene, add a child node of type `BADMatchHandler` [(again, this will be renamed in the next update)](https://github.com/BatteryAcid/bad-multiplayer-plugin/issues/6)
    - rename it to `MatchActionHandler` or something relevant to your game scene
    - There's some basic functionality in the attached script, but it's very likely you'll want to customize this logic. So, **create a new script and extend from `BADMatchHandler`**, call it `match_action_handler.gd` or whatever you'd like.
    - Update the attached script in the above `MatchActionHandler` node, to point to the script you just created.
    - Looks like this:
<img width="1648" alt="BADMatchActionHandler init" src="https://github.com/user-attachments/assets/078ef095-ff4f-4a11-a843-436a9dffb68f" /><br><br>

2. Next, connect the `Player` scene and spawn point respectively
    - Looks like this:  
<img width="666" alt="BADMatchActionHandler player scene and spawn point" src="https://github.com/user-attachments/assets/e7d9d075-c956-4c0c-b1bc-f0efb2b529f7" /> <br><br>

3. Finally, override the methods you wish to customize.  
    - At a minimum, override `get_spawn_point` to fit with your game type (3D/2D/etc), but here you can see it was necessary to customize the `ready_player` function as well, to determine which ship animation to set:
    - Looks like this:  <img width="1787" alt="BADMatchActionHandlerSetup" src="https://github.com/user-attachments/assets/797ba4eb-c940-4176-8ce6-179ba5f22876" />


***

# Usage Overview

> [!IMPORTANT]
> Generally, the default functionality reviewed below should work for your multiplayer setup, but you can always override it to support any needed customizations.  

> [!WARNING]
> Some of the functionality should be accessed from the `BADMP` autoload. I'll try to indicate where relevant, but feel free to look over the [BADMP script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/autoloads/bad_mp.gd#L13) to see where it uses `_match_action_handler`.

## Main Concepts

This isn't a step-by-step guide, just a review of how `BADMatchActionHandler` _can_ be used. The only thing that is required is the above [Setup](#setup), which includes overriding the `get_spawn_point` function.

1. [Manage adding/removing a player to/from a game scene](#1-manage-adding-and-removing-players-tofrom-the-game)
2. [Readying a player (set custom properties before spawn)](#2-ready-the-player-for-game-play)
3. **REQUIRED** [Retrieve the player's spawn location (customizable)](#3-required-retrieves-the-player-spawn-point)
4. [Track game state (game over, game play active, etc)](#4-track-the-current-game-state-like-game_play-or-game_over)
5. ⭐️ [Perform custom match actions (player killed, player respawned, etc)](#5-perform-custom-match-actions)
6. [A good place to handle connecting menu signals](#6-connect-menu-signals)


### 1. Manage adding and removing players to/from the game.  
  - Track the list of active players in the game, accessed with `get_players_in_game`.
  - Adds players to a `spawn_point`, same one used by a `MultiplayerSpawner` (to be setup by you).
  - Override `add_player_to_game` and/or `remove_player_from_game` to customize this functionality. <br>
  > Behind the scenes it leverages network events like `on_peer_join/leave`, `on_server_start/stop` to manage adding/removing players to the game respectively. `on_client_stop` to load the main menu when the client is disconnected.

### 2. Ready the player for game play. 
  - Called right before adding the `Player` to the `spawn_point`, so the `Player` will not be spawned yet. 
  - Override `ready_player` to set custom `Player` properties. 
  - Default functionality sets the name to the peer's `network_id`, the authority to 1 (server), and calls to `get_spawn_point`.

### 3. **REQUIRED** Retrieves the `Player` spawn point.
  - Make sure to override `get_spawn_point` to customize the returned spawn location, whether it's a `global_transform` or `Vector2/3`.
  - The default returns nothing, so this must be overridden.

### 4. Track the current game state like `game_play` or `game_over`.
  - Can be customized using `set_match_state`.
  - Use `is_match_state_active(state_to_check)` to check state against a given state.
  - Use the `BADMP` autoload to retrieve the current state `BADMP.get_match_state()`.

### 5. Perform custom match actions
  - [See section below](#perform-custom-match-actions)

### 6. Connect menu signals
  - By overriding the `BADMatchActionHandler` with your own script, you have access to your `Game` scene where you may want to connect menu signals like buttons and text labels. 
  - This can be helpful if you want to support in-game actions like "Play Again", "End Game", etc. 
  - [See this in action here](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/match_action_handler.gd#L14)

***

## Perform custom match actions

Match actions are match related things that can happen during a game, like a player is killed or a player respawned. The idea is to capture match-meta logic for these events, into easily manageable "actions", that can be performed as needed. So not the actual logic for what happens to the player upon being killed, but the match-meta like updating menus, UI elements, and/or keeping track of scores. This is one of the main responsibilities of the `BADMatchActionHandler`. _Maybe I'll rename all this if a better name presents itself..._

## How to create BADMatchActions

One you have setup an implementation of `BADMatchActionHandler` in your game scene, as [detailed above](#setup), you can "register" match actions with the handler. 

> [!IMPORTANT]
> Match actions are automatically "registered" when added as a child to the `BADMatchActionHandler` node:

- Select your `BADMatchActionHandler` node in the game scene, `Add Child Node`, select `BADMatchAction`
- Rename it to represent the action like `PlayerRespawnedAction`.
   - <img width="800" alt="Screenshot 2025-08-07 at 11 12 03 AM" src="https://github.com/user-attachments/assets/5f437733-039e-4155-acfb-45d426ccb9aa" />

- By itself, `BADMatchAction` doesn't do anything, so create a new script, `extend BADMatchAction` and give it a `class_name`. Assign this script to the node you just added. 
  - Simplest implementation of a `BADMatchAction`:
  <br><img width="741" alt="Simplest implementation of a BADMatchAction" src="https://github.com/user-attachments/assets/e04c7b5d-e05d-43e7-8b96-4a8fe2c27607" />
  - Add a signal for the action (that gets emitted behind the scenes when calling `BADMP.perform_match_action(match_action_info: BADMatchActionInfo)`)
    - Make sure to return that signal inside the overridden `get_action_signal()`
  - Override the `perform(match_action_info: BADMatchActionInfo)` function with the logic needed for the event. 
    - This is called automatically when `BADMP.perform_match_action` is called with a action.
  - In the example above, I'm hiding the match scores panel once the player is respawned back into the game. 
  - The action can be performed by calling:
    - [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/6ec10fb554239adb67582ae3ab7580a78119c1d7/examples/basic_multiplayer/scripts/player.gd#L46)
    ```GDScript
      # Pass the class_name into a new BADMatchActionInfo to tell BADMP which action to perform
      BADMP.perform_match_action(BADMatchActionInfo.new(&"PlayerRespawnedAction"))
    ```

You may be wondering, what's a `BADMatchActionInfo`? That is for more advanced usage where you need to pass some data into the action.

## Advanced `BADMatchAction` Usage

See the full file below.

- Here we grab a reference to `match_action_handler` so we can access exported properties like scores, titles/labels, UI panels, etc.
- Also provides access to use the functions inside the match action handler like updating match state:
    ```GDScript
    @onready var _match_handler = get_match_action_handler()	
    ```
- The other big takeaway is the use of `BADMatchActionInfo` with a nested class. Do this when you need to pass some data as part of performing the match action. In this case I'm passing the `player_name`.
- You must override the `init` function and call `super` with the name of the action.
- This is how it's used:
    - [example usage](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/6ec10fb554239adb67582ae3ab7580a78119c1d7/examples/basic_multiplayer/scripts/player.gd#L69)
    ```GDScript
    var action_info = PlayerKilledAction.PlayerKilledActionInfo.new(name)
    BADMP.perform_match_action(action_info)
    ```


See the example implementation for PlayerKilledAction:
  - https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/examples/basic_multiplayer/scripts/match_actions/player_killed_action.gd
  - <img width="1050" alt="example implementation for PlayerKilledAction" src="https://github.com/user-attachments/assets/021ac350-b81e-4c0a-9a67-83c3c490b24b" />
