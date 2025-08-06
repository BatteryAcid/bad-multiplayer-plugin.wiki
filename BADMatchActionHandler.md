⭐️ Currently named BADMatchHandler ([there's an issue to fix name](https://github.com/BatteryAcid/bad-multiplayer-plugin/issues/6))

[Source Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/match_actions/bad_match_action_handler.gd)

The `BADMatchActionHandler` is a Node/Tool used to handle common functionality and custom actions that may happen during game play. This Node will be added to your game play scene.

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
