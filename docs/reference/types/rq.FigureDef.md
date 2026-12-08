# rq.FigureDef

What `rq.dungeon.figure` and `rq.chara.figure` take: a file of the mod's own or a model, one of the
two.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The figure's id, such as "mymod:hero". Not the id of a monster's model (`rq.monster.model`). |
| `file` *(optional)* | `string` | A 3D model of the mod's own: a glTF 2.0 file inside the mod's folder, such as "models/hero.glb" (a `.glb`, or a `.gltf` with the files it names beside it), as `rq.monster.model`'s `file` takes it. |
| `model` *(optional)* | `integer\|string` | A model of the game's model table in the place of a file: a game model's number (`rq.monster.models`), such as the figures 100215 and 100216 that some story quests show or a monster's, or the id of a monster's model a mod made (`rq.monster.model`), with its textures, its file or its animations. It plays its own idle and walk, its idle as its walk when it has none (a monster has none, unless a mod's model gives one with `rq.ModelMotions`' `walk`, 2.89.0). Since 2.80.0. |
| `motions` *(optional)* | [`rq.FigureMotions`](rq.FigureMotions.md) | The file's animations it plays, by their names in the file. Not with `model`. |
| `scale` *(optional)* | `number` | Its size: the file's or the model's times this, above 0 and at most 50. Default: for a file 2, the game's figure's, so a model as tall as Rance's figure in Blender (1.78 m, as Rance Browser exports it) stands as tall as Rance; for a model its own size in the table (a monster's, made for a fight, may look small on the map). |

## Used by

[`rq.chara.figure`](../api/rq.chara.md#rqcharafigure), [`rq.dungeon.figure`](../api/rq.dungeon.md#rqdungeonfigure)
