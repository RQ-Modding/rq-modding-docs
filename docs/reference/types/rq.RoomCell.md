# rq.RoomCell

A cell of a quest's map, as `rq.dungeon.grid` counts the 50 by 50 cells of a room: `{ x, z }` or
`{ x = x, z = z }`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `x` | `integer` | The column, 0 (west) to 49 (east). |
| `z` | `integer` | The row, 0 (south) to 49 (north). |

## Used by

[`rq.RoomDef`](rq.RoomDef.md), [`rq.RoomInfo`](rq.RoomInfo.md)
