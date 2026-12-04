# rq.TownPlaceInfo

`since 2.81.0`

A place of a town, from `rq.town.towns`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The place's id in its town. |
| `label` | `string` | The tab's text. |
| `kind` | `"go"\|"shop"\|"page"\|"click"` | What it does: one of the game's screens, a shop, a page, or a function. |
| `go` *(optional)* | `string` | The game's screen, for a `"go"` place. |

## Used by

[`rq.TownInfo`](rq.TownInfo.md)
