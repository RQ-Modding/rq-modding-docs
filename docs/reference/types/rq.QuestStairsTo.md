# rq.QuestStairsTo

Where stairs lead (`rq.QuestObject.to`, `rq.MapObject.to`). Since 2.74.0.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `area` *(optional)* | `integer` | The area, 1 to 16, one of the map's (of `floor`'s, on a map of floors). Needed, but with `floor`, where nil is that floor's start. |
| `at` *(optional)* | `rq.QuestArrival` | Where the party arrives there. Default "start". |
| `floor` *(optional)* | `integer` | On a map of floors (`rq.QuestMap.floors`), the floor of the area, 1 to 16. Default: the stairs' own floor. |

## Used by

[`rq.MapObject`](rq.MapObject.md), [`rq.QuestObject`](rq.QuestObject.md)
