# rq.RoomInfo

A room a mod made, in `rq.dungeon.rooms()`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The room's id. |
| `mod` | `string` | The id of the mod that made it. |
| `no` | `integer` | Its number in the game's map table. |
| `file` *(optional)* | `string` | The file, as the mod gave it; nil for a room built from a layout. |
| `layout` *(optional)* | `string` | The layout, as the mod gave it; nil for a room of a file. Since 2.75.0. |
| `skin` *(optional)* | `string` | The layout's skin, such as "castle", or the path of a skin file of the mod's own as the layout gives it, such as "skins/crypt.json"; nil for a room of a file. Since 2.75.0. |
| `base` *(optional)* | `string` | The RQ MOD skin whose rules the layout's skin takes: `skin` itself, or a skin file's `base`, such as "castle"; nil for a room of a file. Since 2.75.0. |
| `start` | [`rq.RoomStart`](rq.RoomStart.md) | The start, with its `facing`. |
| `exits` | `table<"N"\|"S"\|"E"\|"W",` [`rq.RoomCell`](rq.RoomCell.md) `>` | The exits' cells, by side. |
| `spots` | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The spots. |
| `wide` | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The wide spots. |
| `triangles` | `integer` | The triangles drawn (the walk mesh apart). |
| `walk` | `integer` | The walk mesh's triangles. |
| `floor` | `integer` | The cells whose middle is over the walk mesh. |

## Used by

[`rq.dungeon.rooms`](../api/rq.dungeon.md#rqdungeonrooms)
