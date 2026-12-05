# rq.CameraPlace

`since 2.83.0`

A point by a place in the view, for `rq.camera.move`: one of `cell`, `party` and `on`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `cell` *(optional)* | `integer[]` | On a quest's map: a cell `{ x, z }`, each 0 to 49; the point is its middle, on its floor. |
| `party` *(optional)* | `true` | On a quest's map: the party's figure, at its feet, where it is at the call. |
| `on` *(optional)* | `integer` | In a fight: the enemy at place 1 to 5, at its feet. |
| `up` *(optional)* | `number` | Metres above the place, -100 to 100. Default 0. |
