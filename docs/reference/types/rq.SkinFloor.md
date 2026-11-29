# rq.SkinFloor

A floor tile of a skin, in `rq.SkinInfo`'s `floors`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Its name, as a layout's `tiles` gives it, such as "carpet". |
| `pattern` | `"one"\|"patches"\|"checker"\|"mix"` | How it lies: `"one"`, one picture on each cell; `"patches"`, a patch with a border round the cells of its character side by side (the Castle's carpet); `"checker"`, two pictures by turns as a chessboard's (Malgrid's plates); `"mix"`, one of several pictures a cell, a cell always the same (the Building's tiles). |

## Used by

[`rq.SkinInfo`](rq.SkinInfo.md)
