# rq.CharaDef

A character template for `rq.chara.define`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The text id, such as "mymod:alice", under 64 bytes. |
| `no` *(optional)* | `integer` | The character number, 1000 to 9999, picked by the mod. Default: 1000 + an FNV-1a hash of `id` modulo 9000. A number of its own keeps a large project's characters off each other's and other mods' numbers. Since 2.71.0. |
| `lines` *(optional)* | `string[]\|` [`rq.CharaLines`](rq.CharaLines.md) | The character's lines. As a list, up to 5, each said at a moment of a fight: 1 on the character's own turn, 2 on another's turn, 3 with a basic attack, 4 with a special attack, 5 with support; `$` is a line break; written when the character is made (since 2.70.1 up to 5: the docs said 6, and a sixth wrote past the game's list and closed the game). Since 2.80.0 also pools by kind, drawn each time the game asks for a line, after a fight and on the map too: see `rq.CharaLines`. |
| `events` *(optional)* | `(fun(s:` [`rq.scene`](../api/rq.scene.md) `, iic: integer)\|` [`rq.SceneFile`](rq.SceneFile.md) `\|string\|` [`rq.CharaEvent`](rq.CharaEvent.md) `)[]` | Scenes the character plays on a quest's map, each once per save, as `rq.chara.events` gives them. Since 2.80.0. |
| `on_create` *(optional)* | `fun(iic: integer)` | Runs when this character is created. |

## Used by

[`rq.chara.define`](../api/rq.chara.md#rqcharadefine)
