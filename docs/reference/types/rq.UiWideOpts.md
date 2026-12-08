# rq.UiWideOpts

`since 2.87.0`

Options of `rq.ui.set_wide`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `stretch` *(optional)* | `integer[]` | The game's sprites, by number as `rq.sprite.scene` and `rqmod-ctl scene` list them, drawn across the whole frame when they lie across the game's whole width at x 0, such as a colour laid over the 3D view. Up to 64. Default none. |
| `fade` *(optional)* | `integer` | How long the bands take to fade to black when the frame stops, in ms, 0 to 2000. On a call with false, the fade of that letting go. Default 150. |
| `max_aspect` *(optional)* | `number` | The widest the frame may be, as its width over its height, 1.34 to 3 (the game's picture is 1.33). Default 2.4. |

## Used by

[`rq.ui.set_wide`](../api/rq.ui.md#rquiset_wide)
