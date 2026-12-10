# rq.LangPack

`since 2.90.0`

A language pack, for `rq.lang.pack`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `code` | `string` | The language's code: letters, digits and `-`, 2 to 35 characters, starting with a letter, such as `pt-BR`, `es` or `fr`. Not `en`, the game's own English: a pack of fixes to the English takes a code of its own, such as `en-US`. |
| `name` | `string` | The language's name in itself, 1 to 40 characters, as Config and the title show it: `Português (Brasil)`. |
| `folder` | `string` | The folder of its JSON files, inside the mod's folder, such as `lang`. |
| `credits` *(optional)* | `string` | Who made it, up to 200 characters, shown in Config with the language. |

## Used by

[`rq.lang.pack`](../api/rq.lang.md#rqlangpack)
