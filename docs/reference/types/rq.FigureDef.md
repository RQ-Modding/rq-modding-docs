# rq.FigureDef

What `rq.dungeon.figure` and `rq.chara.figure` take.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The figure's id, such as "mymod:hero". Not the id of a monster's model (`rq.monster.model`). |
| `file` | `string` | A 3D model of the mod's own: a glTF 2.0 file inside the mod's folder, such as "models/hero.glb" (a `.glb`, or a `.gltf` with the files it names beside it), as `rq.monster.model`'s `file` takes it. |
| `motions` *(optional)* | [`rq.FigureMotions`](rq.FigureMotions.md) | The file's animations it plays, by their names in the file. |
| `scale` *(optional)* | `number` | Its size: the file's times this, above 0 and at most 50. Default: 2, the game's figure's, so a model as tall as Rance's figure in Blender (1.78 m, as Rance Browser exports it) stands as tall as Rance. |

## Used by

[`rq.chara.figure`](../api/rq.chara.md#rqcharafigure), [`rq.dungeon.figure`](../api/rq.dungeon.md#rqdungeonfigure)
