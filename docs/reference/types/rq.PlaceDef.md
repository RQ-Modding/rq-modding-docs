# rq.PlaceDef

`since 2.81.0`

What `rq.world.place` takes: a place of the mod's own on the game's world map.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The place's id, such as "mymod:harbour", 1 to 64 bytes. A scene's world map, a quest's place and the travel map take it. |
| `name` | `string` | The name its tag shows, 1 to 40 characters, with no line break. |
| `x` | `integer` | Where the tag points on the game's 1024 by 768 screen: x, 0 to 1023. The tag opens to the right of a point left of 512, and to the left of one at 512 or more. |
| `y` | `integer` | Where the tag points: y, 0 to 767. |

## Used by

[`rq.world.place`](../api/rq.world.md#rqworldplace)
