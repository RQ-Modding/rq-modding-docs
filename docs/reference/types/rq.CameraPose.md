# rq.CameraPose

`since 2.83.0`

A pose of the camera, for `rq.camera.move` and its `path`.

Give `look`, or `pitch` and `yaw`, or neither; a field left out keeps the pose before it (the
camera's own for the first).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `to` *(optional)* | `rq.CameraPoint` | Where the camera stands. |
| `look` *(optional)* | `rq.CameraPoint` | A point it looks at: its pitch and yaw follow, and on the way there it turns its eye from where it looked to that point. |
| `pitch` *(optional)* | `number` | Degrees up, -89 to 89; below 0 looks down. |
| `yaw` *(optional)* | `number` | Degrees, -720 to 720: 0 looks along +z, 90 along -x. A move turns by the shorter way. |
| `roll` *(optional)* | `number` | Degrees of tilt, -180 to 180. |
| `fov` *(optional)* | `number\|false` | The field of view in degrees across, 5 to 150; `false` the game's again. |

## Used by

[`rq.CameraMove`](rq.CameraMove.md)
