# rq.TriviaEntry

`since 2.82.0`

An entry of `rq.trivia.add`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id in the mod, 1 to 64 letters, digits, `_`, `-` or `.`. The same id again changes the entry. |
| `title` | `string` | Its title in the list, 1 to 40 characters. |
| `text` | `string\|fun(ctx:` [`rq.TriviaTextCtx`](rq.TriviaTextCtx.md) `): string` | Its page's text, `$` a line break, at most 8000 bytes; or a function, run as the mod each time the page shows, that gives it. |
| `below` *(optional)* | `string` | Its lower part, drawn from 323 px down the page, under a picture's band; at most 8000 bytes. |
| `cg` *(optional)* | `integer\|string` | Its page's picture, 700 by 700: a CG number, or a picture file's path in the mod's folder (added as `rq.image.add` adds one). Default the game's plain page, CG 800. |
| `kind` *(optional)* | `"important"\|"profile"\|"information"` | The filter that shows it. Default `"information"`. |
| `sort` *(optional)* | `integer` | Its order in the list, 0 to 9999, smaller first, as the game's entries' 0 to 350. Default 400, after the game's. |

## Used by

[`rq.trivia.add`](../api/rq.trivia.md#rqtriviaadd)
