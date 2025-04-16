This event is sent when you start a level/fragment. Note that some things you may not consider "levels" such as shops and rest areas may trigger this event. You can use `currentLevelType` to determine what type of level it is.

Also note that `currentLevelType` will be `Boss` for all levels during the Keep Running mode.

## Available Event Arguments

| Name | Example | Description |
|------|-------------| ------------------|
| eventType | `LevelStart` | The type of event. This will always be `LevelStart` for this event. |
| inRun | `True` | Whether the player is in a run or not. |
| isEndless | `False` | Whether the run is configured to be endless. |
| isKeepRunning | `False` | Whether the run is currently in the Keep Running state post-boss. |
| shardId | `0` | The ID of the shard. Add one to get the shard number for shards 1-10. Endless Shard has a shardId of `100` |
| seed | `1744746608` | The seed of the run. |
| queuedNodeCount | `0` | The number of queued nodes in the current path. |
| runTitle | `Forest 1` | The title of the run. |
| lives | `3` | The number of lives remaining. |
| maxLives | `3` | The maximum number of lives. |
| currentLevel | `0` | The current level of the run. |
| currentLevelType | `Default` | The type of the current level. Values are `Default`, `Shop`, `Challenge`, `Encounter`, `Boss`, and `RestStop` |
| currentHealth | `100` | The current health of the player. |
| maxHealth | `100` | The maximum health of the player. |
| currentEnergy | `0.126` | The current energy of the player. Note as of the first release of this mod it's best used for percentage of energy available. |
| maxEnergy | `1` | The maximum energy of the player. Note as of the first release of this mod it's best used for percentage of energy available. |