# rq.RoomDef

What `rq.dungeon.room` takes. The start, the exits, the spots and the wide spots are the file's
empties unless the call gives them.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The room's id, 1 to 64 bytes, such as "mymod:crypt": the `room` of a quest map's area (`rq.QuestArea`). |
| `file` | `string` | A 3D model of the mod's own with a walk mesh: a glTF 2.0 file inside the mod's folder, such as "rooms/crypt.glb" (a `.glb`, or a `.gltf` with the files it names beside it), read as `rq.monster.model`'s `file` is. Its walk mesh, the floor the party walks on and never drawn, is the mesh named `walk` (its object's or its mesh's name, in any case, with or without Blender's ".001"), one named `collision`, or one whose object has the custom property `rq_walk_mesh` set to 1, as Rance Browser's export of a game room has it; several such meshes are joined into one. Its empties (Blender's Add > Empty) named so are its markers, each on the cell under it: `start`, or `start.N`, `start.E`, `start.S` or `start.W` for the way the party faces; `exit.N`, `exit.S`, `exit.E` and `exit.W`; and the spots and wide spots, empties whose names begin with `spot` and `wide`, in the order of their names. The other meshes are the room as it is drawn, with no outline unless their object's custom property `rq_edge` gives one, as in the game's rooms; its animations are left out. |
| `start` *(optional)* | [`rq.RoomStart`](rq.RoomStart.md) | The cell the party starts on when it enters the area other than through an exit: the quest's first area. Default: the file's empty `start`. |
| `exits` *(optional)* | `table<"N"\|"S"\|"E"\|"W",` [`rq.RoomCell`](rq.RoomCell.md) `\|false>` | The exits' cells by side, where the game places the warp of each exit an area on the room has, each side in the place of the file's empty for it (false: no exit on that side). The party coming in through an exit starts on the cell beside its warp toward the room's middle (south of the N warp, north of the S, west of the E, east of the W), so that cell must be floor too. An area on the room may have only these exits. Default: the file's empties. |
| `spots` *(optional)* | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The spots, up to 25, in the place of the file's: the cells the game places an area's counted objects on (its enemies, chests, traps and achievements) and its objects of `spot = "any"`, in an order it draws at each first entry. Default: the file's empties. |
| `wide` *(optional)* | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The wide spots, up to 5, in the place of the file's: cells in an open part of the room, for the objects of `spot = "wide"` (a boss, a treasure). Default: the file's empties. |

## Used by

[`rq.dungeon.room`](../api/rq.dungeon.md#rqdungeonroom)
