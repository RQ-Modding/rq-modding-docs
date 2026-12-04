# rq.ModelInfo

A model in the game's model table, as `rq.monster.models` lists it.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `model` | `integer` | The model number, as `rq.Monster.model` holds it: 100000 + its place in the table. |
| `name` | `string` | The model's name in the table. |
| `poly` | `string` | The 3D file it draws. |
| `scale` | `number` | Its size. |
| `x` | `number` | Its offset across. |
| `y` | `number` | Its offset up. |
| `z` | `number` | Its offset in depth. |
| `motions` | `integer` | How many motions it has. |
| `id` *(optional)* | `string` | The text id, for a model a mod made (`rq.monster.model`). |
| `textures` *(optional)* | `table<string, string\|string[]\|` [`rq.TextureColors`](rq.TextureColors.md) `>` | For a mod's model with textures of its own: a copy of the `textures` it was given. `poly` stays the folder it draws. |
| `file` *(optional)* | `string` | For a mod's model of its own file: the file, as `rq.monster.model` was given it. `poly` is then the file's name without its folder and extension. Since 2.73.0. |
| `animations` *(optional)* | `string` | For a mod's model given an animations file: the file, as `rq.monster.model` was given it. `poly` stays the base's folder. Since 2.73.0. |
| `hit` *(optional)* | `integer\|{attack?: integer, big_attack?: integer}` | For a mod's model given a `hit`: a copy of it. Since 2.73.0. |
| `figure` *(optional)* | `boolean` | True for the party's figure of a mod's own (`rq.dungeon.figure`, `rq.chara.figure`), whose motions 0 and 1 are its idle and walk. Since 2.73.0. |
| `figure_model` *(optional)* | `integer\|string` | For a figure from a model (`rq.FigureDef.model`): that model, its number or its id. `poly` is its folder. Since 2.80.0. |
| `effects` *(optional)* | [`rq.ModelEffects`](rq.ModelEffects.md) | The attack effects a fight plays for the model: a game model's row of the game's effect table (none listed for a game model with no row, which plays none), a mod's model's own `effects` (none listed for one that plays its base's). Since 2.76.0. |

## Used by

[`rq.monster.models`](../api/rq.monster.md#rqmonstermodels)
