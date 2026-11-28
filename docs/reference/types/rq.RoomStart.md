# rq.RoomStart

Where the party starts in a mod's room (`rq.RoomDef`'s `start`).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `x` | `integer` | The column, 0 (west) to 49 (east). |
| `z` | `integer` | The row, 0 (south) to 49 (north). |
| `facing` *(optional)* | `"N"\|"E"\|"S"\|"W"` | The way the party faces. Default: "S", as in most of the game's rooms. |

## Used by

[`rq.RoomDef`](rq.RoomDef.md), [`rq.RoomInfo`](rq.RoomInfo.md)
