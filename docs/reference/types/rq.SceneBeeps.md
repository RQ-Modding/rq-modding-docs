# rq.SceneBeeps

`since 2.78.0`

A face's beeps of a mod's own: the sounds the game plays in turn while a line's letters come in.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `sounds` | `integer[]` | One or two sound numbers, played in turn (one plays for both): the game's, or a mod's file from `rq.sound.add`. |
| `wait` *(optional)* | `integer\|integer[]` | The time in ms before the next beep, 0 to 2000, one for both or one for each sound. Default 70, as the game's own faces mostly have. |

## Used by

[`rq.SceneTextOpts`](rq.SceneTextOpts.md), [`rq.scene.beeps`](../api/rq.scene.md#rqscenebeeps)
