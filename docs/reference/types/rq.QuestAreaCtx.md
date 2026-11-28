# rq.QuestAreaCtx

What an area's `setup` gets (`rq.QuestArea.setup`).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The quest's id. |
| `quest` | `integer` | The quest's number in this save. |
| `area` | `integer` | The area, 1 to 16. |
| `row` | `integer` | The area's row, 1 (north) to 4. |
| `col` | `integer` | The area's column, 1 (west) to 4. |
| `first` | `boolean` | The party enters the area for the first time in this run. Also true for an area loaded anew because the room its save holds is made by no mod now (`rq.dungeon.room`). |
| `room` | `string\|nil` | The id of the mod's room the area plays on (`rq.dungeon.room`); nil on a stock room or a fixed map. Since 2.74.0. |
| `floor` | `integer` | The area's floor (`rq.QuestMap.floors`), 1 on a map of one floor. Since 2.74.0. |

## Used by

[`rq.QuestArea`](rq.QuestArea.md)
