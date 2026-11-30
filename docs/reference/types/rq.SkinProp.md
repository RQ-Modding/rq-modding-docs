# rq.SkinProp

A prop of a skin, in `rq.SkinInfo`'s `props`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Its name, a layout prop's `kind`, such as "torch". |
| `type` | `"mesh"\|"standing"\|"tile"` | `"mesh"`: one of the game's meshes (a torch with its flame and glow, a door), copied from the skin's stock room and standing against its wall, which the prop's `shift` moves it along; `"standing"` (since 2.75.0, as the rest): one of the game's meshes standing free on the floor (the natural skins' rock, the Water Cave's weed and grass, the Snow's tree), in its cell's middle with no `face` or `shift`; `"tile"`: a tile of the skin's wall picture in the place of the plain wall's (the Building's doors, shutters and graffiti), on its cell's face, or on it and the next one. |
| `width` | `number` | Its width along the wall, in metres: a mesh's own (the Castle's door 8.1, for a corridor two cells wide), 4 a face for a tile; a standing one's across, at its largest (the rock 2.1, the Snow's tree 7.8). |
| `faces` | `integer` | The faces a tile prop covers: 1, or 2 (its cell's and the next one, east on a north or south face, north on an east or west face). 1 for a mesh, 0 for a standing one. |
| `light` | `boolean` | Whether it lights the floor round it, in the room's light map (the Castle's torch). |
| `scattered` | `boolean` | Whether the skin scatters it over a layout's floor or top, unless the layout's `scatter` is false (the natural skins' rocks, weeds, grass and trees; the Snow's trees in the rock behind its walls; the forests' trees on the top). |
| `top` | `boolean` | Whether a standing prop stands on the top: a layout places it in a solid cell of the room's square, where it stands on the top (the forests' trees, the Field's fences, cows, house and silo, the Waterside's daffodils and trees); false for one on the floor and for a mesh or a tile. In the forests and the Waterside a standing prop whose `top` is false stands on the top too when a layout places it in a solid cell of the square; the Mountain's stand in floor cells. |

## Used by

[`rq.SkinInfo`](rq.SkinInfo.md)
