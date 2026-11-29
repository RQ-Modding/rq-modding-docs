# rq.SkinFloor

A floor tile of a skin, in `rq.SkinInfo`'s `floors`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Its name, as a layout's `tiles` gives it, such as "carpet". |
| `pattern` | `"one"\|"patches"\|"checker"\|"mix"\|"stairs"\|"large"\|"mix-large"` | How it lies: `"one"`, one picture on each cell; `"patches"`, a patch with a border round the cells of its character side by side (the Castle's carpet); `"checker"`, two pictures by turns as a chessboard's (Malgrid's plates); `"mix"`, one of several pictures a cell, a cell always the same (the Building's tiles); `"stairs"`, the game's stairs, a piece of two cells by two on a ramp of the layout's `levels` (the Castle's stairs); `"large"`, a picture of two squares by two over each two cells by two (the Cave's earth, the forests' earth); `"mix-large"`, several pictures mixed a cell at a time with a large picture over two cells by two here and there (the Cave's ground, the Water Cave's sand, the Snow's snow, the forests' grass with its clearings). |

## Used by

[`rq.SkinInfo`](rq.SkinInfo.md)
