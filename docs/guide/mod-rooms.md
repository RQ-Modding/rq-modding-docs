# A room of your own

Since loader 2.74.0 an area of a mod's quest can play on a room of the mod's own. A room is a glTF
file in the mod's folder, exported from Blender. It holds three things:

- the room as it is drawn;
- its **walk mesh**, the floor the party walks on, which the game never draws;
- its **markers**, the cells where the party starts, where the exits' warps stand and where the
  area's objects go.

RQ MOD reads the file as it is and checks it by the game's rules. The game then draws the room
with its own renderer and lights, and walks the party on it as on its own rooms.

A room of cells, as the game's random rooms are, can also be a layout drawn in RQ Map Editor and
built by RQ MOD in one of the game's looks, with no Blender at all:
[A dungeon from pieces](./map-editor).

The mod template's room starter holds a small room ready to export, made to be replaced by yours.
Rance Browser opens the exported file as RQ MOD will read it, with its floor cells and markers. It
says what RQ MOD refuses and gives the Lua lines. The words are explained in
[Learning 3D](./learning-3d).

![The room starter from its file in the game: the party on its start between the goal on its wide spot and an enemy on a spot, the south exit's warp, and the ramp up to the raised floor behind](/mod-rooms/game.png)

## What you need

- **Blender** 4.2 LTS or newer, free from [blender.org](https://www.blender.org/download/). The room
  starter is checked with Blender 4.2.23 and 5.2.4; this page's pictures are 5.2's.
- **Rance Browser**, `rance-browser.exe` in the game's `xsystem4` folder. Its room view comes in RQ
  MOD's package from loader 2.74.0, as part of Rance Browser 1.5.0.
- **The room starter**, `models/room-starter.blend` in the
  [mod template](https://github.com/RQ-Modding/rq-mod-template). A mod made from the template has
  it; delete it if the mod makes no room. Blender's files stay out of the mod's release zip; the
  `.glb` they export goes in.

## 1. The room starter

Open `models/room-starter.blend`. It holds:

- **the collection Room, which is what gets exported.** Its room of 12 by 12 cells has a low floor
  at 1 m and a ramp up to a raised floor at 3 m. Its walls draw one side, and a dark passage stands
  behind each of its two exits. It also holds the walk mesh `walk` and the markers as empties: the
  start, the two exits, ten spots and a wide spot.
- **the collection Guides, never exported.** It holds the grid's 50 by 50 cells (a line every 4 m,
  with their numbers every 10 cells), the north, and a box as big as Rance's figure on the map,
  standing on the start.
- **the camera Map camera.** It looks at the start as the game's map camera looks at the party:
  **Numpad 0** shows the room as the game frames it.
- **a text, Read me** (in the Scripting workspace), saying the same in short.

![The room starter in Blender 5.2 from the Top, its markers named, and the Properties editor on the collection Room with its exporter](/mod-rooms/blender-starter.png)

The file opens on Blender's **Top** view (**Numpad 7**), north at the top, in metres. The walk mesh
shows as lines over the floor. Each marker shows its name.

## 2. The grid

A room lies on the map's grid of 50 by 50 cells of 4 m, as `rq.dungeon.grid` counts them: `x` from
the west, `z` from the south, 0 to 49. In Blender (Z up) the grid lies from 0 to 200 m on X (west
to east) and on Y (south to north), so cell `{ x, z }` runs from X = 4x to 4x + 4 and from Y = 4z
to 4z + 4. The starter's room covers cells 19 to 30 each way, in the grid's middle.

The room's floor lies above 0 m: the game takes a height of 0 or less as no floor. The starter's
low floor is at 1 m.

## 3. Your room in its place

Make your room in the collection **Room**, in the starter's place, or delete its meshes and bring
yours in. What the game draws:

- **A room for a camera from above.** The map's camera looks at the party from 35 m away, 52
  degrees down, facing north, 60 degrees across, and the map's fog closes in from 30 m to 160 m.
  So a room has no ceiling, and its south side stays low or draws only from inside, as the
  starter's walls do. The camera **Map camera** (Numpad 0) and Rance Browser's **Map camera** show
  what the player will see.
- **One side drawn.** The starter's materials tick **Backface Culling** (the material's
  **Settings**, **Backface Culling**, **Camera**), which glTF writes as one side and the game draws
  so. Each wall faces into the room, so from outside the camera sees through it. Leave the tick off
  for a face that must show from both sides.
- **Colours and light.** The game draws a material's **Base Color** (a colour, or a PNG or JPEG
  picture through an Image Texture node) times its points' colours, under the map's lights. The
  starter bakes its light into the colour attribute **Light**: darker by the walls, under the
  raised floor's edge and into the passages. Each material multiplies its colour by that attribute,
  and Blender's exporter writes it as the points' colours. Paint yours in Vertex Paint mode, or bake
  it with Cycles (the Render Properties' **Bake**, **Diffuse** with only **Direct** and
  **Indirect**, **Output** to the **Active Color Attribute**). Metallic, roughness and emission are
  left out.
- **The exits.** The game puts its warp on each exit's cell and the party steps into it, so leave
  that cell open in the wall. The starter's passages show a way out into the dark.
- **The size.** A cell is 4 m. Rance on the map is about 3.6 m tall, as the box in Guides shows.
  The game's rooms draw up to 28,268 triangles; past 50,000 RQ MOD gives a note, as the map may
  slow down.

## 4. The walk mesh

The walk mesh is the object named `walk` (or `collision`, the game's own name for it). It is a mesh
of its own a few centimetres over the floor, its faces turned up. The game uses it three ways:

- it finds the party's height on it;
- it keeps the party inside its edges;
- it finds paths across it.

A cell is floor when its middle is over one of its triangles ([Walk mesh](./learning-3d#walk-mesh)).
The starter's walk mesh is a square over each floor cell, 2 cm over the floor.

- **Stairs and ramps** are a slope of the walk mesh under the steps as they are drawn. The
  starter's ramp climbs 2 m over 3 cells.
- **One floor at each point:** no part of the walk mesh over another. A floor over a floor is
  another floor of the quest ([Floors](./new-quests#floors)), each a room of its own.
- **Edges are walls.** The party crosses from one triangle to the next only where they share an
  edge. Where two floors meet at different heights, as the raised floor beside the ramp, leave the
  edges apart and the party keeps to the ramp.
- **Seams.** Blender's exporter splits the walk mesh's points at sharp edges and UV seams. RQ MOD
  welds the points closer than a millimetre into one, so the split changes nothing.

## 5. The markers

The markers are empties (**Add**, **Empty**), each on the cell under it, found by their names:

| Empty | What it marks |
| --- | --- |
| `start` | The cell the party starts on in the quest's first area, facing south; `start.N`, `start.E`, `start.S` or `start.W` for the way it faces. |
| `exit.N`, `exit.S`, `exit.E`, `exit.W` | The cell of each exit's warp. The party coming in through an exit starts on the cell beside its warp toward the room's middle, which must be floor too. |
| `spot.001`, `spot.002`... | Up to 25 cells for an area's counted objects (its enemies, chests, traps and achievements) and its objects at `"any"`, in the order of their names. |
| `wide.001`... | Up to 5 cells in an open part of the room, for the objects at `"wide"` (a boss, a treasure). |

Blender's **.001** after a name is fine. The starter's empties show their names and stand on their
cells' middles; any point over the cell marks it.

## 6. Export it

The collection **Room** has an exporter with RQ MOD's settings. In the Properties editor's
**Collection** tab (the white box), under **Exporters**, **Export All** writes `my-room.glb` beside
the `.blend`; its **File Path** changes the name. **File**, **Export All Collections** does the
same, and **File**, **Export**, **glTF 2.0** opens with the same settings, which the file keeps.

From another file or program, export glTF 2.0 with:

- **Format** glTF Binary (`.glb`), or glTF Separate (a `.gltf` with its files beside it);
- the colours the materials use as the points' colours (Blender's **Data**, **Mesh**, **Vertex
  Color** as **Material**, its default);
- no animation (a room does not move: an animation is left out, with a note);
- no compression: a compressed file is refused;
- images as PNG or JPEG (Blender's **Automatic**).

The walk mesh is found by its name, so the exporter's other settings change nothing there.

## 7. Check it in Rance Browser

In Rance Browser's **3D models** tab, **Open a model or room file (.glb, .gltf, .json)...** (or a
drop of the file on the window) reads the file as RQ MOD does. A file in a folder named `rooms`, or one with a walk
mesh, opens as a room. The view draws:

- the floor cells (**Cells**), green where the start reaches them and orange where it does not;
- the markers on their cells (**Markers**): the start's arrow, the exits' letters with a dot on the
  cell the party arrives on, the spots' numbers and the wide spots' rings;
- the walk mesh (**Walk mesh**) and Rance on the start for the size (**Rance**).

**From above** looks down with north at the top, and **Map camera** looks as the game's camera does
at the party on the start. The mouse names the cell under it, its height and what stands on it. On
the right are:

- the errors and notes `rq.dungeon.room` would give;
- the walk mesh's points welded;
- the floor cells and each marker's cell;
- the call's line, with an area of a quest's map on the room, each with **Copy**.

The window reads the file again when it changes: export again from Blender and it shows at once.

![Rance Browser's 3D models tab on the starter's export, by the map's camera: its floor cells, its markers and Rance on the start, and RQ MOD's report on the right](/mod-rooms/browser.png)

From a command line, `--check-model` with `--room` prints the same and ends with 3 when RQ MOD
would refuse the room:

```
rance-browser.exe --check-model rooms\my-room.glb --room
rance-browser.exe --shot 3d room.png --model rooms\my-room.glb --room
rance-browser.exe --shot 3d room-map.png --model rooms\my-room.glb --map-camera
```

## 8. In the game

Put the `.glb` in the mod's folder, such as `rooms/my-room.glb`. Call `rq.dungeon.room` at the
mod's top level, before the quest that uses the room, and give an area that `room`:

```lua
-- rooms/my-room.glb, from the room starter: its walk mesh walk, its empties start.N, exit.N,
-- exit.S, spot.001 to spot.010 and wide.001.
rq.dungeon.room({ id = "mymod:hall", file = "rooms/my-room.glb" })

rq.quests.define({
  id = "mymod:hall_quest",
  name = "The Hall",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    groups = { 47 },
    areas = {
      [6] = { exits = "NS", room = "mymod:hall", enemies = 2, objects = {
        { kind = "custom", id = "mymod:hall_altar", spot = "wide", keep = true, run = function() return "clear" end },
      } },
      [2] = { exits = "S" },
      [10] = { exits = "N" },
    },
  },
})
```

- An area on the room may have only the exits the room gives. The tileset still gives the area its
  music, its fight background and its groups.
- The counted objects (`enemies`, `chests`, `traps`, `feats`) go on the spots, `spot = "wide"` on a
  wide spot, and `spot = { x = 19, z = 25 }` on that cell of the walk mesh's floor.
- The file is read and checked at the call, its problems in the error and every one in
  `logs\rqmod.log` with the notes. It stays in memory while the mod runs.
- `rq.dungeon.rooms()` lists the rooms the mods made, with each one's floor cells, and
  `rq.dungeon.grid` (or `rqmod-ctl grid`) shows the floor on the map. On the map, `room` in
  `rq.dungeon.info()`, in `rq.dungeon.on_area`'s ctx and in the area's `setup` is the room's id.
- **Cost:** nothing per frame; a room costs what a game room of its size costs. It is built again
  at each entry into one of its areas, inside the game's load: the starter in under a millisecond,
  and a room with pictures in about 10 ms, nearly all of it its pictures.

To walk the room before any quest uses it, `rqmod-ctl playroom mymod rooms/my-room.glb` plays it in
the running game from the hub, on a quest of RQ MOD's own that leaves nothing in the save, and the
same command on its map builds it again from the file as it is now
([Trying a room in the game](./new-quests#trying-a-room-in-the-game)).

The call's `start`, `exits` (each side alone, `false` for none on that side), `spots` and `wide`
take the place of the file's markers. Links off the grid, stairs to another area, moves of the
mod's own and quests of several floors work on a room of the mod's own as on the game's rooms
([Quests of your own](./new-quests#links-stairs-and-doors)).

## What RQ MOD refuses, and what it notes

A room is refused, with the reason, when the game could not walk on it:

- no walk mesh, or one of more than 65,534 triangles;
- a walk triangle facing down (in Blender, **Mesh**, **Normals**, **Flip**) or standing steeper
  than 85 degrees (a wall is not floor);
- a walk point outside the room's square, or at or under 0 m: raise the room;
- two walk triangles over each other (one floor at each point);
- no start, two starts or two exits on one side, a marker outside the room's square, two markers on
  one cell, more than 25 spots or 5 wide spots;
- a marker off the floor, or one the party cannot reach from the start across the walk mesh's
  edges, or an exit whose arrival cell is not floor or not reached;
- what refuses any model of a mod's own: compression, a picture that is not PNG or JPEG, more than
  64 MB ([A model of your own](./mod-models#what-rq-mod-refuses-and-what-it-leaves-out)).

The notes say what loads but may not be meant:

- floor the start does not reach;
- a room with no exit;
- an empty named almost as a marker (`Start-North` marks nothing), or a mesh named as one;
- a room that draws more than 50,000 triangles;
- the animations left out (a room does not move).

## From a game room

A game room exported by Rance Browser from its 3D tab has its walk mesh (`collision`) and no
markers, as the game gives its rooms' cells in its code. Give them in the call, or open the file in
Blender and add the empties. Opened in the 3D tab, the export shows its floor cells, and its line
has a start on the floor cell nearest the middle of the floor; the mouse names each cell to give.
In the list, a game room has the line of an area played on the game's own room, as a quest's map
takes it: a stock room's `tileset` and `room` (`mapA_news01` is the Cave's room 201), or a fixed
map's `fixed`.

```lua
-- The game's mapA_news01, exported by Rance Browser into the mod's rooms folder, with its cells.
rq.dungeon.room({
  id = "mymod:cave", file = "rooms/cave.glb",
  start = { x = 26, z = 25, facing = "S" },
  exits = { N = { 29, 36 }, S = { 23, 13 }, E = { 36, 24 }, W = { 13, 29 } },
  spots = { { 24, 15 }, { 25, 17 }, { 28, 18 }, { 27, 20 }, { 30, 22 }, { 32, 23 } },
  wide = { { 22, 25 } },
})
```

Of the game's 275 rooms, 265 can be given back as they are; the other 10 have walk triangles facing
down or walk points at or under 0 m, which the error names.

**A stock room as a layout of cells.** A room can also be a layout of cells, `rq.dungeon.room`'s
`layout`: a small text file of cells that RQ MOD builds in one of its skins from the player's copy of
the game, so the mod ships no picture and no model. The game's stock rooms RQ MOD's skins are
measured on (each tileset's ten, such as `mapE_news01` and the Castle's nine others) have **In RQ
MOD's skins** on the right of the 3D tab. **Beside it, built by RQ MOD** reads the room's floor
cells, each cell's floor tile and its props as a layout, and draws the room RQ MOD builds from it
beside the game's, by one camera: in the room's own skin, or in another picked in the list (one of
its family keeps its tiles and props, any other its cells alone). **Save the layout (.json)...**
saves it, to start a room of cells from (RQ Map Editor opens it: [A dungeon from
pieces](./map-editor)), and `--layout-of` does it from a command line.

**A layout's room in Blender.** A layout opens in the same tab (a `.json` with `skin` and `cells`),
built and checked as RQ MOD builds it, with RQ MOD's errors and notes and its `rq.dungeon.room`
line. **Export the room for Blender (.glb)...** on the right, or RQ Map Editor's **Export for
Blender...**, writes the room it builds with its walk mesh and its markers as empties named as this
page names them (`start.N`, `exit.E`, `spot01`, `wide1`): open it in Blender to model a room of
your own on its cells and heights, the markers already in place. The file holds the game's own
pictures, read from your copy: it is for your own work, and says so in its properties; put pictures
of your own in their place before your room goes into a mod.

```
rance-browser.exe --check-model rooms\hall.json --export-room hall.glb
rance-browser.exe --layout-of castle.json --select mapE_news01
rance-browser.exe --shot 3d beside.png --select mapE_news01 --skin malgrid
```

## Things to know

- **What a mod ships** is its own work. A game room belongs to AliceSoft, as a game model does:
  try a quest on one and measure your room against it (its scale, its walk mesh, the spacing of its
  spots), and ship a room of your own.
- **A room no mod makes now.** A save keeps the room of each area visited. When a room's mod is
  removed, or its id renamed, the area loads as at its first entry on the room the quest's map names
  now ([When a mod is gone](./new-quests#when-a-mod-is-gone)).

The reference has every rule and error: [`rq.dungeon.room`](../reference/api/rq.dungeon.md#rqdungeonroom)
and [`rq.dungeon.rooms`](../reference/api/rq.dungeon.md#rqdungeonrooms).
