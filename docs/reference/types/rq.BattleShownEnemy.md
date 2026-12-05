# rq.BattleShownEnemy

`since 2.83.0`

An enemy in `rq.BattleShownCtx`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `on` | `integer` | Its place, 1 to 5, as `rq.battle.motion`, `rq.camera.move`'s `on` and `rq.battle.play_effect` take it. |
| `iic` *(optional)* | `integer` | Its roster slot, as `rq.chara.get` takes it. |
| `monster` *(optional)* | `integer` | Its monster's number, as `rq.monster.get` takes it. |

## Used by

[`rq.BattleShownCtx`](rq.BattleShownCtx.md)
