# rq.LangInfo

`since 2.90.0`

A language, from `rq.lang.list`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `code` | `string` | The language's code; `en` for the game's English. |
| `name` | `string` | Its name in itself. |
| `mod` *(optional)* | `string` | The mod of its first pack; nil for English. |
| `mods` *(optional)* | `string[]` | Every mod with a pack of it, in load order. |
| `credits` *(optional)* | `string` | Its first pack's credits, when it has some. |
| `lines` *(optional)* | `integer` | For the language in use: the lines of the game's scenes it changed. |
| `texts` *(optional)* | `integer` | For the language in use: the places in the game's code whose text it changed. |
| `missing` *(optional)* | `integer` | For the language in use: the lines it has no text for, left in English. |
| `refused` *(optional)* | `integer` | For the language in use: its texts left out for their format codes (`%d`, `%s`), unlike the English. |
| `unused` *(optional)* | `integer` | For the language in use: its keys found nowhere in the game. |
| `named` *(optional)* | `integer` | For the language in use: its texts the game uses as names or never shows, left in English. |
| `mod_texts` *(optional)* | `integer` | For the language in use: the mods' texts it has, from its packs and the mods' own `lang/<code>.json`. Since 2.91.0. |
| `mod_lines` *(optional)* | `integer` | For the language in use: the lines of mods' scene files it has. Since 2.91.0. |

## Used by

[`rq.lang.list`](../api/rq.lang.md#rqlanglist)
