# rq.QuestLink

A link on an exit of a mod's quest's area (`rq.QuestArea.links`). Since 2.74.0.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `area` *(optional)* | `integer` | The area the exit leads to, 1 to 16, one of the map's (of `floor`'s, on a map of floors). Needed, but with `floor`, where nil is that floor's start. |
| `at` *(optional)* | `"start"\|"N"\|"S"\|"E"\|"W"` | Where the party arrives: by one of that area's exits (on the cell beside it, facing in, as through the game's exits) or on its start. Default: the exit opposite the one taken (an `E` link arrives by `"W"`). A link back names this floor (`floor`) when the two are on different floors. |
| `floor` *(optional)* | `integer` | On a map of floors (`rq.QuestMap.floors`), the floor of the area, 1 to 16. Default: the link's own floor. |

## Used by

[`rq.QuestArea`](rq.QuestArea.md), [`rq.QuestMapShape`](rq.QuestMapShape.md)
