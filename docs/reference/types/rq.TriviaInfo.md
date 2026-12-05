# rq.TriviaInfo

`since 2.82.0`

An entry from `rq.trivia.entries`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `mod` | `string` | The mod that made it. |
| `id` | `string` | Its id in the mod. |
| `no` *(optional)* | `integer` | Its number now, 94 to 1000; nil when the 907 numbers are taken. |
| `title` | `string` | Its title. |
| `kind` | `"important"\|"profile"\|"information"` | Its filter. |
| `sort` | `integer` | Its order. |
| `cg` | `integer` | Its picture's CG number. |
| `unlocked` | `boolean` | It is unlocked in the loaded game. |
| `read` | `boolean` | Its page has shown. |

## Used by

[`rq.trivia.entries`](../api/rq.trivia.md#rqtriviaentries)
