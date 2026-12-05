# rq.CgModeEntry

`since 2.82.0`

An entry of `rq.cgmode.add`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id in the mod, 1 to 64 letters, digits, `_`, `-` or `.`. The same id again changes the entry. |
| `cg` | `integer\|string` | Its picture: a CG number, or a picture file's path in the mod's folder (added as `rq.image.add` adds one, its number the one a scene shows to unlock it; see `rq.cgmode.entries`). |
| `extra` *(optional)* | `(integer\|string)[]` | Up to 16 more pictures shown after it, each a CG number or a path, as `cg`. |
| `thumb` *(optional)* | `integer\|string` | Its thumbnail, 192 by 144: a CG number, or a path (fitted to cover it). Default: its picture, shrunk. |
| `scene` *(optional)* | `(fun(s:` [`rq.scene`](../api/rq.scene.md) `, ctx:` [`rq.CgModeReplayCtx`](rq.CgModeReplayCtx.md) `))\|` [`rq.SceneFile`](rq.SceneFile.md) `\|string` | The recollection its REPLAY plays: a function, a scene file or its path. Without one the entry has no REPLAY. |
| `at` *(optional)* | `integer` | The number it asks for in CG mode, 1 to 300. A number among the game's (1 to 219, unless in a game of a mod's own) or past 300 is refused by the list: the entry takes the next free number, logged. Default: the next free number, in the order the entries were made. |

## Used by

[`rq.cgmode.add`](../api/rq.cgmode.md#rqcgmodeadd)
