# rq.QuestArea

An area of a mod's quest's map, in `rq.QuestMap.areas`.

The room's spots hold its objects: first the counted ones (`enemies`, `chests`, `traps`, `feats`),
each on a spot the game draws, then `objects`. A room the game draws has 17 spots and 1 wide spot at
least. The stock rooms: 1 has 17 spots, 2 has 20 and 2 wide spots, 101 has 19, 102 has 21, 201 to
204 and 302 have 20, 301 has 18, and 401 to 409 have 24 or 25; each other one wide spot.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `exits` *(optional)* | `string` | The exits, as letters among N, S, E and W, such as "ES". Default none. |
| `links` *(optional)* | `table<"N"\|"S"\|"E"\|"W",` [`rq.QuestLink`](rq.QuestLink.md) `>` | Exits that lead to another area than the grid's neighbour, by the exit's letter: `{ E = { area = 11, at = "N" } }`. Each is one of `exits`, also one on the grid's edge (area 4's east exit), where a plain exit has no neighbour. A link that arrives by an exit needs the link back on that exit (area 11's `{ N = { area = 6, at = "E" } }`), as a plain exit needs the neighbour's plain exit; one that arrives on the start needs none. The area map draws no passage for a link. Since 2.74.0. |
| `go` *(optional)* | `boolean` | true for an area no exit, link or stairs reach from `start`, which only `rq.dungeon.go` reaches: the map's check takes it, and the areas reached from it. Default false. Since 2.74.0. |
| `room` *(optional)* | `integer\|string` | A stock room of the tileset: 1 and 2 (east-west corridors), 101 and 102 (north-south rooms), 201 to 204, 301 and 302, or 401 to 409 (the Malgrid tilesets only); or the id of a mod's room (`rq.dungeon.room`), whose exits must hold the area's and whose spots and wide spots hold its objects, the tileset giving the rest (the music, the fight background, the groups). Left out, the game draws one from the exits, as for its own quests. Every stock room has the cells of the four exits, so any exits fit any room. An area whose save holds a mod's room no mod makes now is loaded anew, as at its first entry (`rq.dungeon.room`). |
| `fixed` *(optional)* | `integer` | One of the game's fixed maps, by the number its quests load it with (11 to 328), in place of a stock room: its own look and layout. The area's exits must be among the fixed map's. Not with `room`. |
| `enemies` *(optional)* | `integer` | Placed enemies, 0 to 25, on spots the game draws: each a fight of the area's groups. |
| `chests` *(optional)* | `integer` | Chest draws, 0 to 25, as the game draws them for its own rooms: each one a red chest or nothing, half and half (one more draw with Tomato in the party; all green, and no traps, when Biscutta cleans the area). They hold the map's `loot`. For a set number of chests, use `objects`. |
| `traps` *(optional)* | `integer` | Traps, 0 to 25. |
| `feats` *(optional)* | `integer` | Adventure achievements, 0 to 25. |
| `objects` *(optional)* | [`rq.QuestObject`](rq.QuestObject.md) `[]` | Objects placed on the area's first entry in a run, after the counted ones. |
| `setup` *(optional)* | `fun(ctx:` [`rq.QuestAreaCtx`](rq.QuestAreaCtx.md) `)` | Runs at each entry, after the area is set up and before it shows: for what the fields do not say, such as `rq.dungeon.place` or `rq.encounters.set_steps`. |
| `tileset` *(optional)* | `integer` | The area's own tileset. |
| `name` *(optional)* | `string` | The area's own name. |
| `gold` *(optional)* | `integer` | The area's own gold. |
| `loot` *(optional)* | `"C"\|"B"\|"A"\|"C+"\|"B+"\|"A+"\|"A++"\|integer` | The area's own loot. |
| `music` *(optional)* | `integer` | The area's own music. |
| `background` *(optional)* | `integer\|string` | The area's own fight background: a number or a mod's background's id. |
| `groups` *(optional)* | `(integer\|string)[]` | The area's own groups. |

## Used by

[`rq.QuestFloor`](rq.QuestFloor.md), [`rq.QuestMap`](rq.QuestMap.md)
