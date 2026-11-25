# rq.FigureMotions

The animations the party's figure plays on a quest's map (`rq.FigureDef`'s `motions`), each by its
name in the file, round and round at the game's 30 frames a second.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `idle` *(optional)* | `string` | The animation while it stands. Default: the one named "taiki", or ending in "_taiki", as the game's figure's (`shujinkou_taiki`). Needed. |
| `walk` *(optional)* | `string` | The animation while it walks from cell to cell. Default: the one named "aruki", or ending in "_aruki". Needed. |

## Used by

[`rq.FigureDef`](rq.FigureDef.md)
