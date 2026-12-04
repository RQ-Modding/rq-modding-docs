# rq.TownInfo

`since 2.81.0`

A town, from `rq.town.towns`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The town's id. |
| `mod` | `string` | The mod that defined it. |
| `name` | `string` | Its name. |
| `background` *(optional)* | `integer` | Its picture's CG. |
| `music` *(optional)* | `integer\|string` | Its music, as given. |
| `places` | [`rq.TownPlaceInfo`](rq.TownPlaceInfo.md) `[]` | Its places, in order. |

## Used by

[`rq.town.towns`](../api/rq.town.md#rqtowntowns)
