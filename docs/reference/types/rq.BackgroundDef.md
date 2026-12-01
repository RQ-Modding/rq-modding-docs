# rq.BackgroundDef

What `rq.battle.background` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The background's id, 1 to 64 bytes, such as "mymod:arena": the `background` of `rq.battle.start` and of a quest map, floor or area. |
| `file` | `string` | A 3D background of the mod's own: a glTF 2.0 file inside the mod's folder, such as "backgrounds/arena.glb" (a `.glb`, or a `.gltf` with the files it names beside it), as `rq.monster.model`'s `file` takes it. |

## Used by

[`rq.battle.background`](../api/rq.battle.md#rqbattlebackground)
