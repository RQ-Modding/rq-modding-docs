# rq.EffectRow

An effect as `rq.battle.effect` gives it back and `rq.battle.effects()` lists it.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | Its id. |
| `mod` | `string` | The mod that made it. |
| `file` | `string` | Its file, from that mod's folder. |
| `objects` | `integer` | Its objects, 1 to 64. |
| `billboards` | `integer` | Its objects of kind "billboard": pictures facing the camera. |
| `models` | `integer` | Its objects of kind "model". |
| `shakes` | `integer` | Its objects of kind "shake": shakes of the fight's camera. |
| `particles` | `integer` | Its particles together, at most 2000 (a shake has none). |
| `pictures` | `integer` | The PNG files it names. |
| `model_files` | `integer` | The glTF files it names. |
| `first` | `integer` | Its first frame, at 30 a second. |
| `last` | `integer` | Its last frame: a play lasts from `first` to `last`, (last - first) / 30 seconds at the game's speed. |
| `bones` | `string[]` | The bones its places name, each once: a monster lacking one draws that place at its own place. |
| `play_bone` | `boolean` | Whether a place names the bone `""`, the one `rq.battle.play_effect`'s `bone` gives. |

## Used by

[`rq.battle.effect`](../api/rq.battle.md#rqbattleeffect), [`rq.battle.effects`](../api/rq.battle.md#rqbattleeffects)
