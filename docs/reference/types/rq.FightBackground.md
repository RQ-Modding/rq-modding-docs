# rq.FightBackground

One of the game's fight backgrounds, or a mod's (`rq.battle.background`).

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `no` | `integer` | Its number, for `rq.battle.start`'s `background`. |
| `name` | `string` | Its name, the folder of its 3D background (`bgA_00_douk`); a mod's is "*g" and its number, a backslash and its file's name without the extension. |
| `id` *(optional)* | `string` | A mod's background's id; nil for the game's. Since 2.76.0. |
| `mod` *(optional)* | `string` | The mod that made it. Since 2.76.0. |
| `file` *(optional)* | `string` | Its file, from that mod's folder. Since 2.76.0. |
| `triangles` *(optional)* | `integer` | Its file's triangles. Since 2.76.0. |
| `replace` *(optional)* | `integer` | The game's background a mod's is drawn in the place of (`rq.BackgroundDef`'s `replace`). Since 2.76.0. |
| `replaced_by` *(optional)* | `string` | On a game's background: the id of the mod's background drawn in its place; its `name` is then the mod's. Since 2.76.0. |

## Used by

[`rq.battle.backgrounds`](../api/rq.battle.md#rqbattlebackgrounds)
