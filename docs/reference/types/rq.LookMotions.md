# rq.LookMotions

The animations a mod's own look plays on a quest's map (`rq.dungeon.look`'s `motions`), each by its
name in the file, at the game's 30 frames a second.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `idle` *(optional)* | `string` | The animation while it stands, round and round. Default: the one named "idle" (in any case), else the file's only animation when it is not the touch. Without one it stands still: at the touch's first frame when it has a touch, else as the file's model stands. |
| `touch` *(optional)* | `string` | The animation it plays once when the party steps on it, before its function runs. Default: the one named "touch" (in any case). Without one the step goes on at once. |

## Used by

[`rq.LookDef`](rq.LookDef.md)
