This event is sent whenever you die. This can happen either in a level or in the hub world, with different event arguments available depending on if you are in a run.

## Available Event Arguments

### When in a run

| Name | Example | Description |
|------|-------------| ------------------|
| eventType | `Died` | The type of event. This will always be `Died` for this event. |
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

### When _not_ in a run

| Name | Example | Description |
|------|-------------| ------------------|
| eventType | `Died` | The type of event. This will always be `Died` for this event. |
| inRun | `False` | Whether the player is in a run or not. |
| maxLives | `3` | The maximum number of lives. |
| maxHealth | `100` | The maximum health of the player. |
| maxEnergy | `1` | The maximum energy of the player. Note as of the first release of this mod it's best used for percentage of energy available. |