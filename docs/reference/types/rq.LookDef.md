# rq.LookDef

What `rq.dungeon.look` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The look's id, 1 to 64 bytes, such as "mymod:crystal": the `look` of `rq.dungeon.place`'s custom objects and of a quest map's. Not a name of the game's looks. |
| `file` | `string` | A 3D model of the mod's own: a glTF 2.0 file inside the mod's folder, such as "models/crystal.glb" (a `.glb`, or a `.gltf` with the files it names beside it), as `rq.monster.model`'s `file` takes it. |
| `like` *(optional)* | `string` | The game's look whose rules it keeps: whether the party may walk onto its cell, and how near a step touches it (one of `rq.dungeon.looks()`' game names, not "hidden"). Default: "event". |
| `motions` *(optional)* | [`rq.LookMotions`](rq.LookMotions.md) | The file's animations it plays, by their names in the file. |
| `scale` *(optional)* | `number` | Its size: the file's times this, above 0 and at most 50. Default: 1. |

## Used by

[`rq.dungeon.look`](../api/rq.dungeon.md#rqdungeonlook)
