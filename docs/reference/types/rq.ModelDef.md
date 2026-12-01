# rq.ModelDef

What `rq.monster.model` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The text id, such as "mymod:big_roach". |
| `base` | `integer` | The game model to draw (`rq.Monster.model`, from `rq.monster.models`). With `file`, the game model whose attack effects, shadow and hit timing the file's model takes. |
| `scale` *(optional)* | `number` | The size, above 0 and at most 50. Default: the base's; 1 with `file`. |
| `x` *(optional)* | `number` | The offset across. Default: the base's; 0 with `file`. |
| `y` *(optional)* | `number` | The offset up. Default: the base's; 0 with `file`. |
| `z` *(optional)* | `number` | The offset in depth. Default: the base's; 0 with `file`. |
| `textures` *(optional)* | `table<string, string\|string[]\|` [`rq.TextureColors`](rq.TextureColors.md) `>` | Textures of its own: a texture's name in the base's folder (as `rq.image.textures(base)` lists it) to a PNG inside the mod's folder, a list of PNGs for a texture with frames, or colors (as `rq.image.texture` takes them). The key "*" takes colors only, for every colour texture of the model; a name given beside it wins. |
| `file` *(optional)* | `string` | A 3D model of the mod's own: a glTF 2.0 file inside the mod's folder, such as "models/slime.glb" (a `.glb`, or a `.gltf` with the files it names beside it), drawn in the place of the base's model with its own pictures and animations. Since 2.73.0. |
| `animations` *(optional)* | `string` | Animations of the mod's own for the base's model: a glTF 2.0 file inside the mod's folder, such as "models/roach-dance.glb", whose animations move the base's bones by their names; the base's meshes and pictures are drawn. Not with `file`. Since 2.73.0. |
| `motions` *(optional)* | [`rq.ModelMotions`](rq.ModelMotions.md) | With `file` or `animations`: the file's animation each moment of a fight plays, by its name in the file. A moment not given plays the animation named as the game names it; with `animations`, the base's own motion when the file has none so named. Since 2.73.0. |
| `hit` *(optional)* | `integer\|{attack?: integer, big_attack?: integer}` | Where an attack's hit lands, in percent of its animation, 0 to 100: one number for both attacks, or one each (a big attack with none takes the attack's, an attack with none the base's). Default: the base's, 60 for most game models; 0 at the game's fast fight speed, as for the game's models. Since 2.73.0. |
| `effects` *(optional)* | [`rq.ModelEffects`](rq.ModelEffects.md) | Attack effects of its own in the place of its base's: the Flash file each attack plays. An attack not named plays none, so an empty table plays none at all. Default: the base's. Since 2.76.0. |

## Used by

[`rq.monster.model`](../api/rq.monster.md#rqmonstermodel)
