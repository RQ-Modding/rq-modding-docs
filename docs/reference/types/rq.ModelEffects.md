# rq.ModelEffects

`since 2.76.0`

A model's own attack effects (`rq.monster.model`'s `effects`): for each attack, the Flash file the
game plays as the monster starts it, by its name in the game's folder of monsters' effects,
`Data/Flash/Monster/<name>.swf`. It is one of the game's 96 (Rance Browser's Flash tab lists them
under Monster, and its 3D tab names a game model's), or a file of the mod's own added under that
name with `rq.image.add_flash` before the call.

A name alone plays at the monster, as 89 of the game's do: a stage of 400 by 400 placed by its top
left over the monster's place. `{ name, screen = true }` plays over the screen from its top left,
as the dragons' big attacks do: a stage of 1024 by 400. A file of another size is drawn off the
game's place, and `logs\rqmod.log` says so at the call (`rqmod-aff build --size 400x400` puts
smaller frames in the middle of the stage).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `attack` *(optional)* | `string\|{[1]: string, screen?: boolean}` | The attack's effect: a name, or `{ name, screen = true }` to play it over the screen. |
| `big_attack` *(optional)* | `string\|{[1]: string, screen?: boolean}` | The big attack's effect, the same way. A model with no big attack's animation plays its attack's motion for it, with this effect. |

## Used by

[`rq.ModelDef`](rq.ModelDef.md), [`rq.ModelInfo`](rq.ModelInfo.md)
