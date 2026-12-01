# rq.EffectHandle

A play of a 3D effect (`rq.battle.play_effect`).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The effect's id. |
| `first` | `integer` | Its first frame. |
| `last` | `integer` | Its last frame. |
| `frame` | `fun(): number\|nil` | The frame it is at, from `first` to `last` (fractional: the game's 3D runs at its own rate); nil once it has ended or been stopped. |
| `playing` | `fun(): boolean` | Whether it still plays. |
| `stop` | `fun()` | Ends it now; nothing after it has ended. |

## Used by

[`rq.battle.play_effect`](../api/rq.battle.md#rqbattleplay_effect)
