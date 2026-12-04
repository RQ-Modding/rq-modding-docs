# rq.GameText

`since 2.79.0`

One of the game's texts `rq.game.texts` found.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `kind` | `"line"\|"text"` | `"line"`: a line of the game's scenes, always shown. `"text"`: a text of the game's code, which the code may show or use as a name. |
| `text` | `string` | The whole text, as the game holds it now (a `$` is a line break in many of the game's texts). |
| `where` | `string` | The game's function that holds it, such as `NET_GetInfoText` (for a line, the first function that shows it). |
| `shown` | `boolean` | Whether `rq.game.replace_text` changes it: a line always; a text of the code where RQ MOD sees the code show it and never use it as a name. |
| `why` *(optional)* | `string` | For a text not shown, why: the code never shows it as far as RQ MOD follows it (a log line, a text only written into a file), or it is a name (a file, a picture, a key, a function's) and which call takes it. |

## Used by

[`rq.game.texts`](../api/rq.game.md#rqgametexts)
