# rq.CameraRelease

`since 2.83.0`

A release of `rq.camera.release`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `ms` *(optional)* | `integer` | The way back's time in milliseconds, 0 to 600000. Default 500; 0 gives the camera back at once. |
| `ease` *(optional)* | `"linear"\|"in"\|"out"\|"in_out"` | As a move's. Default `"in_out"`. |
| `wait` *(optional)* | `boolean` | Return when the camera is given back. |

## Used by

[`rq.camera.release`](../api/rq.camera.md#rqcamerarelease)
