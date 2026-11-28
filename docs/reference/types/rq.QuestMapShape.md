# rq.QuestMapShape

The shape of a mod's quest's map, in `rq.QuestData.map`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `start` | `integer` | The area the party enters first. |
| `tileset` *(optional)* | `integer` | The map's tileset (`rq.ids.map_kind`); nil when each area gives its own. |
| `areas` | `table<integer, {exits: string, room?: integer\|string, fixed?: integer, tileset: integer, links?: table<"N"\|"S"\|"E"\|"W",` [`rq.QuestLink`](rq.QuestLink.md) `>, go?: boolean}>` | The areas by number, 1 to 16: the exits as letters in the order N, S, E, W; the stock room, the mod's room or the fixed map asked for (all nil for the game's draw); the area's tileset; its links, each with its `at` (since 2.74.0); `go` true for an area only `rq.dungeon.go` reaches (since 2.74.0). |

## Used by

[`rq.QuestData`](rq.QuestData.md)
