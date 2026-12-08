# rq.dungeon

`since 0.2.0`

Reads and changes the dungeon: the map, the player's place, objects on it, and the camera.

On a map grid, `x` runs east and `z` north.

## Functions

| Name | Summary |
| --- | --- |
| [`rq.dungeon.camera`](#rqdungeoncamera) | Patches the dungeon camera's zoom range, fog, view cut and slider in memory. |
| [`rq.dungeon.active`](#rqdungeonactive) | Returns whether the dungeon map screen exists. |
| [`rq.dungeon.exploring`](#rqdungeonexploring) | Returns whether the player walks the map. |
| [`rq.dungeon.info`](#rqdungeoninfo) | Returns a copy of the current room. |
| [`rq.dungeon.areas`](#rqdungeonareas) | Returns the current quest's area map, as the game draws it at the top right of the map screen. |
| [`rq.dungeon.grid`](#rqdungeongrid) | Returns the current map, as `rqmod-ctl grid` shows it. |
| [`rq.dungeon.place_player`](#rqdungeonplace_player) | Puts the player on a floor cell of the current map at once, as the game does after a portal. |
| [`rq.dungeon.place`](#rqdungeonplace) | Puts an object on a free floor cell of the current map. |
| [`rq.dungeon.objects`](#rqdungeonobjects) | Lists the objects on the current map. |
| [`rq.dungeon.remove`](#rqdungeonremove) | Removes the object on a cell of the current map. |
| [`rq.dungeon.looks`](#rqdungeonlooks) | Lists the looks a mod's object can have: the game's props, by name. |
| [`rq.dungeon.look`](#rqdungeonlook) | Makes a look of the mod's own for its objects on a quest's map: a 3D model of the mod's file. |
| [`rq.dungeon.room`](#rqdungeonroom) | Makes a room of the mod's own for its quests' maps: a 3D model of the mod's file, or a layout of cells built in one of RQ MOD's skins, walked on as the game's rooms are. |
| [`rq.dungeon.rooms`](#rqdungeonrooms) | Lists the rooms the mods made (`rq.dungeon.room`). |
| [`rq.dungeon.skins`](#rqdungeonskins) | Lists the skins a layout of cells is built in (`rq.RoomDef`'s `layout`): the game's built tilesets, whose stock rooms are their cells with walls, each measured on the game's own rooms, with its floor tiles and props by name. |
| [`rq.dungeon.go`](#rqdungeongo) | Moves the party to an area of the quest's map, as an exit does. |
| [`rq.dungeon.figure`](#rqdungeonfigure) | Draws the party's figure on a quest's map from a 3D model of the mod's own, whoever leads the party. |
| [`rq.dungeon.traps`](#rqdungeontraps) | Returns the trap kinds' weights in the current area. |
| [`rq.dungeon.set_traps`](#rqdungeonset_traps) | Sets the trap kinds' weights in the current area. |

### rq.dungeon.camera

```lua
rq.dungeon.camera(opts) -> boolean
```

`since 0.2.0` `changed 2.30.0`

Patches the dungeon camera's zoom range, fog, view cut and slider in memory.

It can be called again, from `rq.dungeon.on_map` too: each call sets the range in place of the last
one, and a field left out takes its default again. A call in `on_map` holds for the map being built;
a call elsewhere holds from the next map the game builds.

The game keeps one zoom distance for every map (in its shared save) and clamps it to the range each
time a map opens, so after a map with a smaller `max` the camera starts nearer.

The 3D view is cut at `far` (the game's 200): with it, a `max` past about 120 shows black at the top
of an outdoor map, and past about 170 loses the far rows of ground. With `far` 400 the ground stays
whole at 180. What is left is the edge of the sky backdrop under outdoor maps, a plane of fixed size,
which shows as black corners in some areas. Caves have a black background.

Raises an error when `opts` is not a table, `far` is 5 or less, or the AIN is not loaded.

```lua
rq.dungeon.camera({ max = 120, fog_far = 160 })
rq.dungeon.on_map(function(ctx)
  local open = ctx.kind == rq.ids.map_kind.FIELD
  rq.dungeon.camera({ max = open and 150 or 120, far = open and 400 or 200 })
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `opts` | [`rq.DungeonCamera`](../types/rq.DungeonCamera.md) | The range; a field left out keeps its default. |

| Returns | Type | Description |
| --- | --- | --- |
| `ok` | `boolean` | false when the game lacks one of the camera functions (the log says which). |

> Changed in 2.30.0: Can be called again. It worked only once: a second call changed nothing but the wheel, whose step it multiplied a second time. New field `far`.

### rq.dungeon.active

```lua
rq.dungeon.active() -> boolean
```

`since 0.2.0`

Returns whether the dungeon map screen exists.

It is true between `T_MapParts@create` and `@delete`, so also in a fight, a scene or a menu on the
map. For "the player walks the map", use `rq.dungeon.exploring`.

| Returns | Type | Description |
| --- | --- | --- |
| `active` | `boolean` | true while the map screen exists. |

### rq.dungeon.exploring

```lua
rq.dungeon.exploring() -> boolean
```

`since 0.2.0` `changed 2.56.0`

Returns whether the player walks the map.

False when the map is hidden or suspended (a join dialog), and during a fight, a character profile,
Config, the result and appraisal screens (from the fade-in of their background, which shows the
map, also at the end of a quest with no map), and a scene or choice on the map.

there, as at the end of a quest with fights and no map (Incident at the Church).

| Returns | Type | Description |
| --- | --- | --- |
| `exploring` | `boolean` | true while the player can walk. |

> Changed in 2.56.0: False while the result screen's background fades in. It read true for a moment

### rq.dungeon.info

```lua
rq.dungeon.info() -> rq.DungeonInfo
```

`since 0.2.0` `changed 2.24.0` `changed 2.74.0`

Returns a copy of the current room.

Outside a quest, `quest`, `area`, `row`, `col` and `kind` are 0 and `stratum` is nil.

| Returns | Type | Description |
| --- | --- | --- |
| `info` | [`rq.DungeonInfo`](../types/rq.DungeonInfo.md) | The room, the cell and the party. |

> Changed in 2.24.0: Added `quest`, `area`, `row`, `col`, `kind` and `stratum`.

> Changed in 2.74.0: Added `room` and `floor`.

### rq.dungeon.areas

```lua
rq.dungeon.areas() -> rq.DungeonArea[]|nil, boolean?
```

`since 2.24.0` `changed 2.74.0`

Returns the current quest's area map, as the game draws it at the top right of the map screen.

Areas and routes stay found across runs of the quest. Some quests hide the area map (the Malgrid
Dungeon Xth Stratum without its map item); the second value says so, and a mod that draws a map of
its own can respect it. On a mod's quest's map of floors (`rq.QuestMap.floors`) it is the area map
of the floor the party is on, as the game draws it; each floor keeps its own.

```lua
local list, shown = rq.dungeon.areas()
if list and shown then
  for _, a in ipairs(list) do
    if a.found then rq.log(a.row, a.col, a.here and "here" or "") end
  end
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `areas` | [`rq.DungeonArea`](../types/rq.DungeonArea.md) `[]\|nil` | The 16 areas in order, or nil outside a quest. |
| `shown` | `boolean?` | false when the game hides its area map on this quest. |

> Changed in 2.74.0: On a map of floors, the floor the party is on.

### rq.dungeon.grid

```lua
rq.dungeon.grid(opts) -> table|nil, string?
```

`since 0.25.0` `changed 1.5.0`

Returns the current map, as `rqmod-ctl grid` shows it.

The table holds `player` `{x, z}`, `mapNo`, `room` `{minX, minZ, maxX, maxZ, no, whole}`, `rows`
(text, north to south), `legend`, `axes` and `events`, each `{x, z, kind, tt, tz, tv, reach}`. By
default it holds only what the player reaches over plain floor, so a trap, chest or fight across a
corridor hides the rest of the room; `opts.whole` holds every cell, with floor the player cannot
reach shown as `:`. `room.no` is the game's room number (`◆ＢＭＡＰ`). After a portal, `room.no`
changes a moment before the map: wait for `mapNo` to change before reading the new room.

| Parameter | Type | Description |
| --- | --- | --- |
| `opts` *(optional)* | `{whole?: boolean}` | `whole`: every cell of the map. Default false. |

| Returns | Type | Description |
| --- | --- | --- |
| `grid` | `table\|nil` | The map, or nil when not on a map. |
| `reason` | `string?` | Why there is no map. |

> Changed in 1.5.0: Added `opts.whole`, `reach`, `room.no` and `room.whole`.

### rq.dungeon.place_player

```lua
rq.dungeon.place_player(x, z, opts) -> boolean
```

`since 1.5.0`

Puts the player on a floor cell of the current map at once, as the game does after a portal.

Any floor cell works, also one the player cannot walk to. `grid().player` shows the new cell after
the game's next update. Nothing on the cell opens: walk onto it for that.

Raises an error for a cell that is not floor or not whole numbers, an unknown face, or when not on a
map.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `integer` | The cell, east. |
| `z` | `integer` | The cell, north. |
| `opts` *(optional)* | `{face?: "north"\|"east"\|"south"\|"west"}` | `face`: where the player looks. Default "south". |

| Returns | Type | Description |
| --- | --- | --- |
| `placed` | `boolean` | true. |

### rq.dungeon.place

```lua
rq.dungeon.place(kind, x, z, opts) -> boolean
```

`since 0.25.0` `changed 2.39.0` `changed 2.73.0`

Puts an object on a free floor cell of the current map.

Walking onto it works as for the game's own: `trap` is the game's trap (its kind drawn from the
area's weights, `rq.dungeon.traps`), `enemy` a placed enemy (the game picks the fight when it is
touched, and a fight won counts for the placed-enemy bonus; as with the game's own, the touch may
be one of the quest's meetings, such as the adventurers, once a quest), `escape` the escape
device. The game leaves a
used "exp" in `grid().events`.

`custom` puts a mod's own object: a silent map event whose number the loader makes from `opts.id`,
shown with one of the game's props or a mod's own look (`opts.look`, `rq.dungeon.looks()`,
`rq.dungeon.look`). A step on it runs the function `rq.dungeon.on_object` registered for that id. It
is used once, as the game's events, unless `opts.keep` is true. It stays for the whole quest, area
by area, and in a save made in the quest.

Raises an error for an unknown kind or look, `opts` that is not a table, an id that is not a text of
1 to 64 bytes or that has the number of another id, a cell that is not free floor, or when not on a
map.

```lua
local g = rq.dungeon.grid()
if g then rq.dungeon.place("chest", g.player.x + 1, g.player.z, { content = 120 }) end
```

| Parameter | Type | Description |
| --- | --- | --- |
| `kind` | `"chest"\|"red-chest"\|"spring"\|"achievement"\|"exp"\|"gold"\|"trap"\|"enemy"\|"escape"\|"custom"` | The object. |
| `x` | `integer` | The cell, east. |
| `z` | `integer` | The cell, north. |
| `opts` *(optional)* | `{content?: integer, rank?: integer, id?: string, look?: string, keep?: boolean}` | For a chest: `content`, a fixed item number; `rank`, its rank. For `custom`: `id`, the object's id, such as `"mymod:altar"`; `look`, a name from `rq.dungeon.looks()` (a game look or a mod's look's id), default "event"; `keep`, true to put it back after each step, default false. |

| Returns | Type | Description |
| --- | --- | --- |
| `placed` | `boolean` | true when the object was put down. |

> Changed in 2.39.0: The kinds `trap`, `enemy`, `escape` and `custom`, and `opts.id`, `look` and `keep`.

> Changed in 2.73.0: `look` takes a mod's own look (`rq.dungeon.look`).

### rq.dungeon.objects

```lua
rq.dungeon.objects() -> rq.MapObject[]|nil
```

`since 2.39.0`

Lists the objects on the current map.

Every object of the area, also those the player cannot reach yet, north to south, then west to
east.

```lua
for _, o in ipairs(rq.dungeon.objects() or {}) do
  if o.kind == "trap" then rq.dungeon.remove(o.x, o.z) end
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `objects` | [`rq.MapObject`](../types/rq.MapObject.md) `[]\|nil` | nil when not on a map. |

### rq.dungeon.remove

```lua
rq.dungeon.remove(x, z) -> boolean
```

`since 2.39.0`

Removes the object on a cell of the current map.

The object and its prop go at once, as when the game takes away a used one, for the rest of the
quest. A warp cannot be removed: the map would lose its way on.

Raises an error for a cell that is not whole numbers or is off the map, a warp, or when not on a
map.

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `integer` | The cell, east. |
| `z` | `integer` | The cell, north. |

| Returns | Type | Description |
| --- | --- | --- |
| `removed` | `boolean` | false when the cell has no object. |

### rq.dungeon.looks

```lua
rq.dungeon.looks() -> string[]
```

`since 2.39.0` `changed 2.73.0`

Lists the looks a mod's object can have: the game's props, by name.

`chest` (a green chest), `red-chest`, `spring` (blue rings), `achievement` (a yellow flower),
`exp` (a cyan die), `gold` (a coin), `trap` (dark dots on the floor), `enemy` and `enemy-2` (a red
star), `escape` (a green frame), `warp` and `warp-2` (a purple frame), `event` and `event-2` (a
green star with a yellow "!"), `event-3` (a green star), `event-4` (a red star with a "!") and
`hidden` (the game's silent event, which shows nothing), then the ids of the mods' own looks
(`rq.dungeon.look`). The look is only what is drawn: a step on the cell runs the object's function
whatever its look, also for the props the game would otherwise take itself (spring, achievement,
EXP, gold).

| Returns | Type | Description |
| --- | --- | --- |
| `looks` | `string[]` | The names and ids, sorted. |

> Changed in 2.73.0: The mods' own looks.

### rq.dungeon.look

```lua
rq.dungeon.look(def) -> integer
```

`since 2.73.0`

Makes a look of the mod's own for its objects on a quest's map: a 3D model of the mod's file.

The file (a glTF 2.0 file made in Blender, or another program that writes glTF) is read and
checked when this is called, as `rq.monster.model`'s `file` is: its problems are worded for its
maker, the error names the first ones and `logs\rqmod.log` lists every one, with the animations
the look plays. The look gets a row of the game's object table, its number made from the id, so a
cell keeps it in a save. `rq.dungeon.place`'s `custom` objects and a quest map's objects take the
id as their `look`, and `rq.dungeon.looks()` lists it. It is drawn with the game's outline and
lights, as the game's props are.

On the map it plays its idle round and round. A step on it plays its touch once (the party waits
for it), then runs the object's function (`rq.dungeon.on_object`) and goes off its cell as the
game's events do; a kept object comes back with its idle from the start.

Call it at the mod's top level, and before a quest that places it is defined (`rq.quests.define`
checks its objects' looks). The mod that made an id may call again, which changes the look (its
file, animations, rules and size) on the cells drawn after it, such as an area entered again. A
cell whose look's mod is not loaded shows the game's "event" look, and its object still runs its
function if one is registered.

Raises an error for a `def` that is not a table, an id that is not a text of 1 to 64 bytes, is a
name of the game's looks, has the number of another look or was made by another mod, an unknown
field, a `like` that is not a game look or is "hidden", a `scale` that is not a number above 0 and
at most 50, `motions` that is not a table, names a moment other than `idle` and `touch` or an
animation the file lacks, and a `file` that is not a text, outside the mod's folder, missing or
larger than 64 MB, or that the game cannot draw (with the file's problems). A call that raises an
error changes nothing.

```lua
rq.dungeon.look({ id = "mymod:crystal", file = "models/crystal.glb",
  motions = { idle = "spin", touch = "burst" } })
rq.dungeon.on_object("mymod:shrine", function(ctx)
  rq.ui.notice("The crystal hums.")
  ctx.keep = true
end)
rq.dungeon.on_area(function(ctx)
  if ctx.quest == 126 and ctx.area == 1 and ctx.first then
    local g = rq.dungeon.grid()
    rq.dungeon.place("custom", g.player.x + 2, g.player.z, { id = "mymod:shrine", look = "mymod:crystal" })
  end
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.LookDef`](../types/rq.LookDef.md) | The look's id, its file, and what it plays. |

| Returns | Type | Description |
| --- | --- | --- |
| `number` | `integer` | The look's number in the game's object table, 10000 to 19999. |

### rq.dungeon.room

```lua
rq.dungeon.room(def) -> integer
```

`since 2.74.0` `changed 2.75.0`

Makes a room of the mod's own for its quests' maps: a 3D model of the mod's file, or a layout of
cells built in one of RQ MOD's skins, walked on as the game's rooms are.

The file is read and checked when this is called, as `rq.monster.model`'s `file` is: its problems
are worded for its maker, the error names the first ones and `logs\rqmod.log` lists every one with
the notes. The room gets a row of the game's map table, its number made from the id, and an area of
a quest's map (`rq.quests.define`) plays on it when its `room` is the id. The party walks on its
walk mesh, the camera follows them as in the game's rooms, and the game's own code places the
party, the exits' warps and the area's objects on the room's cells.

A room is 50 by 50 cells of 4 m: in Blender, 0 to 200 m on X (west to east) and Y (south to
north), cell { x, z } from X = 4x to 4x + 4 and Y = 4z to 4z + 4. The game reads its rooms' cells
from no file in this release, so a room's cells (the floor, the walls, the start's place) are the
walk mesh's alone, as in the game's own rooms: a cell is floor when its middle is over one of the
walk mesh's triangles, and `rq.dungeon.grid` shows them on the map. The walk mesh's points closer
than a millimetre are one (Blender's export splits a point at each sharp edge and seam of a mesh,
and the party walks from a triangle to the next only across an edge they share), and its
triangles of no area are left out. The call checks the walk mesh and the markers by the game's
rules: each marker and each exit's arrival cell on the floor and reached from the start across the
walk mesh's edges, one marker a cell.

A `layout` is read and its room built when this is called, in a few milliseconds (its props'
meshes copied from the game's archive then), its problems given as a file's are with their row,
column and cell in the layout's terms, and its markers (its own or the call's) checked against its
cells: each on a floor cell and reached from the start over floor cells side by side, and the cell
an exit's arrival takes too. The room is built again from the kept result at each area load, its
skin's pictures read from the game's archive then, so it costs what a game room of its size costs.

Call it at the mod's top level, before a quest whose map uses it is defined (`rq.quests.define`
checks an area's `room`). The mod that made an id may call again, which changes the room (its file
or its layout, and its cells) from the next area loaded on it.

A save keeps the number of the room each area of a quest was drawn on, as the game keeps its own.
When no mod makes that room any more (its mod removed, or its id renamed), the area is loaded anew
as at its first entry, on the room the quest's map names now: its warps, counted objects and
objects placed again, `first` true in its `setup` and in `rq.dungeon.on_area`, and a line in
`logs\rqmod.log`. A suspend save on such a room resumes so, the party on the area's start. With no
quest map for it any more (the room's mod gone, so the quest's `rq.quests.define` raised an error),
the Resume puts the Cave's stock room 201 in its place, the party on its start and none of the
area's objects (they lay on the gone room's floor), and the quest ends at the map's first hand-over
(a fight, a touch, the menu), as on any map whose mod is gone.

Raises an error for a `def` that is not a table, an id that is not a text of 1 to 64 bytes, has the
number of another room or was made by another mod, an unknown field, a `facing` that is not "N",
"E", "S" or "W", a cell that is not a table of two whole numbers from 0 to 49, `exits` that is not a
table of the sides N, S, E and W, more than 25 spots or 5 wide spots, and a `file` that is not a
text, outside the mod's folder, missing or larger than 64 MB, or that the game cannot draw or walk
on (with the file's problems): no walk mesh; a walk triangle facing down or standing steeper than
85 degrees; a walk point outside the room's square or at or under 0 m high (the game takes a height
of 0 or less as no floor: raise the room); two walk triangles over each other; 65,535 walk
triangles or more; two starts or two exits on one side among its empties, or one outside the room's
square; no start; a marker (the start, an exit, a spot or a wide spot) off the floor or that the
party cannot reach from the start; an exit whose arrival cell is not floor or not reached; and two
markers on one cell. The log's notes: the walk mesh's triangles of no area, a room with no exit,
floor the start does not reach, more than 50,000 triangles drawn (the game's largest room draws
28,268), an empty named almost as a marker, a mesh named as one. It raises an error too for both
`file` and `layout`, or neither, and a `layout` that is not a text, outside the mod's folder, missing
or larger than 1 MB, or that RQ MOD cannot build (with the layout's problems): not JSON (with the line
and column where it breaks), a key a layout does not have or one given twice, no skin or one RQ MOD
does not have, a tile the skin does not have, no cells, rows of different lengths or more than 50, a
character that is no cell, cells past the grid at `at`, no floor cell, a marker that is not a cell of
the grid; `levels` that are not rows as the cells are, a row of another length, a level that is not
`#` on a solid cell, a floor cell's level that is no height from 0 to 9 and no arrow, a ramp that
does not run from a flat floor to a higher one ahead of it or rises more than 2 m a cell, stairs on
no ramp, on part of one or on one that is not two cells by two, a level other than 0 in a natural
skin (the Cave's, the Water Cave's, the Snow's); a `scatter` that is not true or false; a `rough` or `corners`
in a skin whose walls are straight (the Castle's, Malgrid's, the Building's), a `rough` that is no number from 0
to 2, a `seed` that is no whole number from 0 to 999999, a corner with a key a corner does not have or no
`into`, not on the floor's outline or given twice, whose points go back toward the floor, past their reach or
the room's square or whose foot comes too far into the floor, or at which the walls fold (the side and the
cell named); a prop with no `kind` or `at`, a wall's
prop with no `face`, a standing one with a `face` or a `shift`, a prop with a key a prop does not
have, a kind the skin does not have, a `shift` outside -2 to 2
or on a tile prop, more than 1024 props, a prop on a solid cell, a ramp or stairs, against a side of
its cell with no wall, over open floor beside its wall, over a side whose floor is not as high as its
cell's, or on a face another prop's tile takes; and its markers against its cells: no start, a
marker on a solid cell, a ramp or stairs or that the start does not reach (a ledge between floors of
two heights stops the party), an exit whose arrival cell is solid, a ramp or not reached, two markers
on one cell, more than 25 spots or 5 wide spots. A layout's notes: no exit, floor the start does not
reach, mesh props left out when the player's copy of the game lacks their stock room's model or mesh,
stairs left out (their walk mesh kept) when it lacks the stairs' room, and a `scatter` of true in a
skin that scatters nothing. A call
that raises an error changes nothing.

```lua
-- A room made in Blender: its walk mesh named walk, its empties start.N, exit.N, exit.S, spot.001
-- to spot.010 and wide.001.
rq.dungeon.room({ id = "mymod:crypt", file = "rooms/crypt.glb" })
-- A room from a layout of cells in the Castle's skin, a torch on each side wall: rooms/gallery.json
-- holds { "skin": "castle", "cells": ["###..###", "#......#", "#.cccc.#", "#......#", "###..###"],
--   "at": [21, 27], "tiles": { "c": "carpet" }, "start": [24, 25, "S"],
--   "props": [{ "kind": "torch", "at": [22, 25], "face": "W" }, { "kind": "torch", "at": [27, 25], "face": "E" }],
--   "exits": { "N": [24, 27], "S": [24, 23] }, "spots": [[22, 26], [27, 24]], "wide": [[26, 25]] }
rq.dungeon.room({ id = "mymod:gallery", layout = "rooms/gallery.json" })
-- Two floors, the upper one 4 m up the Castle's stairs: rooms/landing.json holds
-- { "skin": "castle", "at": [22, 30], "tiles": { "s": "stairs" },
--   "cells":  ["######", "#....#", "#....#", "#.ss.#", "#.ss.#", "#....#", "##..##"],
--   "levels": ["######", "#4444#", "#4444#", "#0^^0#", "#0^^0#", "#0000#", "##00##"],
--   "start": [25, 25, "N"], "exits": { "S": [24, 24] }, "spots": [[23, 29]] }
rq.dungeon.room({ id = "mymod:landing", layout = "rooms/landing.json" })
-- A cave of the same kind of cells, its walls rough, its rocks scattered, and one rock of its own:
-- rooms/grotto.json holds { "skin": "cave", "at": [22, 28],
--   "cells": ["###..###", "#......#", "#......#", "##....##", "###..###"],
--   "props": [{ "kind": "rock", "at": [26, 26] }], "start": [24, 26, "S"],
--   "exits": { "N": [25, 28], "S": [25, 24] } }
rq.dungeon.room({ id = "mymod:grotto", layout = "rooms/grotto.json" })
-- The same cave, its walls half as rough as the game's, another draw of them, and the corner at cell
-- 23,27's south-west (the west wall's) placed by hand: rooms/grotto2.json adds "rough": 0.5,
--   "seed": 12, "corners": [{ "at": [23, 27], "into": [0.2, 0.9, 1.6], "along": 0.3 }]
rq.dungeon.room({ id = "mymod:grotto2", layout = "rooms/grotto2.json" })
-- The same cells under the Water Cave's water among its weeds: rooms/pool.json holds the same keys
-- with "skin": "water-cave" and a weed of its own, { "kind": "waterweed", "at": [26, 26] }.
rq.dungeon.room({ id = "mymod:pool", layout = "rooms/pool.json" })
-- The same cells as a glade in the Forest, a tree of its own on the top west of it: rooms/glade.json
-- holds the same keys with "skin": "forest" and { "kind": "tree", "at": [20, 26] } in its props.
rq.dungeon.room({ id = "mymod:glade", layout = "rooms/glade.json" })
-- The game's room mapA_news01, exported by Rance Browser into the mod's folder, with its cells.
rq.dungeon.room({ id = "mymod:hall", file = "rooms/hall.glb",
  start = { x = 26, z = 25, facing = "S" },
  exits = { N = { 29, 36 }, S = { 23, 13 }, E = { 36, 24 }, W = { 13, 29 } },
  spots = { { 24, 15 }, { 25, 17 }, { 28, 18 }, { 27, 20 }, { 30, 22 }, { 32, 23 } },
  wide = { { 22, 25 } } })
rq.quests.define({
  id = "mymod:hall_quest", name = "The Hall", place = "Leazas", difficulty = 5, fame = 10, open = true,
  map = { tileset = rq.ids.map_kind.CAVE, groups = { 47 },
    areas = { [1] = { room = "mymod:hall", enemies = 2, objects = {
      { kind = "chest", spot = { 26, 23 } },
      { kind = "custom", id = "mymod:hall_end", look = "event-4", spot = "wide", run = function() return "clear" end },
    } } } },
})
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.RoomDef`](../types/rq.RoomDef.md) | The room's id, its file or its layout, and its cells. |

| Returns | Type | Description |
| --- | --- | --- |
| `number` | `integer` | The room's number in the game's map table, 30500 to 49999. |

> Changed in 2.75.0: `layout`: a room built from a layout of cells in one of RQ MOD's skins.

See also: [`rq.dungeon.rooms`](rq.dungeon.md#rqdungeonrooms), [`rq.quests.define`](rq.quests.md#rqquestsdefine)

### rq.dungeon.rooms

```lua
rq.dungeon.rooms() -> rq.RoomInfo[]
```

`since 2.74.0` `changed 2.75.0`

Lists the rooms the mods made (`rq.dungeon.room`).

| Returns | Type | Description |
| --- | --- | --- |
| `rooms` | [`rq.RoomInfo`](../types/rq.RoomInfo.md) `[]` | Copies, sorted by id. |

> Changed in 2.75.0: A room built from a layout has `layout`, `skin` and `base`, and no `file`.

### rq.dungeon.skins

```lua
rq.dungeon.skins() -> rq.SkinInfo[]
```

`since 2.75.0`

Lists the skins a layout of cells is built in (`rq.RoomDef`'s `layout`): the game's built
tilesets, whose stock rooms are their cells with walls, each measured on the game's own rooms, with
its floor tiles and props by name.

- `"castle"`, the Castle (`rq.ids.map_kind.CASTLE`): the floor tiles `stone` (the default),
  `slabs`, `bricks`, `inlay`, `carpet` and `stairs` (the stairs of the Castle's rooms of several
  storeys, on a ramp of two cells by two); the props `torch` (with its flame and glow, lighting the floor round it),
  `window` and `door` (8.1 m wide, for the end of a corridor two cells wide).
- `"malgrid"`, `"malgrid-x"` and `"malgrid-x-deep"`, Malgrid's three tilesets (`MALGRID`,
  `MALGRID_X`, `MALGRID_X_DEEP`), one look in three colours: `plates` (the default, a chessboard),
  `plate`, `dark-plate` and `flagstone`; `pillar` and `door` (8 m wide).
- `"building"`, the Building (`BUILDING`): `tiles` (the default, nine tiles mixed), `star`,
  `tiles-1` to `tiles-7`, `cracked` and `chipped`; the meshes `plant` (a potted plant) and `poster`,
  and its wall's tiles `door`, `double-door` (two faces), `shutter`, `half-shutter` and
  `graffiti-1` to `graffiti-3`.
- `"cave"`, the Cave (`CAVE`), a natural skin with rough walls (`rough`): `ground` (the default,
  grey squares with patches of earth), `grey` (the grey squares alone), `grey-1`, `grey-2`, `earth`
  and `stones`; the standing prop `rock`, which it scatters over the floor.
- `"water-cave"`, the Water Cave (`WATER_CAVE`), natural, under the game's water (`water`): `sand`
  (the default, sand with patches of darker sand), `smooth-sand`, `dark-sand`, `earth` and
  `cobbles`; the standing props `rock`, `waterweed` and `grass`, which it scatters.
- `"snow"`, the Snow (`SNOW`), natural, with the game's sky round it (`sky`): `snow` (the default,
  snow with patches of drifts), `smooth-snow` and `drift`; the standing props `rock` and `tree`,
  which it scatters, its trees in the rock behind the walls.
- `"forest"`, the Forest (`FOREST`), natural, its walls 2 m high, with the game's sky round it:
  `grass` (the default, grass with clearings of earth two cells by two), `lawn` (grass alone),
  `clearing` (a patch of earth with a border of grass round the cells of its character),
  `grassy-earth` and `earth`; the standing props `rock`, `grass` and `flower` on the floor and
  `stump`, and `tree` on the top (`top`), all of which it scatters, its trees thickest a cell or
  two from the floor.
- `"field"`, the Field (`FIELD`), as the Forest with `gravel`: the props `rock`, `grass`,
  `flower` and `stump`, and on the top `tree`, `tree-2`, `fence` (along the walls' tops), `cow`,
  which it scatters, and `house` and `silo`, which a layout places.
- `"burning-forest"`, the Burning Forest (`BURNING_FOREST`), as the Forest under the game's fire:
  its props and `burnt-tree` on the top, which it scatters.
- `"waterside"`, the Waterside (`WATERSIDE`), natural, a stream between banks 3 m high under the
  game's water and with its sky (`water`, `sky`), the stream's bed going on past the exits
  (`stream`): `bed` (the default, the stream's bed), `earth`, `grassy-earth`, `lawn` and
  `clearing`; the standing props `rock`, `grass`, `lotus` (a lotus leaf on the water), `firefly`
  and `firefly-2` on the floor, `pile` (a wooden pile in the banks), and `daffodils`, `tree` and
  `tree-2` on the top (`top`), all of which it scatters.
- `"mountain"`, the Mountain (`MOUNTAIN`), natural, a plateau in the sky (`sky`): its solid cells
  drop away in cliffs where their region reaches the room's square's edge (`drop`) and rise as rock
  where the floor closes them in; `grass` (the default, grass with patches of earth two cells by
  two), `lawn` (grass alone), `clearing`, `earth` and `trodden` (earth trodden into the grass, six
  pictures mixed); the standing props `rock`, `grass`, `stump`, `fence` and `tree`, which it
  scatters, its fences and trees on the cliffs' rims.

A mesh prop is copied as the game's designer placed one of its copies in the stock room, turned to
its face, so a torch stands out from its wall as the game's do; the game's own copies stand where
they were put by hand, up to about 12 cm from that place.

A skin of a mod's own (a skin file a layout names by its path, `rq.RoomDef`'s `layout`) is not
listed: it takes one of these as its base, which `rq.dungeon.rooms()` gives as `base`.

```lua
for _, s in ipairs(rq.dungeon.skins()) do
  local props = {}
  for _, p in ipairs(s.props) do props[#props + 1] = p.name end
  rq.log(s.name, "tileset", s.tileset, s.installed and "installed" or "missing", table.concat(props, ", "))
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `skins` | [`rq.SkinInfo`](../types/rq.SkinInfo.md) `[]` | In RQ MOD's order, the Castle first; a new table each call. |

See also: [`rq.dungeon.room`](rq.dungeon.md#rqdungeonroom)

### rq.dungeon.go

```lua
rq.dungeon.go(area, opts)
```

`since 2.74.0`

Moves the party to an area of the quest's map, as an exit does.

The game's own steps of a warp: its jingle, the area registered (set up as at any entry, its
`setup` and `rq.dungeon.on_area` run), the party on its arrival, the map shown, then the party's
lines after new areas. It is for a door, a lever, a trapdoor or a portal of the mod's own: the
area may be anywhere on the map, also one no exit leads to (`rq.QuestArea.go`), and on a map of
floors (`rq.QuestMap.floors`) on another floor: `floor` names it, and with no area the party goes
to that floor's start.

Called from an object's function (`rq.dungeon.on_object`, a quest object's `run`), the party moves
once the function returns and its object is put back, unless the function's result ends the
quest. Called while the party walks the map (from a job: `rq.after`, `rq.spawn`), the map hands
over at its next frame with no input, as for a touch or a fight, and the party moves then. One
move waits at a time. Another area entered first (a warp, stairs) drops it, with a line in the
log. A warp closed by `rq.quests.set_run`'s `no_warp` does not stop it.

Raises an error outside the map of a quest `rq.quests.define` made, or when the party neither walks
the map nor is in an object's function (a fight, a scene, a menu); for an area or a floor the map
does not have, an arrival by an exit the area lacks, an arrival that is not one, an unknown field,
or when a move waits already.

```lua
rq.dungeon.on_object("mymod:trapdoor", function(ctx)
  rq.ui.notice("The floor gives way!")
  rq.dungeon.go(12, { at = { x = 24, z = 30, face = "north" } })
end)
rq.dungeon.on_object("mymod:pit", function(ctx)
  rq.dungeon.go(nil, { floor = 2 }) -- down to floor 2's start
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `area` | `integer\|nil` | The area, 1 to 16, of the quest's map (of the floor, on a map of floors). nil with `floor`: that floor's start. |
| `opts` *(optional)* | `{at?:` `rq.QuestArrival` `, floor?: integer}` | `at`: where the party arrives. Default "start". `floor`: on a map of floors, the floor of the area, 1 to 16. Default the floor the party is on. |

### rq.dungeon.figure

```lua
rq.dungeon.figure(def) -> integer|nil
```

`since 2.73.0` `changed 2.80.0` `changed 2.89.0`

Draws the party's figure on a quest's map from a 3D model of the mod's own, whoever leads the
party.

The game draws Rance's figure on the map. With this, the map draws the mod's file in its place:
a glTF 2.0 file made in Blender (or another program that writes glTF), read and checked when this
is called, as `rq.monster.model`'s `file` is. Its problems are worded for its maker: the error
names the first ones, and `logs\rqmod.log` lists every one, with the animations it plays. It is
drawn with the game's outline, lights and shadow, plays its idle while it stands and its walk
while it walks, and stands where the game's figure stands, facing where it faces.

In the place of a file, `model` takes a model of the game's model table: a game model by its
number, such as the figures some story quests show or a monster's, or a monster's model a mod made
with `rq.monster.model`, drawn with its textures, its file or its animations and shown again when
that model is made again. It plays its idle while it stands and its walk while it walks, its idle
when it has no walk, and has its own size unless `scale` gives another. A mod's model walks with
its `motions`' `walk`: a game model with no walk, such as a character's fight model, given a walk
of the mod's own in an animations file.

It shows from the next map that loads; on a map, as soon as the figure stands still (a step it is
taking ends first), and a call again with another file shows the new file the same way. A
character's own figure (`rq.chara.figure`) wins while that character leads the party. The figures
some story quests show in the game's place stay the game's, and the mod's comes back after them;
a suspend save resumes with it. Its model is an entry of the game's model table, which
`rq.monster.models` lists with its id, `file` and `figure`.

One mod sets everyone's figure: the mod that set it may call again with another def (the same id
changes that figure, another id makes a new one) or with nil, which puts the game's figure back.

Raises an error for a `def` that is neither a table nor nil, an id that is not a text, is a
monster model's id (`rq.monster.model`) or was made by another mod, an unknown field, a `file` and
a `model` both or neither, a `scale` that is not a number above 0 and at most 50, `motions` with a
`model`, `motions` that is not a table, names a moment other than `idle` and `walk` or an
animation the file lacks, no animation for the idle or the walk, a `file` that is not a text,
outside the mod's folder, missing or larger than 64 MB, or that the game cannot draw (with the
file's problems), a `model` that is neither a game model's number with an idle nor the id of a
monster's model (`rq.monster.model`), and when another mod set everyone's figure. A call that
raises an error changes nothing.

```lua
rq.dungeon.figure({ id = "mymod:hero", file = "models/hero.glb" })
-- a file whose animations have other names, drawn a little smaller than Rance
rq.dungeon.figure({ id = "mymod:hero", file = "models/hero.glb", scale = 1.8,
  motions = { idle = "Idle", walk = "Walk" } })
-- one of the game's models: a story figure, or a monster's model of the mod's in its colours
rq.dungeon.figure({ id = "mymod:hero", model = 100216 })
rq.monster.model({ id = "mymod:blue-roach", base = 100122, textures = { ["*"] = { hue = 200 } } })
rq.dungeon.figure({ id = "mymod:hero", model = "mymod:blue-roach", scale = 2 })
rq.dungeon.figure(nil) -- the game's figure again
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.FigureDef`](../types/rq.FigureDef.md) `\|nil` | The figure's id and file or model, or nil for the game's figure. |

| Returns | Type | Description |
| --- | --- | --- |
| `model` | `integer\|nil` | The figure's model number (`rq.monster.models`), or nil for nil. |

> Changed in 2.80.0: `model`.

> Changed in 2.89.0: a mod's model's walk; a file's bones may grow or shrink.

See also: [`rq.chara.figure`](rq.chara.md#rqcharafigure)

### rq.dungeon.traps

```lua
rq.dungeon.traps() -> rq.TrapWeights|nil
```

`since 2.39.0`

Returns the trap kinds' weights in the current area.

A trap stepped on draws its kind with these weights. The area's script sets them when the party
enters it. With all four at 0, every trap is an electric current.

| Returns | Type | Description |
| --- | --- | --- |
| `weights` | [`rq.TrapWeights`](../types/rq.TrapWeights.md) `\|nil` | nil outside a quest. |

### rq.dungeon.set_traps

```lua
rq.dungeon.set_traps(weights)
```

`since 2.39.0`

Sets the trap kinds' weights in the current area.

The area's script writes them again when the party enters an area, so set them from
`rq.dungeon.on_area` to keep them.

Raises an error outside a quest, for an unknown kind, or a weight that is not 0 to 10.

```lua
rq.dungeon.on_area(function() rq.dungeon.set_traps({ shroom = 0, pit = 0 }) end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `weights` | `{shroom?: integer, shock?: integer, alarm?: integer, pit?: integer}` | The weights to change, 0 to 10; one left out stays. |

## Events

| Name | Summary |
| --- | --- |
| [`rq.dungeon.on_map`](#rqdungeonon_map) | Calls `fn` when the dungeon map screen is built. |
| [`rq.dungeon.on_area`](#rqdungeonon_area) | Calls `fn` each time the party enters an area of a quest. |
| [`rq.dungeon.on_object`](#rqdungeonon_object) | Registers the function that runs when the party steps on a mod's own object. |
| [`rq.dungeon.on_trap`](#rqdungeonon_trap) | Registers a function that runs when the party steps on a trap. |

### rq.dungeon.on_map

```lua
rq.dungeon.on_map(fn) -> fun()
```

`since 0.9.0` `changed 0.23.0` `changed 2.24.0` `changed 2.74.0`

Calls `fn` when the dungeon map screen is built.

On a first visit the game locks the camera at distance 35 until the quest is cleared. Return true
from any callback and the engine reports the quest as cleared for that one check, so the zoom stays
free. The range is whatever is patched at that moment (the game's, or `rq.dungeon.camera`).

The game builds the map screen each time the party enters an area, again when it rebuilds the map
after a save, and for the result screen's background. For "the party entered an area", once, use
`rq.dungeon.on_area`.

```lua
rq.dungeon.on_map(function(ctx)
  return ctx.quest == 126  -- free zoom on quest 126, also the first time
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.MapCtx`](../types/rq.MapCtx.md) `): boolean\|nil` | Returns true to free the zoom. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this callback. |

> Changed in 0.23.0: Returns a remover.

> Changed in 2.24.0: `ctx` has `area`, `row`, `col`, `name`, `kind`, `first` and `stratum`.

> Changed in 2.74.0: `ctx` has `room` and `floor`.

See also: [`rq.dungeon.on_area`](rq.dungeon.md#rqdungeonon_area)

### rq.dungeon.on_area

```lua
rq.dungeon.on_area(fn) -> fun()
```

`since 2.24.0` `changed 2.74.0`

Calls `fn` each time the party enters an area of a quest.

It runs once per area entered: at the quest's start, through a portal, and when the quest's own
script moves the party. It runs after the game's `ＱＭ登録`: the area's kind, name and map are set and
the map is loaded, but not shown yet. It does not run when the game builds the map screen again
(after a save, the result screen), as `rq.dungeon.on_map` does.

The game has no floor number. A quest's areas are cells of its 4 by 4 area map; names such as
"Epiphany Cave 2F" are the areas' names, and each stratum of the Malgrid Dungeon is its own quest.
A mod's quest's map may have floors of 16 areas each (`rq.QuestMap.floors`): `ctx.floor` says which.

What `fn` returns is ignored. Handlers run in the order they were added; an error in one is written
to the log with the mod's id, and the others still run.

Raises an error when `fn` is not a function.

```lua
rq.dungeon.on_area(function(ctx)
  if ctx.first and ctx.kind == rq.ids.map_kind.CAVE then
    rq.log("a new cave area: " .. ctx.name)
  end
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.AreaCtx`](../types/rq.AreaCtx.md) `)` | Gets the area entered. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this callback. |

> Changed in 2.74.0: `ctx` has `room` and `floor`; `first` is also true for an area loaded anew because the room its save holds is made by no mod now.

See also: [`rq.dungeon.on_map`](rq.dungeon.md#rqdungeonon_map)

### rq.dungeon.on_object

```lua
rq.dungeon.on_object(id, fn) -> fun()
```

`since 2.39.0` `changed 2.42.0`

Registers the function that runs when the party steps on a mod's own object.

It runs in place of the quest's own handling of a map event. What it returns ends the quest or not:
nil or 0 go on; `"clear"` or 1 clears the quest; `"escape"` or 4 ends it as the escape device does
(the items kept); `"fail"` or 2 and `"abandon"` or 3 as a defeat and a give-up. The object is taken off its cell before the function runs, as the game
does with its events (a mod's own look plays its touch first, `rq.dungeon.look`); with `ctx.keep` it
is put back after. The function may wait as a quest moment
does: `rq.ui.confirm`, `rq.ui.notice`, `rq.battle.start`. `rq.quests.on_event` does not see these
events.

One function per id: calling again replaces it. An object whose id has no function logs a line and
does nothing. Register at a mod's top level, so the objects in a save made in a quest answer after
a load.

Raises an error for an id that is not a text of 1 to 64 bytes or that has the number of another
id, or a value that is not a function.

```lua
rq.dungeon.on_object("mymod:altar", function(ctx)
  if rq.ui.confirm("Touch the altar?") then
    local r = rq.battle.start({ enemies = { 0, rq.ids.monster.COCKROACH, 0 }, boss = true })
    if r ~= "won" then ctx.keep = true end
  else
    ctx.keep = true
  end
end)
rq.dungeon.on_area(function(ctx)
  if ctx.quest == 126 and ctx.area == 1 and ctx.first then
    local g = rq.dungeon.grid()
    rq.dungeon.place("custom", g.player.x + 2, g.player.z, { id = "mymod:altar", look = "spring" })
  end
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The object's id, 1 to 64 bytes, such as `"mymod:altar"`. |
| `fn` | `fun(ctx:` [`rq.ObjectCtx`](../types/rq.ObjectCtx.md) `): ("clear"\|"fail"\|"abandon"\|"escape"\|integer\|nil)` | Returns nil to go on, or how the quest ends. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this function. |

> Changed in 2.42.0: The function may return the result as a text, as `rq.QuestDef.run` does.

See also: [`rq.dungeon.place`](rq.dungeon.md#rqdungeonplace)

### rq.dungeon.on_trap

```lua
rq.dungeon.on_trap(fn) -> fun()
```

`since 2.39.0`

Registers a function that runs when the party steps on a trap.

It runs after the game drew the trap's kind and before the scene. Callbacks run in load order,
each seeing what the one before left; a value that is not allowed is logged and the one before kept.
A changed chance is rolled with the game's roll; the scene's line still names the game's chance
(20%, 50% or Trap Evasion). Sloth shrooms with one member are always avoided, as in the game. The
trap is gone after, avoided or not. It runs for the game's traps and for those of
`rq.dungeon.place("trap", ...)`.

Raises an error when `fn` is not a function.

```lua
rq.dungeon.on_trap(function(ctx)
  if ctx.kind == "pit" then ctx.kind = "alarm" end
  ctx.chance = math.max(0, ctx.chance - 10)
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.TrapCtx`](../types/rq.TrapCtx.md) `)` | Changes the trap. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this callback. |
