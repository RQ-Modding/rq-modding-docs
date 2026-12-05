# rq.CameraInfo

`since 2.83.0`

What `rq.camera.get` gives.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `view` | `"map"\|"fight"` | The view. |
| `at` | `number[]` | Where the camera stands, `{ x, y, z }` in metres. |
| `pitch` | `number` | Degrees up. |
| `yaw` | `number` | Degrees: 0 looks along +z, 90 along -x. |
| `roll` | `number` | Degrees of tilt. |
| `fov` | `number` | The field of view drawn, in degrees across. |
| `forward` | `number[]` | The way it looks, of length 1: `{ -sin(yaw) * cos(pitch), sin(pitch), cos(yaw) * cos(pitch) }`. |
| `held` | `boolean` | A mod holds it. |
| `holder` *(optional)* | `string` | The mod that holds it. |
| `moving` | `boolean` | A move or a release is under way. |
| `game` *(optional)* | [`rq.CameraGamePose`](rq.CameraGamePose.md) | While held: the game's own camera, where it would be. |

## Used by

[`rq.camera.get`](../api/rq.camera.md#rqcameraget)
