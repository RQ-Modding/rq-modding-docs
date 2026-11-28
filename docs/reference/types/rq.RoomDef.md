# rq.RoomDef

What `rq.dungeon.room` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The room's id, 1 to 64 bytes, such as "mymod:crypt": the `room` of a quest map's area (`rq.QuestArea`). |
| `file` | `string` | A 3D model of the mod's own with a walk mesh: a glTF 2.0 file inside the mod's folder, such as "rooms/crypt.glb" (a `.glb`, or a `.gltf` with the files it names beside it), read as `rq.monster.model`'s `file` is. Its walk mesh is the mesh whose object has the custom property `rq_walk_mesh` set to 1, as Rance Browser's export of a game room has it: the floor the party walks on, never drawn. The other meshes are the room as it is drawn. |
| `start` | [`rq.RoomStart`](rq.RoomStart.md) | The cell the party starts on when it enters the area other than through an exit: the quest's first area. |
| `exits` *(optional)* | `table<"N"\|"S"\|"E"\|"W",` [`rq.RoomCell`](rq.RoomCell.md) `\|false>` | The exits' cells by side, where the game places the warp of each exit an area on the room has. The party coming in through an exit starts on the cell beside its warp toward the room's middle (south of the N warp, north of the S, west of the E, east of the W), so that cell must be floor too. An area on the room may have only these exits. Default: none. |
| `spots` *(optional)* | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The spots, up to 25: the cells the game places an area's counted objects on (its enemies, chests, traps and achievements) and its objects of `spot = "any"`, in an order it draws at each first entry. Default: none. |
| `wide` *(optional)* | [`rq.RoomCell`](rq.RoomCell.md) `[]` | The wide spots, up to 5: cells in an open part of the room, for the objects of `spot = "wide"` (a boss, a treasure). Default: none. |

## Used by

[`rq.dungeon.room`](../api/rq.dungeon.md#rqdungeonroom)
