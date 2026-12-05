# rq.CgModeInfo

`since 2.82.0`

An entry from `rq.cgmode.entries`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `mod` | `string` | The mod that made it. |
| `id` | `string` | Its id in the mod. |
| `no` *(optional)* | `integer` | Its number in CG mode now (220 to 300, or from 1 in a game of a mod's own); nil when the 300 are taken. |
| `cg` | `integer` | Its picture's CG number. |
| `extra` | `integer[]` | Its extra pictures' CG numbers. |
| `thumb` | `integer` | Its thumbnail's CG number. |
| `scene` | `boolean` | It has a recollection. |
| `unlocked` | `boolean` | The player unlocked it. |
| `seen` | `boolean` | The player saw it in CG mode. |
| `views` | `integer` | How many times the player viewed its pictures or played its recollection in CG mode. |

## Used by

[`rq.cgmode.entries`](../api/rq.cgmode.md#rqcgmodeentries)
