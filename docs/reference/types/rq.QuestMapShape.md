# rq.QuestMapShape

The shape of a mod's quest's map, in `rq.QuestData.map`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `start` | `integer` | The area the party enters first (on a map of floors, the first floor's). |
| `tileset` *(optional)* | `integer` | The map's tileset (`rq.ids.map_kind`); nil when each area gives its own. |
| `areas` | `table<integer, {exits: string, room?: integer\|string, fixed?: integer, tileset: integer, links?: table<"N"\|"S"\|"E"\|"W",` [`rq.QuestLink`](rq.QuestLink.md) `>, go?: boolean}>` | The areas by number, 1 to 16 (on a map of floors, the first floor's): the exits as letters in the order N, S, E, W; the stock room, the mod's room or the fixed map asked for (all nil for the game's draw); the area's tileset; its links, each with its `area` and `at` (and its `floor` when it gives one, since 2.74.0); `go` true for an area only `rq.dungeon.go` reaches (since 2.74.0). |
| `floors` *(optional)* | `{name?: string, start: integer, areas: table}[]` | A map of floors' floors, in order (`rq.QuestMap.floors`): each one's name, start and areas, as `areas` gives them. nil for a map of areas. Since 2.74.0. |

## Used by

[`rq.QuestData`](rq.QuestData.md)
