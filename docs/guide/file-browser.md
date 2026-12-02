# Looking through the game's files

Rance Browser (`rance-browser.exe`) is a window over the game's own files: its pictures, Flash
files, music, sounds, 3D models and their textures, the names `rq.ids` gives, the game's tables and
its scenes. Find what you want to change, read its number, copy the Lua line that replaces or plays
it, and save the file to look at or draw over; read how the game writes a monster, an item or a
scene before you write your own.

It came with loader 2.43.0 as RQ Browser (`rq-browser.exe`). Since 2.55.1 it is Rance Browser, a
program with [a repository of its own](https://github.com/RQ-Modding/rance-browser) that RQ MOD's
package carries; its version (1.0.0 in loader 2.55.1, 1.2.0 in 2.63.0, 1.3.0 in 2.64.0, 1.4.0 in 2.65.3, 1.5.0 in
2.73.0, with the Data and Events tabs since 2.77.0) shows in its title bar.

![The CGs tab: Rance's face, CG 2000, with its details and the Lua line that replaces it](/browser/cgs.png)

## Opening it

`rance-browser.exe` is in the game's `xsystem4` folder, beside `xsystem4.exe`. Double-click it: it
opens the game folder above it. Run from somewhere else, it asks for the game folder once and
remembers it in `rance-browser.json` beside it (an `rq-browser.json` left by RQ Browser is read when
there is no other). To name a folder:

```
rance-browser.exe --game "D:\Games\Rance Quest Magnum"
```

It only reads the game's archives and never changes the game's files, so the game may run at the
same time. The one file it writes there is its own `rance-browser.json`, beside it.

On a screen that Windows scales (125 %, 150 %), the text and the panels grow with the scale and stay
sharp. For another size, start it with `--scale`, from 1 to 4:

```
rance-browser.exe --scale 1.25
```

## The tabs

| Tab | What it lists | The Lua line it gives |
| --- | --- | --- |
| CGs | The 2,315 pictures by CG number, in the game's folders: faces, standing pictures, scene CGs, backgrounds, the interface | `rq.image.replace(no, "pictures/no.png")` |
| Flash | The 412 Flash files (battle effects, monster attacks, cut-ins, the interface), played as the game plays them, each with its pictures and sounds; a `.swf` or `.aff` from disk too | `rq.image.add_flash(key, path)`, `rq.image.play_flash(key, opts)`, `rq.image.flash_bitmap(file, id, path)`, `rq.image.flash_bitmaps(file)`, `rq.sound.play_flash(file, { index = n })` |
| Music | The 72 tracks with the game's names, played with their loops | `rq.music.replace(no, "music/no.ogg")`, `rq.music.play(no)` |
| Sounds | The 140 sound effects | `rq.sound.play(no)` |
| 3D models | The 647 models (monsters and the party's figures, dungeon rooms, fight backgrounds, the map's props), drawn as the game draws them, with their motions; each exported as a `.glb` for Blender; a PNG or colours tried on a texture, its UV map | `rq.monster.model({ id = ..., base = model })`, `rq.image.texture(path, "textures/name.png")`, `rq.battle.start({ ..., background = ... })`, `rq.dungeon.place("custom", x, z, { look = ... })` |
| 3D textures | The 5,351 textures of the 3D models: characters, map rooms, backgrounds | `rq.image.texture(path, "textures/name.png")` |
| Names | Every `rq.ids` list, with each name's key and the game's picture for it | `rq.ids.chara.RANCE` and so on |
| Data | The game's tables: its monsters, items, skills, characters, faces, lines, quests, enemy groups, trivia and music, read from its code, its fight backgrounds, rooms and map objects, and every function of its code with its calls | None: a cell that names a picture, a track or a 3D model opens it in its tab |
| Events | The game's 1,323 scenes, read from its code: each page with the speaker's face, name plate and lines, the pictures, music and sounds, the choices and the tests around them | None: **Export as a scene file...** writes one as a [scene file](./scenes#a-scene-as-a-file) |

Each Lua line has a **Copy** button. The paths in it are examples: put your file where the path
says, in your mod's folder, or change the path.

**Finding things.** The search box takes a number or a name; English letters match in any case.
In the CGs tab a name is what a picture is used as ("Rance: face", "Alkanese Rize: standing
picture"), so searching *face* or a character's name finds their pictures. The folder list narrows
the CGs and the textures. Up and Down go to the next one, Page Up and Page Down by a page.

**Looking closely.** In the CGs and 3D textures tabs, **Grid** shows thumbnails; double-click one to
view it. In the view the mouse wheel zooms around the pointer, dragging moves the picture, **Fit**
and **100%** set the size. From 200 % each pixel is a sharp square. A checkerboard shows through
the see-through parts.

**Listening.** In the Music and Sounds tabs, double-click a row or press **Space** to play. The
seek bar shades a track's loop: with **Loop as the game does** on, the track goes back to the loop's
start at its end, as in the game. The details give the loop points in seconds and in sample frames.
Opening another tab stops what plays.

![The Music tab: track 3 with its loop on the seek bar and its Lua lines](/browser/music.png)

**Flash files.** The Flash tab plays a file as the game plays it: at 30 frames a second (the game
plays every Flash file at 30, whatever the file says), with its actions, its sounds at their frames
and its blend modes. **Play** (Space), the first and last frame, a frame back or on (Comma and
Period), the frame slider, **Loop**, **Sounds**, the speed, what lies under it (squares, black or
white) and the zoom. **What the game makes of it**, on the right, checks the file by the engine's
rules: whether the game plays it, with each problem's frame and what to do, and what the file holds.
**Save this frame as PNG...** saves the frame shown.

![The Flash tab: Fire Laser at frame 12, with what the game makes of it and its Lua lines](/browser/flash.png)

**Its pictures** shows the file's pictures with their ids and sizes, which is what
[`rq.image.flash_bitmap`](./pictures#pictures-inside-the-games-flash-files) needs, and the Lua lines
name the file as the calls take it (a bare name for a file in `System`, the full path for the
others). Its sounds play when the file stores them plainly; a compressed one is marked so.

**A file from disk.** **Open a .swf or .aff file...** above the list, a file dropped on the window,
or its path on the command line opens a Flash file of your own, to watch it and check it before it
goes into a mod ([Animations](./animations)).

**3D models.** The 3D models tab draws each of the game's models with the game's own renderer:
its motions at 30 frames a second with the frames the game plays, its bones, a room's walk mesh,
a monster on a fight background with its shadow and the fight's camera, a monster's attack effects
(each a button that opens the file in the Flash tab). **Save this frame as
PNG...** saves the view, and **Export the model as glTF (.glb)...** writes the model for Blender
and other 3D programs. [Game models in Blender](./game-models) goes through the tab and the export
step by step, and [Learning 3D](./learning-3d) explains the words. Exported models are for your
own use, as below.

**A model of a mod's own.** Since 1.5.0, **Open a model, room or effect file...** at the
top of the 3D models tab's list, or a file dropped on the window, draws a model a mod ships as RQ MOD reads and
draws it: what RQ MOD refuses or leaves out, the animation each moment of a fight plays, the game
monster it is based on beside it, and the Lua lines for a monster, an object's look and the
party's figure. It reads the file again when Blender writes it again. [A model of your
own](./mod-models) goes from the template's starter file to the game.

**A room of a mod's own.** A file in a folder named `rooms`, or one with a walk mesh (a mesh named
`walk` or `collision`), opens as a room's file, as RQ MOD reads it for `rq.dungeon.room`; **Read it
as a room** on the right reads a file the other way. The tab draws the room with its floor cells
(**Cells**: green where the start reaches them, orange where it does not), its markers on their
cells (**Markers**: the start's arrow, the exits' letters with a dot on the cell the party arrives
on, the spots' numbers, the wide spots' rings), its walk mesh and Rance on the start for the size
(**Rance**). **From above** looks straight down, north at the top, and **Map camera** looks as the
game's camera on a quest's map does. The mouse names the cell under it, its height and what stands
on it. On the right are RQ MOD's errors and notes for the room, its walk mesh, its floor cells and
each marker's cell, and the `rq.dungeon.room` line with an area of a quest's map on the room. A
game room in the list gives the line of an area on it: a stock room's `tileset` and `room`, or a
fixed map's `fixed`. [A room of your own](./mod-rooms) makes one.

**A layout of cells.** A room's layout (`rq.dungeon.room`'s `layout`: a `.json` with `skin` and
`cells`, as [RQ Map Editor](./map-editor) writes one) opens the same way, or with **Read it as a layout** on the
right. A copy of RQ MOD's builder builds it from your copy's pictures and props as RQ MOD builds it
at its call, checks it as RQ MOD does, and the tab draws the room with its cells, markers and Rance.
On the right are RQ MOD's errors and notes, what the builder made (**The layout**: the skin, the
floor cells and tiles, the walls and top, the props, the heights, the rough walls, the water, the
drops) and the `rq.dungeon.room` line. **Export the room for Blender (.glb)...** writes the room it
builds with its walk mesh and its markers as empties (`start.N`, `exit.E`, `spot01`...), to model a
room of your own on it in Blender; the file holds the game's own pictures, so it is for your own
use, as below, and says so in its properties.

**A fight background of a mod's own.** A file in a folder named `backgrounds`, or any with **Read it
as a fight background** on the right, opens as a fight background, as RQ MOD reads it for
[`rq.battle.background`](../reference/api/rq.battle.md#rqbattlebackground). The tab draws it as a
fight sees it, by the fight's camera in the fight's view of 1024 by 378, with a monster on each of
the five places the game stands its enemies on (**Monsters**: the Cockroach, or another picked from
the list) and a ring on each place (**Places**): green where a floor lies under it, red where a
monster would stand on air. On the right are RQ MOD's errors and notes (the file is refused when the
fight's camera sees none of it; a note for a place with no floor, for triangles past where the view
ends at 50 m, for bones and animations, which a background does not play), the five places, then
the background's light, ambient, fog and colour, drawn as RQ MOD draws them in a fight, and the
`rq.battle.background` line with them. The game's own backgrounds, seen by the fight's camera, have
the colour of their row of the game's table laid over the view as a fight lays it (**Its colour**),
and the monsters too ([A fight background of your own](./fight-backgrounds)).

**A 3D effect of a mod's own.** A `.json` whose top level has `objects`, or one in a folder named
`effects`, opens as an effect file, as RQ MOD reads it for
[`rq.battle.effect`](../reference/api/rq.battle.md#rqbattleeffect), with its pictures and models
from its mod's folder. The tab plays it on the monster shown in a fight, as RQ MOD plays it (on the
Cockroach on the Cave's background, by the fight's camera, when the model shown is no monster). On
the right are RQ MOD's errors and notes, what the effect holds, a slider over its frames with
**Play**, **From its start** and **Again**, the bone its places named `""` are on (the model's
bones, those the file names marked) or **At a point**, and the `rq.battle.effect` and
`rq.battle.play_effect` lines. `--check-model sparks.json` checks one from the command line and
`--shot 3d --effect sparks.json --frame 10` draws one ([Effects in a fight](./fight-effects)).

**The stock rooms in RQ MOD's skins.** A game room that is one of the stock rooms RQ MOD's skins are
measured on (each tileset's ten, such as `mapE_news01`) has **In RQ MOD's skins** on the right.
**Beside it, built by RQ MOD** reads its floor cells, each cell's floor tile and its props as a
layout and draws the room RQ MOD builds from it beside the game's, by one camera. The list picks the
skin (another of the room's family keeps its tiles and props, any other its cells alone; a natural
skin's rocks and trees are scattered by RQ MOD), **With its props** leaves them out, and **Save the
layout (.json)...** saves the layout to start a room from.

**Its textures**, in the 3D models tab, lists the model's pictures with their kind, size, frames
and alpha. By each one, **Save as PNG...** and **Save the UV map...** save the picture and where the
model's triangles lie on it, **Try a PNG...** and **Colours...** show the model with your picture or
with its colours turned by numbers, as RQ MOD draws it, and **The game's** takes that off; the Lua
line is under **What is tried, from a mod**. [A monster in new colours](./model-textures) goes
through it.

![The 3D models tab: Rance's figure standing, its motions, its details and the Lua lines that use it](/3d/tab.png)

**Names.** The Names tab lists each `rq.ids` kind with its numbers, keys and details. A character
shows its face, an item its icon, a monster its model; **Open in the CGs tab** goes to that picture,
and **Open in the 3D tab** to that model with the monster's own motions.

![The Names tab: the characters with their faces](/browser/names.png)

**The game's tables.** Since 1.5.0 the Data tab lists the game's tables at the left, under the file
that holds each: the game's `Data` files (its fight backgrounds, rooms, map objects and billboards),
its 3D monsters with their motions (`MonsterInfo.txt`), and the tables in its code
(`RanceQuest.ain`). Rance Quest keeps most of its data as code, a call for each monster, item,
skill, character or quest, and the browser reads each call as a row, its arguments as the columns,
under English names: Monsters (with their 3D models), Monster lines, Items (with their pictures and
prices), the six kinds of Skills, Characters, Character names, Faces, Character lines, Quests,
Quest texts, Enemy groups, Trivia, the tracks its code plays and their names, and the backgrounds,
event CGs and standing pictures its scenes show. A monster's, an item's, a skill's, a character's or a quest's
number and name are the ones `rq.ids` gives, so a row is the thing a mod's calls name. The code is
read when the tab first opens, in a fraction of a second.

The search box over the table finds a text in any cell; a click on a column's title sorts by it (a
second the other way, a third back to the file's order). The row picked shows whole on the right,
with its pictures larger. A cell that names a CG, a track or a 3D model shows its picture beside it,
in blue, and a click opens it in its tab. **Save the table (.tsv)...** saves the rows shown, in the
order shown, for a spreadsheet or a wiki, and **Save all the tables...** saves each one.

**All functions**, under the tables, lists each function of the game's code with how often it is
called, most first. One picked is a table of its calls: a row a call, a column a parameter as the
code names it, the number of the block it is in (`if (no == 348)`) and the function it is called
from. It reads any part of the game the tables above leave out, in the code's own names, which are
Japanese.

![The Data tab: Rance Quest's monsters, read from its code, with their models](/browser/data.png)

**The game's scenes.** Since 1.5.0 the Events tab lists Rance Quest's 1,323 scenes, each function of
its code that opens the message window, by its name's first part (`カオル` > `出会い`) with its count
of pages. The search above the list finds a scene's name, a speaker by the name plate ("Kaoru"), and
every line of text that has the words, with its scene and page; a line picked opens its scene at
that page.

A scene shows its steps as the game runs them: each page with its number, the speaker's face and
name plate and the lines as the game breaks them; the pictures it puts up, each with its thumbnail,
a click opening it in the CGs tab; the music and sounds, with **▶**; a choice's rows; and the game's
other calls, its tests, loops and switches around them as the code writes them, in the code's
names. What the browser cannot read shows as a `code` line, never as a guess. Above the steps are
the scene's source file, its pages and lines, and the functions that start it (**Started by**), a
click opening one that is itself a scene. **Copy the scene as text** copies it.

![The Events tab: a scene's pages with the speakers' faces, name plates and lines](/browser/events.png)

**A game scene as a scene file.** **Export as a scene file...** writes the scene as a [scene
file](./scenes#a-scene-as-a-file) of RQ MOD's, to learn how the game writes one, or to start one of
your own from it: put it in your mod's `scenes` folder and open it in the [scene
editor](./scene-editor), whose **New from a game scene...** writes the same file. Its pages are
`say`, `think` and `narrate` steps with their faces in the file's cast; its pictures, music and
sounds keep their numbers; a choice keeps its rows and what the game does on each answer. A test on
the party, an item, a cleared quest or a chance becomes that [condition](./scenes#conditions), and
any other test a value that **Play** can give (`game_value_1`), so you pick its way; a text the
code works out becomes a `{value}`. A call of the game's becomes a `cmd` step, and what a scene file
cannot do a note with the game's code, to read before you play the file. Every one of the 1,323
passes RQ MOD's checker.

The file's first note says what it is: the game's text, with its faces and pictures by number, for
your own use, to learn from or rewrite. A mod you share holds your own words.

## Saving

- **Save as PNG** (pictures, Flash pictures, textures) or **Save as OGG** (music and sounds, the file
  as the game stores it).
- **Save the N shown as PNG** saves everything the list shows into a folder you pick, with a
  progress bar and Cancel. Narrow the list first: a folder, or a search. Textures go into
  `folder\model\name.png`.
- **Save all N pictures** in the Flash tab saves a file's pictures as `<id>_<w>x<h>.png`, the names
  [`rqmod-ctl flashdump`](./pictures#pictures-inside-the-games-flash-files) uses.
- **Save this frame as PNG...** and **Export the model as glTF (.glb)...** in the 3D models tab, and
  **Save the UV map...** by a texture under **Its textures**.
- **Export the room for Blender (.glb)...** for a layout, and **Save the layout (.json)...** for a
  stock room in RQ MOD's skins.
- **Save the table (.tsv)...** and **Save all the tables...** in the Data tab, **Copy the scene as
  text** and **Export as a scene file...** in the Events tab.

The game's files, its text and its scenes belong to AliceSoft. Keep the saved copies for your own
work, and share only what you made.

## From a script

```
rance-browser.exe --check [--out report.json]
rance-browser.exe --shot cgs shot.png [--select 2000] [--grid]
rance-browser.exe --shot flash shot.png --file my_effect.aff --frame 12
rance-browser.exe --shot 3d shot.png --select gokiburi [--motion gokiburi_kougeki] [--frame 10]
rance-browser.exe --shot 3d shot.png --select gokiburi --fight bgA_00_douk --fight-camera
rance-browser.exe --export gokiburi.glb --select gokiburi
rance-browser.exe --export models --kind chara
rance-browser.exe --check-model models\my-model.glb [--out report.json]
rance-browser.exe --shot 3d shot.png --model models\my-model.glb [--motion attack] [--frame 10]
rance-browser.exe --check-model rooms\my-room.glb --room [--out report.json]
rance-browser.exe --shot 3d shot.png --model rooms\my-room.glb --room [--map-camera]
rance-browser.exe --check-model rooms\my-hall.json [--export-room my-hall.glb] [--out report.json]
rance-browser.exe --shot 3d shot.png --model rooms\my-hall.json [--map-camera]
rance-browser.exe --shot 3d shot.png --select mapE_news01 --skin malgrid [--view-only]
rance-browser.exe --layout-of castle.json --select mapE_news01 [--skin NAME] [--no-props]
rance-browser.exe --layout-of layouts --all
rance-browser.exe --check-model backgrounds\my-arena.glb --background [--out report.json]
rance-browser.exe --shot 3d shot.png --model backgrounds\my-arena.glb --background [--monster none]
rance-browser.exe --table list
rance-browser.exe --table Monsters --out monsters.tsv
rance-browser.exe --shot data shot.png --select Monsters [--search Dragon]
rance-browser.exe --scene list
rance-browser.exe --scene カオル／出会い [--out kaoru.txt]
rance-browser.exe --shot events shot.png --select カオル／出会い
rance-browser.exe --export-scene カオル／出会い --out kaoru.json
rance-browser.exe --export-scenes game-scenes
rance-browser.exe my_effect.aff
rance-browser.exe --help
```

`--check` opens every archive, decodes some of each kind, reads every track's loop and every
sound, checks every Flash file and plays it to its end, draws every 3D model and plays every
motion, reads every table and every scene, and prints a report in JSON; it ends with 0 when all went
well. `--shot` saves one tab (`cgs`, `flash`, `music`, `sounds`, `3d`, `textures`, `names`, `data`
or `events`) as a PNG, with `--select` choosing the number, row or kind shown (in the Flash tab also
a file's name; in the 3D tab a model's folder, `Kind/folder` such as `Etc/takarabako`, or a model
number such as 100122; in the Data tab a table by its name or title, with `--search` keeping the
rows that have a text; in the Events tab a scene by its name, or with `--search` the first line
found), `--grid` the pictures'
grid, `--frame` a Flash file's frame or a motion's, `--file` a Flash file from disk, `--size WxH`
the picture's size and `--scale` the layout's (1 unless given). In the 3D tab, `--motion` picks a
MOT of the model's folder (or `none`), `--bones` and `--walk` draw the skeleton and the walk mesh,
and `--fight` puts a monster on a fight background, with `--fight-camera` for the game's camera.
`--export` writes one model as a `.glb`, or with a folder, every model of a kind (`--kind chara`,
`map`, `bg` or `etc`) or `--all`, with a report `export.json`. `--check-model` reads a model of a
mod's own as RQ MOD does and prints its errors, notes and moments (with `--animations-for`, an
animations file for a game model; with `--room`, a room's file, with its walk mesh, floor cells,
markers and Lua line); it ends with 3 when RQ MOD would refuse the file. `--shot 3d` with `--model`
draws such a file, `--motion` taking one of its animations or a moment (`idle`, `attack`,
`big_attack`, `damage`), and a room's file with `--room` from above or `--map-camera` by the map's
camera. A layout (a `.json`, or any file with `--layout`) is built and checked as RQ MOD builds it,
then read as a room; `--export-room` also writes its room for Blender, reads that file back as a
room's file and ends with 3 when the two differ. `--skin` draws a stock room of RQ MOD's skins beside
the room RQ MOD builds from its cells in that skin (`own`: its own), `--view-only` saving the two
side by side. `--layout-of` writes a stock room as a layout, or with a folder and `--all` each of
the 130. With `--background`, `--check-model` reads the file as a fight background (each place with
a floor under it or not, the notes, the Lua line; 3 when RQ MOD would refuse it), and `--shot 3d`
draws it by the fight's camera with a monster on each place: `--monster` picks the monster's model
number (`none` for none; also on one of the game's backgrounds, `--select bgA_00_douk`),
`--no-places` leaves the rings out, and `--light X,Y,Z[,R,G,B]`, `--ambient R,G,B`,
`--fog NEAR,FAR,R,G,B` and `--color R,G,B[,MODE[,ALPHA]]` give its look as its Lua line does.
`--table NAME --out FILE.tsv` saves one of the Data tab's tables, by its name or title, as TSV in
UTF-8 (`--table list` lists them, `--table functions` every function of the code with its calls).
`--scene NAME` prints a scene as text, as **Copy the scene as text** copies it (`--scene list`, a
line a scene). `--export-scene NAME` writes a scene as a scene file, as **Export as a scene file...**
does, and `--export-scenes DIR` writes every one into the folder as `game-scene-NNNN.json`, with a
`scenes.tsv` naming them. A `.swf` or `.aff` path alone opens that file in the Flash tab, a `.glb`
or `.gltf` path that model in the 3D tab, a `.json` path that layout.

## Other games

Rance Browser also opens other AliceSoft games on the same engine (System 4), for players and wiki
writers: **Open another game...** at the bottom picks one. Rance VI - Collapse of Zeth, Sengoku
Rance, Rance 01, Rance 02 and Rance 03 are tested, each with English labels for its CG groups; the
others open marked "not tested". There the Names tab and the Lua lines are gone, since RQ MOD's
calls work in Rance Quest Magnum only, and other tabs appear when a game has those files (Rance VI's
dungeon textures, Rance 03's voices). The Data tab shows each game's own tables (Rance VI's
characters, enemies and their actions; Rance 01's and 03's monsters, items, skills, music and more,
whose names also label their CGs, music and voices in the other tabs) and every game's **All
functions**; the Events tab is Rance Quest's alone for now. Its README lists the games and what each
shows.
