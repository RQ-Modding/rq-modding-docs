# rq.TownDef

`since 2.81.0`

What `rq.town.define` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The town's id, such as "mymod:harbour", 1 to 64 bytes. |
| `places` | [`rq.TownPlace`](rq.TownPlace.md) `[]` | Its places, 1 to 6, as tabs from the left in this order. Up to four tabs are as wide as the game's; five or six share the width. F1 to F4 pick the first four. |
| `name` *(optional)* | `string` | Its name, 1 to 40 characters, for the mod's own use (a travel map, `rq.town.towns`). Default: its id. |
| `background` *(optional)* | `integer` | A CG (a game's, or a mod's picture from `rq.image.add`) drawn over the hub's top, 1024 by 588: grown or shrunk to cover it, its middle kept. Default: the hub's own picture, darkened as the game's other screens lay it. |
| `music` *(optional)* | `integer\|string` | Its music: a game track (`rq.ids.music`), or a sound file in the mod's folder, played wherever the game plays the town's music. It plays over the game's track and over `rq.music.on_play`'s callbacks, which still see the game's track. A track the game has not is logged when it should play. Default: the game's. |

## Used by

[`rq.town.define`](../api/rq.town.md#rqtowndefine)
