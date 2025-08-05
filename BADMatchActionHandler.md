⭐️ Currently named BADMatchHandler ([there's an issue to fix name](https://github.com/BatteryAcid/bad-multiplayer-plugin/issues/6))

[Source Script](https://github.com/BatteryAcid/bad-multiplayer-plugin/blob/main/addons/bad.multiplayer/match_actions/bad_match_action_handler.gd)

The `BADMatchActionHandler` is a Node/Tool used to handle common functionality and custom actions that may happen during game play. This Node will be added to your game play scene.

# Setup

Complete the following:

1. In your `game` scene, add a child node of type `BADMatchHandler` [(again, this will be renamed in the next update)](https://github.com/BatteryAcid/bad-multiplayer-plugin/issues/6)
    - rename it to `MatchActionHandler` or something relevant to your game scene
2. There's some basic functionality in the attached script, but it's very likely you'll want to customize this logic. So create a new script and extend from `BADMatchHandler`, call it `match_action_handler.gd` or whatever you'd like.
3. Update the attached script in the above `MatchActionHandler` node, to point to the script you just created.
- TODO