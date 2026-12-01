# rq.BackgroundLight

The fight's sun on a mod's background (`rq.BackgroundDef`'s `light`). Rance Quest draws its 3D
unlit, whatever light the game sets, and its own fights stay so. A fight on a background with a
`light` or an `ambient` is lit: a side facing the sun takes its colour, a side turned away the
ambient, and a side between them a blend (half-Lambert). It lights the monsters and the
background's meshes with a lit material (Blender's Principled BSDF); an unlit material (glTF's
`KHR_materials_unlit`, as each of the game's backgrounds has, its light baked into its pictures)
takes none of it.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `dir` *(optional)* | `number[]` | The way the light shines, `{ x, y, z }`, each -100 to 100, not all 0: x to the view's right, y up, z away from the camera. Default: the game's `{ -0.7, -1.3, 0.8 }`, down, to the left and away. |
| `color` *(optional)* | `number[]` | Its colour, `{ r, g, b }`, each 0 to 4. Default: the game's `{ 1, 1, 1 }`. |

## Used by

[`rq.BackgroundDef`](rq.BackgroundDef.md)
