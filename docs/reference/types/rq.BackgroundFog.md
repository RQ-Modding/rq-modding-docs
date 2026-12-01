# rq.BackgroundFog

The fog of a mod's background (`rq.BackgroundDef`'s `fog`): linear, nothing at `near` and all
`color` at `far`, by the distance from the fight's camera.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `near` | `number` | Where it starts, in metres from the camera, 0 to 1000. |
| `far` | `number` | Where it is whole, in metres, above `near` and at most 1000. The view ends at 50 m. |
| `color` | `number[]` | Its colour, `{ r, g, b }`, each 0 to 1. |

## Used by

[`rq.BackgroundDef`](rq.BackgroundDef.md)
