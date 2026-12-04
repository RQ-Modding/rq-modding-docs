# rq.CharaEvent

`since 2.80.0`

A character's event on a quest's map, in `rq.chara.events` and `rq.CharaDef.events`.

An entry of the list is a scene, or this table, which names it and says when it may play. A scene
is a function `fn(s, iic)` as `rq.scene.play` takes it (`iic` the character's roster slot), a
scene file from `rq.scene.file`, or a scene file's path in the mod's folder.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `scene` | `fun(s:` [`rq.scene`](../api/rq.scene.md) `, iic: integer)\|` [`rq.SceneFile`](rq.SceneFile.md) `\|string` | The scene: a function, a scene file, or its path. |
| `id` *(optional)* | `string` | What its seen flag is kept by in the save, 1 to 64 bytes. Default: a file's path, else its place in the list ("#2"); give one so the flag holds when the list changes. |
| `when` *(optional)* | `fun(iic: integer): boolean\|nil` | Whether it may play now, asked when the game picks the character, with its roster slot: a false or nil answer, or an error (logged), passes it by until the next time. Default: always. |

## Used by

[`rq.CharaDef`](rq.CharaDef.md), [`rq.chara.events`](../api/rq.chara.md#rqcharaevents)
