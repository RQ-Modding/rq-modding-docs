# rq.SkinInfo

A skin RQ MOD builds a layout of cells in (`rq.RoomDef`'s `layout`), in `rq.dungeon.skins()`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Its name, a layout's `skin`, such as "castle". |
| `tileset` | `integer` | The game's tileset (map kind) whose pictures and props it takes, as `rq.ids.map_kind` names them. |
| `folder` | `string` | The game's stock room it reads them from, a folder of the game's archive, such as `Data\PolyData\Map\mapE_news01`. |
| `picture` | `string` | Its tiles' picture in that folder, such as "mapE_base.png": the texture `rq.image.texture` recolours for every room of the skin. |
| `model` | `string` | That stock room's model in the folder (its `.POL`), whose meshes its mesh props copy. |
| `installed` | `boolean` | Whether the player's copy of the game has the picture and, for a skin with mesh props, the model. A layout in a skin not installed is built all the same, its props left out (a note in the log) and its picture missing. |
| `rough` | `boolean` | Whether it is a natural skin: its walls rough, its floor all at 0 m (the Cave's, the Water Cave's, the Snow's, the forests', the Waterside's, the Mountain's). |
| `water` | `boolean` | Whether its rooms have the game's water over them (the Water Cave's, the Waterside's): two sheets over the floor (5 m in the Water Cave, 1.4 and 1.5 m in the Waterside), drifting, over the floor and the walls round it. |
| `sky` | `boolean` | Whether its rooms have the game's sky round them, under the room, as its stock rooms do (the Snow's, the forests', the Waterside's, the Mountain's). |
| `drop` | `boolean` | Whether its solid cells drop away (the Mountain's): those whose region (cells side by side) reaches the room's square's edge are open air past a cliff from the floor's edge down, with a mist under it, and those the floor closes in rise as rock. |
| `stream` | `boolean` | Whether its floor goes on past the exits (the Waterside's): from each exit through the solid cells to the room's square's edge, drawn and lit as the floor, under the water, but not walked, so no marker and no prop of the top stands there. |
| `floors` | [`rq.SkinFloor`](rq.SkinFloor.md) `[]` | Its floor tiles, the first the layout's `.`. |
| `props` | [`rq.SkinProp`](rq.SkinProp.md) `[]` | Its props. |

## Used by

[`rq.dungeon.skins`](../api/rq.dungeon.md#rqdungeonskins)
