# rq.RoomInfo

A room a mod made, in `rq.dungeon.rooms()`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The room's id. |
| `mod` | `string` | The id of the mod that made it. |
| `no` | `integer` | Its number in the game's map table. |
| `file` | `string` | The file, as the mod gave it. |
| `start` | [`rq.RoomStart`](rq.RoomStart.md) | The start, with its `facing`. |
| `exits` | `table<"N"\|"S"\|"E"\|"W",` [`rq.RoomCell`](rq.RoomCell.md) `>` | The exits' cells, by side. |
| `spots` | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The spots. |
| `wide` | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The wide spots. |
| `triangles` | `integer` | The triangles drawn (the walk mesh apart). |
| `walk` | `integer` | The walk mesh's triangles. |
| `floor` | `integer` | The cells whose middle is over the walk mesh. |

## Used by

[`rq.dungeon.rooms`](../api/rq.dungeon.md#rqdungeonrooms)
