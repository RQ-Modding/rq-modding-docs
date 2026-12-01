# rq.EffectPlay

What `rq.battle.play_effect` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `on` *(optional)* | `integer` | The enemy it plays on, by its place, 1 to 5: its places named `target` are the monster's place, `bone` its bones. Default: none, so it plays at `at`. |
| `at` *(optional)* | `number[]` | The point it plays at, `{ x, y, z }` in metres, each -100 to 100 (x to the view's right, y up, z away from the camera): its places named `target` are this point, and a `bone` place is the point too. Not with `on`. Default: `{ 0, 0, 0 }`, the middle front place's ground. |
| `bone` *(optional)* | `string` | The bone its places name `""` (`{ "bone": "" }`), 1 to 64 bytes, as `rq.battle.bones` gives them. Default: none, so those places are the monster's place. |
| `wait` *(optional)* | `boolean` | Whether the call returns only once the effect has ended, which needs a job from `rq.spawn`. Default: false. |

## Used by

[`rq.battle.play_effect`](../api/rq.battle.md#rqbattleplay_effect)
