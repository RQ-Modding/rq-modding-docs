# A dungeon from pieces

Since loader 2.75.0 a room of a mod's quest can be a **layout of cells**: a small JSON file that says
which cells of the map's grid are floor and which are solid, each floor cell's tile and height, the
props, and the markers (the start, the exits, the spots). RQ MOD builds the room from it in one of
its 13 **skins**, the looks of the game's own dungeons, as the game builds its random rooms: walls
on the cells' sides, a top over the solid cells, the floor lit darker at the walls' feet. The
skin's pictures and props are read from the player's own copy of the game, so a mod ships a few
kilobytes of text and nothing of the game's.

RQ Map Editor (`rq-map-editor.exe`) draws layouts without typing JSON. It paints the cells on the
game's grid, checks each change with RQ MOD's own builder, in RQ MOD's words, draws the room it
builds in 3D beside the grid, and plays it in the running game. A **skin of the mod's own** puts
pictures and props of the mod's on one of the 13 skins' rules.

![RQ Map Editor on a Castle hall: the grid with its carpet, the stairs up to a dais 2 m high, the torches, the start and the exits, and the room RQ MOD builds from it by the map's camera](/map-editor/window.png)

**A layout or a room made in Blender?** A layout is a room of cells, as the game's random rooms are:
walls on the cells' sides (straight in the Castle, rough in a cave), props by the walls and in the
cells, a floor of heights and ramps. A room the game's makers shaped by hand, as its fixed maps are
(a ranch's yard with its house and barn, a bridge, a hall that is no grid of cells), is a room made
in Blender: [A room of your own](./mod-rooms). Both go to `rq.dungeon.room`, and an area of a quest
plays on either the same way.

## What you need

- **RQ MOD 2.75.0 or newer.** RQ Map Editor is in its package, `rq-map-editor.exe` in the game's
  `xsystem4` folder, beside `xsystem4.exe`. It has
  [a repository of its own](https://github.com/RQ-Modding/rq-map-editor); its version (1.0.0 in
  2.75.0) shows in its window's title.
- **The game**, as for RQ MOD: the editor builds and draws each room from the game's files, read
  from your copy. It writes only the mod's layouts, when you save.
- **Blender**, only for a skin with props of its own (below).

## Opening it

Double-click `rq-map-editor.exe`: it opens the game folder above it and lists the mods in its
`mods` folder. Run from somewhere else, it asks for the game folder once and remembers it in
`rq-map-editor.json` beside it, with the look, the last mod and file, and the view.

```
rq-map-editor.exe --game "D:\Games\Rance Quest Magnum"
rq-map-editor.exe --mod-dir "D:\Work\my-mod"
```

`--mod-dir`, or **Open a mod folder...**, opens a mod that is not in the game's `mods` folder. On
a screen that Windows scales, the window grows with the scale; `--scale`, from 1 to 4, sets another
size.

## The window

| Part | What it holds |
| --- | --- |
| Top bar | The file, Save, Undo, Redo, Fit; **Grid**, **Grid and 3D** and **3D**; **Play** and **Stop**, with the game's state beside them; the look, Copandon (dark) or Parchment (light) |
| Left | The mod, **Open a mod folder...**, the mod's layouts (the `.json` files in its `rooms` folder that are layouts) and **New room...** |
| Middle | The grid, the 3D view of the room RQ MOD builds, and under them RQ MOD's problems |
| Right | The skin, one of the game's rooms under the grid, the tools and their settings; **The room**: its counts, the Lua line and **Export for Blender...** |

**New room...** (Ctrl+N) asks for a name, a skin and a start: an empty room, a hall, a cross or a
maze. It writes `rooms/<name>.json` in the mod's folder and opens it.

## The grid

The grid is the map's 50 by 50 cells of 4 m, north up, as `rq.dungeon.grid` counts them: `x` from
the west, `z` from the south, 0 to 49. The gold square marks the game's own square, cells 10 to 39
each way: the game's rooms lie in it, and the top over the solid cells covers it. The mouse wheel
zooms on the mouse, the middle button (or Space with the left button) moves the view, and Home shows
the whole grid. The cell under the mouse is named at the top with its height and tile.

## Floor, tiles and heights

**Floor and tiles** paints with the brush: the skin's floor, one of its floor tiles, or solid. The
left button paints with the brush and the right button paints solid. **Cell**, **Line**, **Box** and
**Fill** (B, L, R and F) are how a press and a drag paint. Each tile shows in a colour of its own,
with its character in the cell. A tile laid in patches (the Castle's carpet, a forest's clearing)
gives each patch a border: two patches of one tile that touch need two characters, so **A second
patch** gives the brush's tile a new one.

**Heights** paints the floor's height in metres, 0 to 9, or a ramp's arrow, the way it rises. A
ramp runs from a flat floor behind it to a higher flat floor ahead of it, 2 m a cell at most, and
the cells of one arrow side by side are one ramp. Floor cells of two heights side by side with no
ramp between them are a ledge: a wall the party does not cross. The Castle's `stairs` tile is the
game's own stairs, painted on a ramp of two cells by two that rises up to 4 m, as the game's storeys
do. The skins with straight walls have heights (the Castle, Malgrid's three, the Building); the
natural skins keep their floor at 0 m.

## The markers

| Tool | What it places |
| --- | --- |
| **Start** | The cell the party starts on in the quest's first area, with the way it faces. |
| **Exits** | One exit a side, N, S, E or W: the cell of its warp. The party coming in through an exit starts on the cell beside it toward the room, outlined on the grid; it must be floor too. |
| **Spots** | Up to 25 cells for an area's counted objects (its enemies, chests, traps and achievements) and its objects at `"any"`. |
| **Wide spots** | Up to 5 cells in an open part of the room, for the objects at `"wide"` (a boss, a treasure). |

The left button places one and the right button takes it away. Each marker stands on flat floor
the start reaches.

## Props

![The Props tool on a meadow of the Field: a gravel path from the south, the house and the silo standing on the rise round it, the Field's cows, trees and fences scattered, and the props of the skin by where they stand](/map-editor/props.png)

**Props** lists the skin's props by where they stand:

- **Against a wall**, as the Castle's torches, windows and door: the left button puts the brush's
  prop against the wall nearest the mouse, and a drag slides it along the wall's face (its shift,
  -2 to 2 m). A door is two cells wide and needs a wall on both faces.
- **Standing on the floor**, as a cave's rocks or a forest's tufts of grass: where the mouse points
  in its cell, with its offset from the cell's middle (-6 to 6 m each way, so a rock may stand in
  the rock behind a wall), its size and its turn.
- **On the top**, the forests' trees, the Field's fences, cows, house and silo: in a solid cell of
  the game's square, on the top over the floor (2 m up in the forests).

The left button also picks a prop and drags it; the right button takes it away. The prop picked has
its settings under the list, and Delete takes it away. **Scatter the skin's props**, in a skin that
scatters some (the natural skins' rocks, grass and trees), turns that off for a room whose props
are all placed by hand. A skin changed takes away the props it does not have (Undo puts them back).

## Rough walls

The eight natural skins (the Cave's, the Water Cave's, the Snow's, the Forest's, the Field's, the
Burning Forest's, the Waterside's and the Mountain's) have rough walls, as the game's caves and
forests do: each corner of the floor's outline moved into the rock and along the wall by an amount
of its own, drawn from its place, so a layout always gives the same room. **Rough walls** shows each
corner as RQ MOD drew it, three points a corner: the wall's foot, where the floor ends (on a gold
line round the floor), its middle and its top.

![The Rough walls tool on a cave: the outline's corners on the grid, one placed by hand with its numbers under the list, and the cave RQ MOD builds from it, slanted](/map-editor/walls.png)

- The left button takes a point and drags it; the right puts its corner back as RQ MOD draws it.
  A corner placed by hand is filled, and its numbers (into the rock and along the wall, for each
  point) show under the list. A point stays within what RQ MOD takes: within its reach (up to 3 m
  into the rock), inside the game's square, the foot no further into the floor than 0.6 m, each
  point at least as far into the rock as the one under it.
- **Variation** is how far the walls stray from the cells' sides: 1 as the game's, 0 straight on
  them (the room its cells and nothing more), 2 twice the game's.
- **Draw** is another draw of the same cells (the walls, the scattered props, the patches on the
  floor), and **Another draw** the next one.
- **Put them all back** forgets the corners placed by hand.

Whether the walls fold round a corner is RQ MOD's to say, with its cell, at the next check. Until a
change RQ MOD builds, the corners stay as it last drew them, faded.

## The 3D view, and the game's rooms

The 3D view draws the room RQ MOD builds from the layout, with the game's pictures from your copy,
and builds it again after each stroke. When a stroke leaves a layout RQ MOD cannot build, the last
room stays, and the line under the view says why. **From above** looks down with north at the top,
**Slanted** from the south-west, and **Map camera** as the game's camera looks at the party on the
start. In the view the left button turns it, the right button moves it, the wheel goes closer and a
double click goes back. **Cells** tints the floor cells (green where the start reaches them, orange
where it does not), **Markers** shows the markers, **Walk mesh** where the party walks, and **Rance**
the party's figure on the start, for the size. F2 goes from Grid to Grid and 3D to 3D.

The list under the skin puts one of the game's 10 rooms of the skin's tileset under the grid, its
floor outlined: to trace it, or to measure a room against the game's. It is read from your game's
files and never written into the layout.

## Problems

After each change the editor builds and checks the room as RQ MOD does when the mod calls
`rq.dungeon.room`, with RQ MOD's own builder, so its problems are the game's, in the game's words.
Each is listed under the grid with its cell marked; a click on one shows its cell. A layout with an
error does not load in the game: the call raises that error. The notes (a room with no exit, floor
the start does not reach) load, but may not be what you meant.

## In the game

**The room**, at the bottom right, gives the line that hands the room to the game. Call
`rq.dungeon.room` at the mod's top level, before the quest that uses the room, and give an area
that `room`:

```lua
rq.dungeon.room({ id = "my-mod:hall", layout = "rooms/hall.json" })

rq.quests.define({
  id = "my-mod:hall_quest",
  name = "The Hall",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CASTLE,
    groups = { 47 },
    areas = {
      [6] = { exits = "S", room = "my-mod:hall", enemies = 2, objects = {
        { kind = "custom", id = "my-mod:hall_throne", spot = "wide", keep = true, run = function() return "clear" end },
      } },
      [10] = { exits = "N" },
    },
  },
})
```

![The hall in the game: the party on the carpet, the stairs up to the dais and the torch-lit walls](/map-editor/game.png)

- An area on the room has only the exits the layout gives; the quest's tileset gives the area its
  music, its fight background and its enemy groups.
- The layout is read, built and checked at the call, in a few milliseconds; its problems are in the
  error, every one in `logs\rqmod.log`. The room is built again at each entry into one of its areas,
  inside the game's own load: 5 to 35 ms, as a game room of its size costs. Nothing is done each
  frame.
- The call's `start`, `exits`, `spots` and `wide` take the place of the layout's markers, so one
  layout can serve several areas. Links, stairs to another area and floors work on it as on any
  room ([Quests of your own](./new-quests#links-stairs-and-doors)).
- `rq.image.texture` on a skin's picture shows on its rooms as on the game's, for a room in new
  colours ([A monster in new colours](./model-textures)).

## Playing it in the game

Start the game with RQ MOD, with the mod in its `mods` folder, and load a save. The pill beside
**Play** says what the editor sees: the game not running, the mod not loaded, or the game ready.

- **Play** (F5) saves the layout and, from the hub, plays it in the game: RQ MOD builds the room as
  the mod's `rq.dungeon.room` would and plays it on a quest of its own, never on the quest list.
  Each exit leads back into the room, and no random fight comes. **F6** plays it with the party on
  the cell under the mouse, on the grid or in the 3D view.
- On that quest's map, **Play again** (F5 or F6) builds the room again from the file as saved and
  walks the party into it: change the room, then try it where you stand.
- **Stop** (Shift+F5) ends the play, back to the hub. Give Up on the map does the same.

The play leaves nothing in the save: the game writes no save while it plays, and the money, the
items, the EXP and the quests are as they were. Play is `rqmod-ctl playroom`
([Trying a room in the game](./new-quests#trying-a-room-in-the-game)).

## The skins

| Skin | The game's tileset | Walls | Floor tiles | Props |
| --- | --- | --- | --- | --- |
| `castle` | Castle | straight, heights | `stone`, `slabs`, `bricks`, `inlay`, `carpet`, `stairs` | `torch`, `window`, `door` |
| `malgrid`, `malgrid-x`, `malgrid-x-deep` | Malgrid's three, one look in three colours | straight, heights | `plates`, `plate`, `dark-plate`, `flagstone` | `pillar`, `door` |
| `building` | Building | straight, heights | `tiles`, `star`, `tiles-1` to `tiles-7`, `cracked`, `chipped` | `plant`, `poster`, and on the wall `door`, `double-door`, `shutter`, `half-shutter`, `graffiti-1` to `graffiti-3` |
| `cave` | Cave | rough | `ground`, `grey`, `grey-1`, `grey-2`, `earth`, `stones` | `rock` |
| `water-cave` | Water Cave, under its water | rough | `sand`, `smooth-sand`, `dark-sand`, `earth`, `cobbles` | `rock`, `waterweed`, `grass` |
| `snow` | Snow, with its sky | rough | `snow`, `smooth-snow`, `drift` | `rock`, `tree` |
| `forest` | Forest, with its sky | rough, 2 m high | `grass`, `lawn`, `clearing`, `grassy-earth`, `earth` | `rock`, `grass`, `flower`, `stump`; `tree` on the top |
| `field` | Field, with its sky | rough, 2 m high | the Forest's and `gravel` | the Forest's; `tree-2`, `fence`, `cow`, `house`, `silo` on the top |
| `burning-forest` | Burning Forest, under its fire | rough, 2 m high | the Forest's | the Forest's and `burnt-tree` |
| `waterside` | Waterside: a stream between banks | rough, 3 m high | `bed`, `earth`, `grassy-earth`, `lawn`, `clearing` | `rock`, `grass`, `lotus`, `firefly`, `firefly-2`, `pile`; `daffodils`, `tree`, `tree-2` on the top |
| `mountain` | Mountain: a plateau in the sky | cliffs where the solid cells reach the square's edge, rock where the floor closes them in | `grass`, `lawn`, `clearing`, `earth`, `trodden` | `rock`, `grass`, `stump`, `fence`, `tree` |

The first floor tile of each is its default, the layout's `.`. The natural skins scatter their
standing props (rocks, weeds, grass, trees) over the floor and the top, none on a marker's cell or
beside an exit. `rq.dungeon.skins()` lists the 13 with their tiles and props, and whether your copy
of the game has each one's files ([`rq.dungeon.skins`](../reference/api/rq.dungeon.md#rqdungeonskins)).

## A skin of your own

A skin file is a JSON file in the mod's folder that takes one of the 13 as its **base** and keeps
its rules (its walls, straight or rough, its heights, its light, what it scatters, its water and
sky) while drawing the room with the mod's own picture and props. A layout names it by its path in
the place of a skin's name: `"skin": "skins/crypt.json"`.

The mod template has a starter skin to begin from:

- **`skins/starter.json`**, on the Castle's rules: its floor tiles `floor`, `slabs`, `chequer` and
  the Castle's `stairs`; its walls, top and skirt; the Castle's window and door kept, its torch
  taken away; and two props of its own, a lamp against a wall that lights the floor round it, and a
  crate standing in a cell.
- **`skins/starter.png`**, its picture: 512 by 512 pixels in 4 by 4 squares of 128, each square
  showing its number and the part it draws (`floors.slabs`, `walls.left`). Paint over the squares;
  six are free for more floor tiles.
- **`skins/starter-props.glb`**, its props, exported from `models/skin-starter.blend` (Blender 4.2
  or newer): its collection **Props** is what is exported, with the settings RQ MOD reads; the
  collection **Guides** holds a wall, a cell and Rance's size, never exported.

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/skin.schema.json",
  "base": "castle",
  "picture": "starter.png",
  "grid": [4, 4],
  "floors": {
    "floor": [0, 0],
    "slabs": [1, 0],
    "chequer": { "pattern": "checker", "at": [2, 0], "second": [3, 0] },
    "stairs": { "pattern": "stairs" }
  },
  "walls": { "middle": [0, 1], "left": [1, 1], "right": [2, 1], "one": [3, 1] },
  "top": [0, 2],
  "skirt": [1, 2],
  "props": {
    "lamp": { "model": "starter-props.glb", "mesh": "lamp", "stands": "wall", "light": true },
    "crate": { "model": "starter-props.glb", "mesh": "crate", "stands": "floor", "shade": 0.8 },
    "torch": false
  }
}
```

- **The picture** is a PNG beside the skin file, cut into `grid` squares of one size. Each part
  names its square by `[column, row]`, from the top left.
- **`floors`** are the floor tiles by name, the first the default. A tile is one square, or a
  pattern as the base's tiles are laid: `"checker"` (two squares in turn), `"patches"` (a
  nine-patch with a border), `"mix"` (squares mixed by weight), `"large"` (2 by 2 squares as one
  picture), or `"stairs"` (the base's stairs).
- **`walls`**, **`top`**, **`skirt`**: the squares the walls, the top over the solid cells and the
  skirt round it are drawn with; `light` sets the light map's colours.
- **`props`**: the base's props are kept unless named. `false` takes one away; a node of a glTF file
  beside the skin file puts a prop of the mod's own in its place or adds one: `"wall"` (its back on
  the wall), `"floor"` (standing in a cell) or `"top"` (on the top of a solid cell). Up to 16 props
  in a skin. They are drawn as the game draws its props, still and unlit: bake their light into
  their colours, as a room made in Blender does.

![RQ Map Editor on a room in the starter skin: its floor tiles from the mod's skin file in the list, and the room drawn in the starter's picture, each square showing its number and name](/map-editor/skin.png)

The editor lists the mod's skin files after RQ MOD's 13 in its Skin list, and its tools take their
floor tiles and props. A skin file RQ MOD refuses is greyed, its reason under the mouse. Rance
Browser's **3D models** tab opens a skin file alone and draws it in a room of samples, each floor
tile and each prop, with the squares of its picture each part is drawn with outlined and named:

![Rance Browser on the starter skin file: the room of samples, and on the right its base, picture, floor tiles and props, with the squares of its picture it draws with](/map-editor/skin-browser.png)

Each problem of a skin file is an error naming the file and the key. The keys are in the docs'
schema, `skin.schema.json`: `"$schema"` in the file gives an editor such as VS Code its keys and
their checks.

## The layout file

The editor writes every layout in one form, so a change moves only the lines it changes: RQ MOD's
keys in order, a row of cells a line, from the first floor row to the last with a solid row round
them. A layout written by hand or by another program opens as it is and is saved as the same room.

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/room.schema.json",
  "skin": "castle",
  "at": [21, 30],
  "cells": [
    "##########",
    "##.iiii.##",
    "#...ss...#",
    "#...ss...#",
    "#...cc...#",
    "#...cc...#",
    "####bb####",
    "##########"
  ],
  "levels": [
    "##########",
    "##222222##",
    "#000^^000#",
    "#000^^000#",
    "#00000000#",
    "#00000000#",
    "####00####",
    "##########"
  ],
  "tiles": { "i": "inlay", "s": "stairs", "c": "carpet", "b": "bricks" },
  "props": [
    { "kind": "door", "at": [25, 29], "face": "N", "shift": 2 },
    { "kind": "torch", "at": [22, 26], "face": "W" },
    { "kind": "torch", "at": [29, 26], "face": "E" }
  ],
  "start": [25, 26, "N"],
  "exits": { "S": [25, 24] },
  "spots": [[22, 25], [29, 25], [23, 29]],
  "wide": [[26, 29]]
}
```

A small hall: a carpet up to the Castle's stairs, a dais 2 m up with the door behind it, and a
torch on each side. `cells` are the rows from north to south, one character a cell: `#` solid, `.`
the skin's default floor, or a character `tiles` names. `at` is the cell of the first row's first
character. `levels` gives each floor cell its height or a ramp's arrow (`^` north, `>` east, `v`
south, `<` west). A natural skin takes `scatter`, `rough`, `seed` and
`corners`, which the editor's Props and Rough walls tools write. `"$schema"` gives an editor the
keys, the skins and their tiles and props; the reference has every rule:
[`rq.RoomDef`](../reference/types/rq.RoomDef.md)'s `layout`.

## Export for Blender

**Export for Blender...**, under **The room**, writes the room RQ MOD builds from the layout as a
`.glb`, with its walk mesh and its markers as empties named as a room's file names them (`start.N`,
`exit.E`, `spot01`): open it in Blender to model a room of your own on its cells and heights
([A room of your own](./mod-rooms#from-a-game-room)). The file holds the game's own pictures, read
from your copy: it is for your own work, and says so in its properties. Put pictures of your own
in their place before your room goes into a mod.

## What RQ MOD refuses, and what it notes

A layout is refused, with its row, column and cell, when RQ MOD cannot build it or the party could
not walk it:

- not JSON, a key a layout does not have, a skin RQ MOD does not have, a tile or prop the skin does
  not have;
- rows of different lengths, more than 50, a character that is no cell, no floor cell;
- a ramp that does not run from a flat floor to a higher one, or rises more than 2 m a cell; stairs
  not on a ramp of two cells by two; a height in a natural skin;
- a prop on a solid cell or a ramp, against a side with no wall, a wall's prop with no face, more
  than 1024 props;
- no start, a marker on a solid cell, a ramp or a cell the start does not reach (a ledge stops the
  party), an exit whose arrival is not floor, two markers on one cell, more than 25 spots or 5 wide
  spots;
- a corner placed by hand off the floor's outline, past its reach, or at which the walls fold.

The notes: no exit, floor the start does not reach, and a prop left out when your copy of the game
lacks its stock room.

## On the command line

```
rq-map-editor.exe --check --game "D:\Games\Rance Quest Magnum" --mod my-mod --strict
rq-map-editor.exe --format rooms\hall.json
```

`--check` builds and checks each layout of a mod (`--mod`), of all the game's mods, or of a folder
(`--dir`) as RQ MOD does, and prints each one's problems (`--out` writes them as JSON). It exits 3
when RQ MOD would refuse one, and with `--strict` also when one has a note, for a check before you
share a mod. `--format` writes files in the editor's form, and `--shot` draws the window into a PNG,
as for this page. The editor's
[README](https://github.com/RQ-Modding/rq-map-editor#on-the-command-line) lists them all.

## Keys

| Key | |
| --- | --- |
| Ctrl+S | Save |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+N | New room |
| B, L, R, F | Paint a cell, a line, a box, a fill |
| Home | The whole grid |
| Space with the left button, the middle button | Move the grid |
| F2 | Grid, Grid and 3D, 3D |
| Delete | Take the prop picked away, or put the corner chosen back as RQ MOD draws it |
| Escape | Let the prop or corner go |
| F5, F6, Shift+F5 | Play, Play from the cell under the mouse, Stop, in the game |

## Things to know

- **What a mod ships** is its layouts, and a skin of its own's files: its JSON, its picture and its
  props' `.glb`. The game's pictures and props are read from the player's copy each time a room is
  built, never copied into the mod.
- **A skin's look** comes from the game's own rooms of its tileset, measured on each one's ten stock
  rooms; a built room sits beside the game's. The natural skins' rough walls and their light are
  drawn by RQ MOD's code on the game's numbers, never the same as a designer's hand.

The reference has every rule and error: [`rq.dungeon.room`](../reference/api/rq.dungeon.md#rqdungeonroom),
[`rq.RoomDef`](../reference/types/rq.RoomDef.md) and [`rq.dungeon.skins`](../reference/api/rq.dungeon.md#rqdungeonskins).
