# rq.CameraMove

`since 2.83.0`

A move of `rq.camera.move`: a pose, or a `path` of poses, with its time.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `path` *(optional)* | [`rq.CameraPose`](rq.CameraPose.md) `[]` | Poses to pass through in turn, 1 to 64, in the place of one pose. Each takes an equal share of the time, along a smooth curve through their points. |
| `ms` *(optional)* | `integer` | The move's time in milliseconds, 0 to 600000. Default 1000; 0 is at once. |
| `ease` *(optional)* | `"linear"\|"in"\|"out"\|"in_out"` | How the move goes over its time: evenly, starting slowly, ending slowly, or both. Default `"in_out"`. |
| `wait` *(optional)* | `boolean` | Return at the move's end (see `rq.camera` for where it can wait). |

## Used by

[`rq.camera.move`](../api/rq.camera.md#rqcameramove)
