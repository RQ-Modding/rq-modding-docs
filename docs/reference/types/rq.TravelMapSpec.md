# rq.TravelMapSpec

`since 2.81.0`

What `rq.uikit.travel_map` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `places` *(optional)* | `string[]` | The places to show, by their ids (`rq.world.place`), up to 32. Default: every place the mods made. |
| `picture` *(optional)* | `integer` | The map's CG, drawn at 0,0; `rq.image.add` gives one for a file in the mod. Default 5530, the game's world map. |
| `title` *(optional)* | `string` | A title at the top, in the game's font. |
| `current` *(optional)* | `string` | A place's id drawn as where the party is: its name in gold and its tag's light playing. |
| `on_pick` *(optional)* | `fun(place:` [`rq.PlaceInfo`](rq.PlaceInfo.md) `, map:` [`rq.TravelMap`](rq.TravelMap.md) `)` | Called when a place is clicked, or picked with the keys. The map stays open unless it calls `map.close()`. An error is logged. |
| `on_close` *(optional)* | `fun(map:` [`rq.TravelMap`](rq.TravelMap.md) `)` | Called once when the map closes, whatever closed it. An error is logged. |

## Used by

[`rq.uikit.travel_map`](../api/rq.uikit.md#rquikittravel_map)
