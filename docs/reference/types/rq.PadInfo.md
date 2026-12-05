# rq.PadInfo

`since 2.84.0`

What `rq.pad.info` gives.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `on` | `boolean` | The Gamepad setting is on. |
| `connected` | `boolean` | A pad is connected (with the setting on). |
| `name` *(optional)* | `string` | The pad's name, as SDL gives it (`"Xbox Series X Controller"`), while connected. |
| `kind` *(optional)* | `"xbox"\|"playstation"\|"switch"\|"other"` | The pad's kind while connected, for a mod that shows button names. |
| `last` *(optional)* | `"pad"\|"keys"\|"mouse"` | What the player used last; nil until one is used. |
| `agent` | `boolean` | The agent's pad stands in for the real one (`rq.pad.set` or `rqmod-ctl pad`). |
| `cursor` | `boolean` | The right stick moved the mouse last: A presses the left button and B the right one, until an arrow (the D-pad or the left stick) gives them back to Enter and Space. |

## Used by

[`rq.pad.info`](../api/rq.pad.md#rqpadinfo)
