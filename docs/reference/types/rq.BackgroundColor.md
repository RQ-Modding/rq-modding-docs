# rq.BackgroundColor

The colour a mod's background lays over the fight's 3D view (`rq.BackgroundDef`'s `color`), as the
game's table of fight backgrounds gives one: a sprite of one colour over the view, under the
fight's 2D.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `[1]` | `integer` | Red, 0 to 255. |
| `[2]` | `integer` | Green, 0 to 255. |
| `[3]` | `integer` | Blue, 0 to 255. |
| `mode` *(optional)* | `"multiply"\|"add"\|"normal"` | How it is laid: `"multiply"` darkens and tints (the game's castle `{ 180, 200, 230 }`), `"add"` lightens (its underwater `{ 0, 20, 35 }`), `"normal"` covers the view at `alpha`. Default: `"multiply"`. |
| `alpha` *(optional)* | `integer` | With `"normal"` alone, and needed there: how much it covers, 0 to 255. |

## Used by

[`rq.BackgroundDef`](rq.BackgroundDef.md)
