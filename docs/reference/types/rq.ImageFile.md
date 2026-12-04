# rq.ImageFile

`since 2.72.0`

A picture file at a scale, where a character's `face` and `portrait` or an item's `icon` take a
path: `{ path = "faces/alice@2x.png", scale = 2 }` is a file at twice the picture's size (see
`rq.image`). The same path and scale give the same CG number.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `path` | `string` | A still picture inside the mod's folder (with `scale = 2`; a moving picture takes scale 1). |
| `scale` *(optional)* | `1\|2` | 2: the file is twice the picture's size. Default 1. |

## Used by

[`rq.CharaFields`](rq.CharaFields.md), [`rq.ClassDef`](rq.ClassDef.md), [`rq.ItemDef`](rq.ItemDef.md)
