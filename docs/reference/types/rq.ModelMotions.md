# rq.ModelMotions

The animations a model of a mod's own file plays in a fight (`rq.monster.model`'s `motions`), each
by its name in the file. Each plays from its first frame to its last at the game's 30 frames a
second: the idle round and round, the others once. With `animations`, none is needed: a moment
with no animation plays the base's own motion.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `idle` *(optional)* | `string` | The animation while it stands. Default: the one named "taiki", or ending in "_taiki". Needed. |
| `attack` *(optional)* | `string` | Its attack. Default: "kougeki", or ending in "_kougeki". Needed. |
| `big_attack` *(optional)* | `string` | Its big attack. Default: "daikougeki", or ending in "_daikougeki". Without one the attack plays, as for the game's monsters. |
| `damage` *(optional)* | `string` | When it is hit. Default: "damage", or ending in "_damage". Needed. |
| `walk` *(optional)* | `string` | The walk a figure made from this model plays on a quest's map (`rq.FigureDef`'s `model`), round and round; no fight plays it. Default: "aruki", or ending in "_aruki". Without one the figure walks with its idle. Since 2.89.0. |

## Used by

[`rq.ModelDef`](rq.ModelDef.md)
