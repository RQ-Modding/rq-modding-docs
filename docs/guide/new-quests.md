# Quests of your own

Since loader 2.41.0 a mod can add quests to the quest list ([`rq.quests.define`](../reference/api/rq.quests.md)):
a story, a quest of fights, a menu, a chain of quests. Since 2.42.0 a quest can also have a map,
built from the game's own rooms ([A quest with a map](#a-quest-with-a-map)), and since 2.74.0 from
rooms of the mod's own ([A room of your own](#a-room-of-your-own)). The player takes one from the
list as a game quest, with the autosave and the try counted, and the game's result screen ends it.
Each example on this page is a whole `init.lua`; set `loader` to `2.41.0` in its `mod.json`,
`2.42.0` for a map, or `2.74.0` for a room of your own.

## A story quest

`run(q)` is the quest's script. It runs when the quest starts, in place of a game quest's own, and
may wait as long as it likes: scenes, fights, choices, dialogs. What it returns ends the quest.

```lua
rq.item.define({ id = "mymod:lotion", name = "Dancer's Lotion", price = 200, info = "It smells of roses." })

rq.quests.define({
  id = "mymod:lotion_quest",
  name = "The Lost Lotion",
  text = { "A dancer lost her lotion in the bathhouse.", "She will pay well to get it back." },
  place = "Copan Empire",
  fame = 5,
  open = true,
  run = function(q)
    local pick = rq.scene.play(function(s)
      s.narrate("The bathhouse is quiet. Two doors lead on.")
      return s.choice({ "The steam room", "The cold pool" })
    end)
    if pick == 2 then
      rq.scene.play(function(s) s.narrate("Only cold water here. Nothing to find.") end)
      return "abandon"
    end
    rq.scene.play(function(s) s.narrate("A small bottle shines on the bench.") end)
    rq.item.give("mymod:lotion", { place = "quest" })
    return "clear"
  end,
})
```

`run` returns how the quest ends, and the game takes it from there:

| `run` returns | The game |
| --- | --- |
| `"clear"`, or nothing | The success screen: the fame, the quest storage's items appraised, the clear counted, the quest shown as cleared. |
| `"fail"` | The failure screen, as when the party loses. |
| `"abandon"` | Given up: the quest storage's items are lost. |
| `"escape"` | Given up with the items kept, as with the escape device. |

The story can also live in a scene file, with the quest's end written in it: see
[A quest's run](scenes.md#a-quests-run) in the Scenes guide.

An error in `run` is written to the log and gives the quest up. `q` holds the quest's `id`, its
number `no`, its `tries` (this one included) and `clears`, and `first` while it was never cleared.

A cleared quest stays in the list and can be taken again. A quest with no fights gives its fame on
its first clear only; one with `fights = true` gives half of it again after each clear, as the
game's quests do.

## An arena

`fights = true` puts the list's battle mark on the quest. A fight from `run` is a fight of the
game's own (`rq.battle.start`), and a loss can end the quest as a failure.

```lua
local ROACH = rq.ids.monster.COCKROACH

rq.quests.define({
  id = "mymod:arena",
  name = "The Roach Pit",
  text = "Three fights in a row.\nNo rest between them.",
  place = "Rance Castle",
  fights = true,
  difficulty = 10,
  fame = 30,
  open = true,
  run = function(q)
    for round = 1, 3 do
      rq.scene.play(function(s) s.narrate("Round " .. round .. "!") end)
      local result = rq.battle.start({ enemies = { ROACH, ROACH, ROACH }, exp = 200 * round })
      if result ~= "won" then return "fail" end
    end
    return "clear"
  end,
})
```

After a lost fight the fallen are out of the party when the quest ends, so the player picks a party
again before the next try.

## A menu

A quest can be a place the player visits: a choice in a loop, left when the player says so. With
no fights it shows no mark, as the game's own menus.

```lua
rq.quests.define({
  id = "mymod:fortune",
  name = "The Fortune Teller",
  text = "She reads your future for 100 gold.",
  place = "Cidade",
  open = true,
  run = function(q)
    while true do
      local pick = rq.scene.play(function(s)
        s.narrate("\"Well, traveller?\"")
        return s.choice({ "Read my future (100 G)", "Leave" })
      end)
      if pick ~= 1 then return "clear" end
      if rq.game.gold() < 100 then
        rq.scene.play(function(s) s.narrate("\"Come back with money.\"") end)
      else
        rq.game.add_gold(-100)
        rq.scene.play(function(s) s.narrate("\"I see... a great many cockroaches.\"") end)
      end
    end
  end,
})
```

## A chain

A quest starts locked (`open` left out). `after` opens it when another quest is cleared, by its
number or its id; the victory screen lists it with the game's new quests. `rq.quests.unlock(id)`
opens one from anywhere in the mod.

```lua
rq.quests.define({
  id = "mymod:lotion_thanks",
  name = "The Dancer's Thanks",
  text = "She has something for you.",
  after = "mymod:lotion_quest",
  run = function(q)
    rq.scene.play(function(s) s.narrate("She hands you a small purse.") end)
    rq.game.add_gold(500)
  end,
})
```

Conditions to take part work as on a game quest (`conditions`, as
[`rq.quests.edit`](quests-maps.md#changing-a-quest) takes them), and so does a condition of the
mod's own, which greys Take with its text until it is met:

```lua
rq.quests.define({
  id = "mymod:night_watch",
  name = "Night Watch",
  conditions = { { kind = "party_max", count = 2 } },
  condition = { text = "Needs the watchman's key", ok = function() return rq.store.get("key") == true end },
  open = true,
  run = function(q) return "clear" end,
})
```

## A quest with a map

`map` gives the quest a dungeon of the game's rooms. The list shows the map mark, and the player
walks it as a game quest's: the areas, the warps between them, random fights, the placed enemies,
chests, traps and achievements, the map panel and the area map. Each area is one of the game's stock
rooms in one of its tilesets, one of its fixed maps, or a room of the mod's own from a 3D file
([A room of your own](#a-room-of-your-own), 2.74.0).

```lua
rq.quests.define({
  id = "mymod:old_mine",
  name = "The Old Mine",
  text = { "Something glitters at the bottom of the mine.", "Bring it back." },
  place = "Leazas",
  difficulty = 8,
  fame = 40,
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    name = "Old Mine",
    gold = 60,
    loot = "B",
    groups = { 47, 49 },
    traps = { shroom = 3, shock = 2, pit = 1 },
    areas = {
      [1] = { exits = "E", enemies = 2, chests = 1 },
      [2] = { exits = "WS", enemies = 3, traps = 2, feats = 1 },
      [6] = { exits = "N", chests = 2, objects = {
        { kind = "custom", id = "mymod:glitter", look = "event-3", spot = "wide", run = function(ctx)
          rq.scene.play(function(s) s.narrate("A vein of gold. Enough for the whole guild.") end)
          return "clear"
        end },
      } },
    },
  },
})
```

The areas sit on the game's 4 by 4 grid: area 1 at the north-west, 4 at the north-east, 16 at the
south-east. An exit `E` leads to the next area (+1), `W` to the one before (−1), `S` to the one
below (+4) and `N` to the one above (−4). Each passage needs both sides: area 1's `E` and area 2's
`W`. `define` refuses a map whose exits lead off the grid or to an area with no way back, and an
area the party cannot reach from the first one. An exit may also lead elsewhere, and stairs and a
lever may move the party to any area ([Links, stairs and doors](#links-stairs-and-doors), 2.74.0).

The map's settings are the quest's; an area may give its own `tileset`, `name`, `gold`, `loot`,
`music`, `background` and `groups`:

| Field | What it sets |
| --- | --- |
| `tileset` | The rooms' look, the fight background and the music (`rq.ids.map_kind`, [the table below](#the-tilesets-and-the-rooms)). |
| `name` | The name on the map panel. |
| `gold` | A fight's gold. Default 50. |
| `loot` | What the chests hold: `"C"`, `"B"`, `"A"` (equipment of that rank), `"C+"`, `"B+"`, `"A+"` (with an item bonus), `"A++"` (rank A with a superior item). Left out: by Rance's level. The appraisal fee follows. |
| `music`, `background` | The map's music and the fight background, when not the tileset's. |
| `traps` | The weights, 0 to 10, of `shroom`, `shock`, `alarm` and `pit` (all 0: every trap is a shock). |
| `groups` | The enemy groups of the random fights and the placed enemies: the game's numbers or a mod's group ids ([Monsters and enemy groups](monsters.md)). |
| `bonuses` | The quest bonuses' goals: `feats`, `enemies`, `level_ups`. |
| `start` | The first area. Default: the lowest one. |
| `chatter` | `false` holds back the party's lines after new areas. |

An area's `enemies`, `chests`, `traps` and `feats` are counts, placed on spots the game draws as for
its own quests. `chests` follows the game's own draw too: each one is a red chest half the time and
nothing the other half, so `chests = 2` gives one red chest on average. A chest that must be there
goes in `objects`. `objects` is a list for anything more: one of the game's objects (`kind` as
[`rq.dungeon.place`](quests-maps.md#objects-on-a-map) names them) with a `spot` (`"any"`, `"wide"`
or a cell `{ x, z }`) and a chest's `item`, or an object of the mod's own (`kind = "custom"`) with an
`id`, a `look`, `keep` and `run(ctx)`. They are placed on the area's first entry in each run. A
`look` of the mod's own ([`rq.dungeon.look`](quests-maps.md#objects-on-a-map), 2.73.0) is made
before the quest is defined, as `define` checks each object's look.

A custom object's `run` is called when the party steps on it, as an
[`rq.dungeon.on_object`](quests-maps.md#an-object-of-your-own) function. It returns nothing to go on,
or how the quest ends: `"clear"`, `"fail"`, `"abandon"` or `"escape"`, as `run` does on a quest with
no map. There is no goal of the loader's own: an object ends the quest.

`run` is the prologue on a quest with a map. It runs before the first area, and returning nothing
goes on to the map; a result ends the quest there. Left out, the quest goes straight to the map.

## A boss at the end

The boss stands on the room's wide spot, the open middle of a large room. Its fight is a game fight
with the boss's rules (no escape, the boss music), and a loss ends the quest as a failure.

```lua
rq.monster.group({ id = "mymod:queen", lineups = { { 0, rq.ids.monster.COCKROACH, 0 } } })

rq.quests.define({
  id = "mymod:roach_queen",
  name = "The Roach Queen",
  text = "She rules the cellar.",
  place = "Rance Castle",
  open = true,
  map = {
    tileset = rq.ids.map_kind.BUILDING,
    groups = { 47 },
    bonuses = { enemies = 3 },
    areas = {
      [1] = { exits = "S", enemies = 3 },
      [5] = { exits = "N", room = 203, objects = {
        { kind = "custom", id = "mymod:queen_throne", look = "event-4", spot = "wide", run = function(ctx)
          if rq.battle.start({ group = "mymod:queen", boss = true }) ~= "won" then return "fail" end
          rq.quests.set_run({ progress = 90 })
        end },
        { kind = "custom", id = "mymod:cellar_door", look = "event", keep = true, run = function(ctx)
          return "clear"
        end },
        { kind = "escape" },
      } },
    },
  },
})
```

The queen's object goes after her fight (`keep` left out); the door stays (`keep = true`) and ends
the quest when the party chooses. `set_run`'s `progress` is the percent on the map panel.

## A room of your choice

`room` picks one of the tileset's stock rooms in place of the game's draw, and `fixed` one of the
game's fixed maps, with its own look and layout (its exits must be among the fixed map's). A chest's
`item` holds a given item, the mod's own among them.

```lua
rq.item.define({ id = "mymod:old_key", name = "Old Key", type = "item", price = 10, info = "It opens something." })

rq.quests.define({
  id = "mymod:key_room",
  name = "The Key Room",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CASTLE,
    groups = { 47 },
    areas = {
      [1] = { exits = "E", room = 1 },
      [2] = { exits = "W", room = 302, objects = {
        { kind = "red-chest", item = "mymod:old_key" },
        { kind = "custom", id = "mymod:key_room_exit", keep = true, run = function() return "clear" end },
      } },
    },
  },
})
```

The item found goes into the quest storage, and it may be unidentified, as any chest's item (the
game identifies a set item 1 time in 3). Then the player pays the appraisal fee at the end to keep
it: Finish discards what is not identified. A red chest can
also explode and lose it. Give an item that must not be lost with `rq.item.give` from the object
that ends the quest.

## A room of your own

`rq.dungeon.room` (2.74.0) makes a room of the mod's own from a glTF file in its folder, and an area
plays on it when its `room` is the room's id. The file holds the room as it is drawn, its **walk
mesh** (the floor the party walks on, never drawn) and its **markers**: the cells the party starts
on, the exits' warps and the area's objects. Make it in Blender, or start from a game room exported
by [Rance Browser](file-browser.md) ([From a game room](#from-a-game-room)).

### In Blender

A room is 50 by 50 cells of 4 m, as `rq.dungeon.grid` counts them (`x` from the west, `z` from the
south, 0 to 49). In Blender it lies from 0 to 200 m on X (west to east) and on Y (south to north),
cell `{ x, z }` from X = 4x to 4x + 4 and Y = 4z to 4z + 4, and its floor lies above 0 m.

- **The walk mesh** is the object named `walk` (or `collision`, the game's name for it), its faces
  turned up. The game finds the party's height on it, keeps them inside its edges and finds paths
  across it, and a cell is floor when its middle is over one of its triangles
  ([Walk mesh](learning-3d.md#walk-mesh)). Stairs and ramps are a slope of the walk mesh under the
  steps as they are drawn.
- **The room as it is drawn** is every other mesh, with its materials and pictures as for
  [a model of your own](mod-models.md). It has no outline, as the game's rooms.
- **The markers** are empties (**Add**, **Empty**, **Plain Axes**), each on the cell under it, by
  their names:

| Empty | What it marks |
| --- | --- |
| `start` | The cell the party starts on in the quest's first area, facing south; `start.N`, `start.E`, `start.S` or `start.W` for the way it faces. |
| `exit.N`, `exit.S`, `exit.E`, `exit.W` | The cell of each exit's warp. The party coming in through an exit starts on the cell beside its warp toward the room's middle, which must be floor too. |
| `spot.001`, `spot.002`... | Up to 25 cells for an area's counted objects (its enemies, chests, traps and achievements) and its objects at `"any"`, in the order of their names. |
| `wide.001`... | Up to 5 cells in an open part of the room, for the objects at `"wide"` (a boss, a treasure). |

Export it with **File**, **Export**, **glTF 2.0**, as glTF Binary (`.glb`) into the mod's folder:
the exporter's settings as they are do, and Blender's **.001** after a name is fine. Blender splits
the walk mesh's points at its sharp edges and seams, and the party crosses from one triangle to the
next only where they share points, so RQ MOD welds the points closer than a millimetre into one.

```lua
-- rooms/crypt.glb, made in Blender: its walk mesh named walk; its empties start, exit.E,
-- spot.001 to spot.006 and wide.001.
rq.dungeon.room({ id = "mymod:crypt", file = "rooms/crypt.glb" })

rq.quests.define({
  id = "mymod:crypt_quest",
  name = "The Crypt",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    groups = { 47 },
    areas = {
      [1] = { exits = "E", room = "mymod:crypt", enemies = 2, objects = {
        { kind = "custom", id = "mymod:crypt_altar", spot = "wide", keep = true, run = function() return "clear" end },
      } },
      [2] = { exits = "W" },
    },
  },
})
```

The tileset still gives the area its music, its fight background and its groups, and an area on the
room may have only the exits the room gives.

The file is read and checked when `rq.dungeon.room` is called, with its problems in the error and
every one in `logs\rqmod.log` with the notes, so call it at the mod's top level, before the quest
that uses the room. It is refused when the game could not walk on it:

- a walk triangle facing down (in Blender, **Mesh**, **Normals**, **Flip**) or standing steeper than
  85 degrees (a wall is not floor);
- a walk point outside the room's square, or at or under 0 m: the game takes a height of 0 or less
  as no floor, so raise the room;
- two walk triangles over each other (one floor at each point);
- no start, two starts or two exits on one side, a marker outside the room's square, two markers on
  one cell, more than 25 spots or 5 wide spots;
- a marker off the floor, or one the party cannot reach from the start across the walk mesh's edges;
  an exit whose arrival cell is not floor or not reached.

The notes say what loads but may not be meant: floor the start does not reach, a room with no exit,
an empty named almost as a marker (`Start-North` marks nothing), a mesh named as one, a room that
draws more than 50,000 triangles (the game's largest draws 28,268), the animations left out (a room
does not move). `rq.dungeon.rooms()` lists the rooms the mods made, with each one's floor cells, and
`rq.dungeon.grid` (or `rqmod-ctl grid`) shows the floor on the map. On the map, `room` in
`rq.dungeon.info()`, in `rq.dungeon.on_area`'s ctx and in the area's `setup` is the id of the mod's
room the area plays on (nil on the game's rooms).

### Check it in Rance Browser

[Rance Browser](file-browser.md)'s 3D models tab shows a room before the game does: **Open a model
file** (or drop the `.glb` on the window) and it reads the file as RQ MOD does, a file in a folder
named `rooms` or with a walk mesh as a room. It draws the floor cells (green where the start
reaches them, orange where it does not) and the markers on their cells: the start's arrow, the
exits' letters with a dot on the cell the party arrives on, the spots' numbers and the wide spots'
rings, with Rance on the start for the size. **From above** looks down with north at the top, and
**Map camera** looks as the game's camera does on the party at the start. The mouse names the cell
under it. On the right are the errors and notes `rq.dungeon.room` would give, the walk mesh's
points welded, each marker's cell and the call's line. Each export from Blender is read again.

From a script, `--check-model` with `--room` prints the same and ends with 3 when RQ MOD would
refuse the room:

```
rance-browser.exe --check-model rooms\crypt.glb --room
rance-browser.exe --shot 3d crypt.png --model rooms\crypt.glb --room
rance-browser.exe --shot 3d crypt-map.png --model rooms\crypt.glb --map-camera
```

### From a game room

A game room exported by Rance Browser from its 3D tab has its walk mesh (`collision`) and no
markers, as the game gives its rooms' cells in its code. Give them in the call, or open the file in
Blender and add the empties. Opened in the 3D tab, the export shows its floor cells, and its line
has a start on the floor cell nearest the middle of the floor; the mouse names each cell to give.
In the list, a game room has the line of an area played on the game's own room, as a quest's map
takes it: a stock room's `tileset` and `room` (`mapA_news01` is the Cave's room 201), or a fixed
map's `fixed`. The call's `start`, `exits` (each side alone, `false` for none on that
side), `spots` and `wide` take the place of the file's markers:

```lua
-- The game's mapA_news01, exported by Rance Browser into the mod's rooms folder, with its cells.
rq.dungeon.room({
  id = "mymod:hall", file = "rooms/hall.glb",
  start = { x = 26, z = 25, facing = "S" },
  exits = { N = { 29, 36 }, S = { 23, 13 }, E = { 36, 24 }, W = { 13, 29 } },
  spots = { { 24, 15 }, { 25, 17 }, { 28, 18 }, { 27, 20 }, { 30, 22 }, { 32, 23 } },
  wide = { { 22, 25 } },
})

rq.quests.define({
  id = "mymod:hall_quest",
  name = "The Hall",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    groups = { 47 },
    areas = {
      [1] = { exits = "E", room = "mymod:hall", enemies = 2 },
      [2] = { exits = "W", objects = {
        { kind = "custom", id = "mymod:hall_exit", keep = true, run = function() return "clear" end },
      } },
    },
  },
})
```

Of the game's 275 rooms, 265 can be given back as they are; the other 10 have walk triangles facing
down or walk points at or under 0 m, which the error names. A game room belongs to AliceSoft, as a game
model does: try a quest on one and measure your room against it, and ship a room of your own.

## A lever

`setup(ctx)` runs at each entry to an area, after the game's own setup: for what the fields do not
say. Here a lever opens the way south, with `rq.quests.set_run`'s `no_warp` (the warps refused):

```lua
local pulled = false

local function gate(ctx)
  rq.quests.set_run({ no_warp = { south = ctx.area == 5 and not pulled } })
end

rq.quests.define({
  id = "mymod:lever",
  name = "The Sunken Gate",
  open = true,
  map = {
    tileset = rq.ids.map_kind.WATER_CAVE,
    groups = { 47 },
    areas = {
      [1] = { exits = "S", setup = gate },
      [5] = { exits = "NS", setup = gate, objects = {
        { kind = "custom", id = "mymod:lever_handle", look = "event-3", keep = true, run = function(ctx)
          if pulled then return end
          pulled = true
          rq.quests.set_run({ no_warp = { south = false } })
          rq.scene.play(function(s) s.narrate("Somewhere below, a gate grinds open.") end)
        end },
      } },
      [9] = { exits = "N", setup = gate, chests = 3, objects = {
        { kind = "custom", id = "mymod:lever_exit", keep = true, run = function() return "clear" end },
      } },
    },
  },
  run = function(q)
    pulled = false
  end,
})
```

`ctx` holds the quest's `id` and number `quest`, the `area`, its `row` and `col`, and `first`, true
on the area's first entry in the run. A local such as `pulled` lasts while the game runs; for a
state that must survive a save on the map, keep it in [`rq.savedata`](save-data.md).

## Links, stairs and doors

Since 2.74.0 a map's areas need not be joined only by neighbours on the grid. Three ways move the
party anywhere on the map:

- **A link**, an exit that leads to another area than its neighbour, also an exit on the grid's
  edge. The party walks into it as into any exit.
- **Stairs**, an object of kind `"stairs"` with `to`, touched as an exit is.
- **`rq.dungeon.go`**, from an object's function (a door, a lever, a trapdoor) or from a job while
  the party walks the map.

```lua
rq.quests.define({
  id = "mymod:tower",
  name = "The Crooked Tower",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    groups = { 47 },
    start = 6,
    areas = {
      -- the east exit leads to area 11, the party arriving by its north exit
      [6] = { exits = "EW", links = { E = { area = 11, at = "N" } }, objects = {
        { kind = "stairs", spot = "wide", to = { area = 16 } },
      } },
      [5] = { exits = "E" },
      -- the link back: area 11's north exit leads to area 6, arriving by its east exit
      [11] = { exits = "N", links = { N = { area = 6, at = "E" } } },
      [16] = { objects = {
        { kind = "stairs", to = { area = 6, at = { x = 19, z = 25, face = "east" } } },
        { kind = "custom", id = "mymod:trapdoor", look = "event", keep = true, run = function(ctx)
          rq.scene.play(function(s) s.narrate("The floor gives way!") end)
          rq.dungeon.go(12)
        end },
      } },
      -- no exit, link or stairs lead here: only rq.dungeon.go
      [12] = { go = true, objects = {
        { kind = "custom", id = "mymod:tower_exit", look = "event-3", keep = true, run = function() return "clear" end },
      } },
    },
  },
})
```

A link names the exit, the area and where the party arrives: `at` is one of that area's exits (the
party on the cell beside it, facing in, as through any exit) or `"start"`. Left out, it is the exit
opposite the one taken (`E` arrives by `W`), as the game's warps arrive. A link that arrives by an
exit is named from both sides, the link back on that exit, as a plain exit has its neighbour's;
one that arrives on the start needs none. `define` names the area and the exit of a link with no
link back, an exit on the grid's edge with no link, a plain exit whose neighbour's way back is a
link, and an arrival by an exit the area lacks.

Stairs' `to` is `{ area, at }`. `at` may also be a cell `{ x, z, face }`, as `rq.dungeon.grid`
counts cells (`face` "north", "east", "south" or "west", south by default), and is `"start"` by
default. Their `look` is `"warp"` by default, or any look `rq.dungeon.looks()` lists, a mod's own
too. Stairs stay on their cell. `rq.dungeon.objects()` lists them as kind `"stairs"` with their `to`.

`rq.dungeon.go(area, { at = ... })` takes the same `at`. From an object's function the party moves
once the function returns and its object is put back, unless the function's result ends the quest.
From a job while the party walks the map (`rq.after`, `rq.spawn`), the map hands over at its next
frame with no input, as for a touch, and the party moves then. Each way plays the game's warp: its
jingle, the area's load, its `setup` and `rq.dungeon.on_area`, the party on its arrival, then the
map and the party's lines after new areas. One move waits at a time. Another area entered first (a
warp, stairs) drops it, with a line in `rqmod.log`. A cell that is not free floor in the room leaves
the party on the start, with a line too.

`define` still checks that every area can be reached from `start`, now through exits, links and
stairs. An area that only `rq.dungeon.go` reaches takes `go = true`, and the areas reached from it
count too.

The area map shows each area the party found. It draws a passage only between neighbours joined by
plain exits: a link, stairs and a move draw none.

## Floors

Since 2.74.0 a map may have up to 16 floors, each with 16 areas of its own on the grid: `floors` in
the place of `areas` and `start`. Stairs, links and `rq.dungeon.go` name the floor they lead to.

```lua
rq.quests.define({
  id = "mymod:crypt",
  name = "The Crypt",
  open = true,
  map = {
    tileset = rq.ids.map_kind.CAVE,
    groups = { 47 },
    floors = {
      { name = "Crypt", start = 6, areas = {
        -- down to the second floor's start
        [6] = { exits = "E", objects = { { kind = "stairs", spot = "wide", to = { floor = 2 } } } },
        -- the east exit leads to the second floor's area 16, arriving by its north exit
        [7] = { exits = "WE", links = { E = { floor = 2, area = 16, at = "N" } } },
      } },
      { name = "Crypt B2", start = 10, groups = { 49 }, areas = {
        [10] = { exits = "E", objects = {
          { kind = "stairs", to = { floor = 1, area = 6, at = { x = 19, z = 25, face = "east" } } },
        } },
        [11] = { exits = "W", objects = {
          { kind = "custom", id = "mymod:crypt_exit", look = "event-3", keep = true, run = function() return "clear" end },
        } },
        -- the link back, with the floor it came from
        [16] = { exits = "N", links = { N = { floor = 1, area = 7, at = "E" } } },
      } },
    },
  },
})
```

Each floor gives its `areas` and its `start` (the lowest area by default), and may give `name`,
`tileset`, `gold`, `loot`, `music`, `background` and `groups` over the map's, as an area gives them
over its floor's. A run starts on the first floor's start. A link's or stairs' `floor` with no
`area` leads to that floor's start; with none they stay on their own floor. `rq.dungeon.go(area,
{ floor = 2 })` moves the party to an area of the second floor, and `rq.dungeon.go(nil, { floor = 2
})` to its start. A link to another floor is named from both sides as on one floor, the link back
giving the floor it came from. `define` checks each floor as a map of areas, its errors naming the
floor (`.floors[2].areas[10].exits`), and that every area of every floor is reached from the first
floor's start.

The area map shows the floor the party is on, and the map panel the floor's `name` (an area's own
`name` still wins). `floor` in `rq.dungeon.info()`, in `rq.dungeon.on_area`'s and
`rq.dungeon.on_map`'s ctx and in `setup`'s says which. The game holds one floor: RQ MOD keeps the
others beside the save and swaps them in as the party arrives, with the rooms drawn, the area map
and the areas visited in the run, the objects on their cells as the party left them. A save, a
suspend save and a Resume keep them. `rq.quests.get`'s map gives each floor in `floors`.

## The tilesets and the rooms

The game's stock rooms come in 13 tilesets (`rq.ids.map_kind`):

| Tileset | Number | Rooms |
| --- | --- | --- |
| `CAVE` | 1 | 1, 2, 101, 102, 201 to 204, 301, 302 |
| `FOREST` | 2 | the same |
| `BUILDING` | 3 | the same |
| `SNOW` | 4 | the same |
| `CASTLE` | 5 | the same |
| `FIELD` | 6 | the same |
| `MOUNTAIN` | 7 | the same |
| `WATER_CAVE` | 9 | the same |
| `BURNING_FOREST` | 10 | the same |
| `WATERSIDE` | 13 | the same |
| `MALGRID` | 14 | the same, and 401 to 409 |
| `MALGRID_X` | 20 | the same, and 401 to 409 |
| `MALGRID_X_DEEP` | 21 | the same, and 401 to 409 |

The other tilesets (Ruins, Tower, Road, Camp, Abyss, Dream World, Kaiz Underground, Passageway,
Secret Base) have only fixed maps: an area there needs `fixed`.

Every stock room has the cells of all four exits, so any exits fit any room. The rooms differ in
shape and in their spots:

| Room | Shape | Spots | Wide spots |
| --- | --- | --- | --- |
| 1 | An east–west corridor | 17 | 1 |
| 2 | An east–west corridor | 20 | 2 |
| 101, 102 | North–south rooms | 19, 21 | 1 |
| 201 to 204 | General rooms | 20 | 1 |
| 301, 302 | General rooms | 18, 20 | 1 |
| 401 to 409 | Malgrid's rooms | 24 or 25 (406: 20) | 1 |

With `room` and `fixed` left out, the game draws a room from the exits as for its own quests: one of
the six general rooms; with only an east and a west exit, a corridor half the time; with only a
north and a south exit, room 101 or 102 half the time; on the Malgrid tilesets, one of 401 to 409 a
third of the time. A drawn room has at least 17 spots and 1 wide spot.

What to know:

- **The spots.** The counted objects take the spots first, then `objects` at `"any"`. `define`
  refuses an area with more than its room has (17 for a drawn room), or more objects at `"wide"`
  than its wide spots. An object at a cell `{ x, z }` is placed there when the cell is free floor
  on the room's walk mesh (before 2.74.0 each went to a free spot); one that is not gives a free
  spot, with a line in the log. A step on a cell around a kept object (`keep = true`) touches it
  again and sets the party back, so a kept object at a cell of a passage two cells wide closes it.
- **The rooms are kept.** The rooms the game drew are kept in the save, so every try of the quest
  has the same ones, as in the game's quests. When a new version of the mod changes the map's shape
  (an area's tileset, room or exits), the rooms are drawn anew. The objects are placed anew on each
  try.
- **The party's lines.** After a few new areas the game plays a party member's line or a special
  event, as on its own quests (never on the Building, Snow, Water Cave, Burning Forest and Waterside
  tilesets). `chatter = false` holds them back.
- **The rest of the run** works as on a game quest: [`rq.quests.run` and
  `set_run`](quests-maps.md#the-quest-being-played), the traps, the random fights
  ([`rq.encounters`](game-state.md#random-fights)), `rq.dungeon.on_area` and `rq.music.on_play`.
- `rq.quests.get` gives the map's shape in `map`: `start`, `tileset` and each area's `exits`
  (in the order N, S, E, W), `room`, `fixed` and `tileset`.

## The number and the save

Each quest takes a number from 303 to 500 the first time a save has it, and keeps it in that save.
Another save can give it another number, so keep the id: the quest calls take it where they take a
number (`get`, `edit`, `state`, `set_state`, `unlock`, `start`, `can_take`), `rq.quests.no(id)`
gives the number, and the callbacks' ctx has `id` (`on_clear`, `on_end`, `on_take`, `on_event`).

```lua
rq.quests.on_clear(function(ctx)
  if ctx.id == "mymod:lotion_quest" and ctx.first then
    rq.log("the lotion is back, after " .. rq.quests.get(ctx.id).tries .. " tries")
  end
end)
```

What to know:

- The name, text, place, difficulty and conditions are written again after each load, so a new
  version of the mod shows its new text in an old save. The state, tries, clears and fame are the
  save's.
- `difficulty` is what the list shows in the first world; the game adds 2 per world after it, as to
  its own quests (not to 0).
- A world transfer starts the mods' quests over with the game's: tries, clears and fame, and the
  state back to what `open` and `after` give.
- A save holds up to 198 quests of mods. Past that, a quest is left out with a line in the log.

## When a mod is gone

A save made with a mod's quests still loads without the mod. Each of its quests is hidden (the list
leaves it out and nothing can take it) and its state kept; when the mod is loaded again, the quest
is back as it was. A world transfer made without the mod forgets it: the quest starts over when the
mod comes back.

A save made on a mod's map loads too. The first time the map hands over to the quest (a step on an
object, a fight, the menu) the quest ends as with the escape device, the quest storage's items kept,
with a line in the log.

A save keeps the room each area was drawn on. An area whose room no mod makes now (its mod removed,
or its id renamed) is loaded anew on the room the quest's map names now, as at its first entry: its
warps, counted objects and objects placed again, and `first` true in its `setup` and in
`rq.dungeon.on_area`. A suspend save on such a room resumes so, with the party on the area's start.
Without the room's mod, the quest's call that names the room raises an error, so the quest is gone
too: a suspend save on its map resumes on the Cave's stock room 201, with none of the area's objects
(they lay on the gone room's floor), and the quest ends at the first hand-over, as above.
