# rq.BackgroundDef

What `rq.battle.background` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The background's id, 1 to 64 bytes, such as "mymod:arena": the `background` of `rq.battle.start` and of a quest map, floor or area. |
| `file` | `string` | A 3D background of the mod's own: a glTF 2.0 file inside the mod's folder, such as "backgrounds/arena.glb" (a `.glb`, or a `.gltf` with the files it names beside it), as `rq.monster.model`'s `file` takes it. |
| `light` *(optional)* | [`rq.BackgroundLight`](rq.BackgroundLight.md) | The sun that lights a fight on it. Default: the game's, `{ dir = { -0.7, -1.3, 0.8 }, color = { 1, 1, 1 } }`, drawn only when `light` or `ambient` is given. |
| `ambient` *(optional)* | `number[]` | The light on a side turned away from the sun, `{ r, g, b }`, each 0 to 4. Default: the game's `{ 0.4, 0.4, 0.4 }`, drawn only when `light` or `ambient` is given. |
| `fog` *(optional)* | [`rq.BackgroundFog`](rq.BackgroundFog.md) `\|false` | Fog over the fight's 3D, from the camera out. Default and `false`: none, as the game's fights have none. |
| `color` *(optional)* | [`rq.BackgroundColor`](rq.BackgroundColor.md) | A colour laid over the fight's 3D view, as the game lays one over its castle and its night forest. Default: none. |
| `replace` *(optional)* | `integer` | One of the game's fight backgrounds (its number in `rq.battle.backgrounds()`, not 102, the girls' room's) that this one is drawn in the place of, in every fight on it: the game's map kinds and quests that fight there fight here. Default: none. |

## Used by

[`rq.battle.background`](../api/rq.battle.md#rqbattlebackground)
