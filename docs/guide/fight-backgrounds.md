# A fight background of your own

Since loader 2.76.0 a fight can be fought on a background of the mod's own. A background is a glTF
file in the mod's folder, exported from Blender: the ground the enemies stand on and everything the
fight's camera sees behind them. RQ MOD reads the file as it is and checks it by the fight's rules.
The game then draws it as it draws its own backgrounds, by its own fight camera, with the enemies,
their shadows and the attacks on it.

The mod template's fight starter holds a small background ready to export, made to be replaced by
yours. Rance Browser opens the exported file as RQ MOD will read it, by the fight's camera with a
monster on each place. It says what RQ MOD refuses and notes, and gives the Lua line. The words are
explained in [Learning 3D](./learning-3d).

![The fight starter from its file in the game: a Cockroach on the clearing, the path through the gap of the broken wall, the hills and the sky behind](/fight-backgrounds/game.png)

## What you need

- **Blender** 4.2 LTS or newer, free from [blender.org](https://www.blender.org/download/). The fight
  starter is checked with Blender 4.2.23 and 5.2.4; this page's pictures are 5.2's.
- **Rance Browser**, `rance-browser.exe` in the game's `xsystem4` folder. Its fight view of a
  background comes in RQ MOD's package from loader 2.76.0, as part of Rance Browser 1.5.0.
- **The fight starter**, `models/fight-starter.blend` in the
  [mod template](https://github.com/RQ-Modding/rq-mod-template). A mod made from the template has
  it; delete it if the mod makes no background. Blender's files stay out of the mod's release zip;
  the `.glb` they export goes in.

## 1. The fight starter

Open `models/fight-starter.blend`. It holds:

- **the collection Background, which is what gets exported.** A clearing of earth round the five
  places and a path north from it, on grass at 0 m (`Ground`); a broken stone wall 14 m north, its
  gap where the path goes through, and two pillars at the view's sides (`Ruins`); low hills about
  34 m from the camera (`Hills`); and a sky's bowl 44 m from it (`Sky`).
- **the collection Guides, never exported.** It holds the five places as boxes as big as the game's
  Zombie in a fight, each named by where it stands, an arc where the view ends (50 m) and the north.
- **the camera Fight camera**, where the game's fight camera stands. The file opens looking through
  it: what you see is what a fight shows.
- **a text, Read me** (in the Scripting workspace), saying the same in short.

![The fight starter in Blender 5.2 through the camera Fight camera, the five places' boxes on the clearing, and the Properties editor on the collection Background with its exporter](/fight-backgrounds/blender-starter.png)

## 2. The fight's camera and the five places

A fight is drawn by the game's fight camera, so make the background for it: a mod may move the
camera for a moment ([The camera](camera.md)), and gives it back. In Blender (Z up, in metres):

- it stands 0.7 m up and 3.4 m south of the middle place (X 0, Y -3.4), looking north (+Y) and 4.8
  degrees down;
- it sees 40 degrees across, on a view of 1024 by 378 pixels, so about 15 degrees high;
- it draws nothing past 50 m.

The enemies stand on the ground at 0 m: the front three at X -1, 0 and 1 (Y 0), the back two at
X -0.65 and 0.65, 1 m further north (Y 1). The front places are near the view's sides: at 1 m to a
side a monster stands four fifths of the way from the middle to the edge.

The view is low and wide. Its top edge passes about 0.9 m over the front places and 1.6 m over
something 17 m away: a monster as tall as the Zombie (0.66 m) fits, a taller one is cut at its top,
as the game's are. Most of the view is ground. The horizon lies about a fifth of the way down from
the top, so walls, trees and hills show in that band, and a wall more than a metre or two high a
few metres away fills it.

**View**, **Cameras**, **Active Camera** (**Numpad 0**) looks through the camera, and the camera's
frame is the fight's view. Keep it: a background is made for that one view.

## 3. Your background in its place

Build your background in the collection **Background**, in the starter's place, and keep the
camera and the places where they are.

- **The ground under the places.** Each place needs a floor at 0 m under it, within 0.5 m up or
  down. A place with none is a note: its monster would stand on air.
- **Within 50 m.** Nothing past 50 m from the camera is drawn. A triangle wholly past it is a
  note.
- **Faces turned to the camera.** The camera never moves, so only the faces it sees count. A face
  turned away is never drawn (a material drawn one side, Blender's **Backface Culling**, glTF's
  `doubleSided` false), and the starter leaves such faces out. A face that should show from both
  sides needs Backface Culling off.
- **The light, baked.** The game draws a fight's 3D unlit: its own backgrounds carry their light in
  their pictures and their points' colours. The starter's light is baked into the colour attribute
  `Light`, which each material multiplies by its colour (**Shader Editor**: a **Color Attribute**
  node into a **Mix** set to **Multiply**, into the **Base Color**). The exporter writes it as the
  points' colours. Bake your own with Blender's **Bake** to a colour attribute or to a picture, or
  paint it (**Vertex Paint**). A light, an ambient and a fog can also be given in the Lua line (step
  6).
- **The outline.** The game outlines a mesh from its back faces, at Config's high Edge setting. A
  mesh open to one side, as the starter's are, would show it in broken lines, so each of the
  starter's meshes has the custom property `rq_flags` set to `no_edge` (its **Object Data** tab,
  under **Custom Properties**). A closed mesh may keep the outline, or give it a colour and a size
  with `rq_edge` ([A model of your own](./mod-models), step 2).
- **Pictures.** A mesh may have a picture (PNG or JPEG) in its material, as any model's: the game's
  backgrounds are pictures on few triangles. Its own picture of a sky or a far landscape on a wall
  at 40 m is how the game draws its distances.
- **The size.** The game's largest background has about 8,000 triangles; the starter has 4,332.

To see the baked light in Blender, set the Viewport Shading to **Material Preview**, or **Solid**
with its colour on **Attribute**.

## 4. Export it

The collection **Background** has an exporter with RQ MOD's settings. In the Properties editor's
**Collection** tab (the white box), under **Exporters**, **Export All** writes `my-background.glb`
beside the `.blend`; its **File Path** changes the name. **File**, **Export All Collections** does
the same, and **File**, **Export**, **glTF 2.0** opens with the same settings, which the file keeps.

From another file or program, export glTF 2.0 with:

- **Format** glTF Binary (`.glb`), or glTF Separate (a `.gltf` with its files beside it);
- the colours the materials use as the points' colours (Blender's **Data**, **Mesh**, **Vertex
  Color** as **Material**, its default);
- **Custom Properties** on (**Include**), for `rq_flags` and `rq_edge`;
- no animation: a background is drawn still (its bones and animations are left out, with a note);
- no compression: a compressed file is refused;
- images as PNG or JPEG (Blender's **Automatic**).

## 5. Check it in Rance Browser

In Rance Browser's **3D models** tab, **Open a model, room or effect file...** (or a drop of the
file on the window) reads the file as RQ MOD does. A file in a folder named `backgrounds`, or any
with **Read it as a fight background** on the right, opens as a fight background. The view draws it
by the fight's camera in the fight's view of 1024 by 378, with:

- a monster on each of the five places (**Monsters**: the Cockroach, or another picked from the
  list);
- a ring on each place (**Places**): green where a floor lies under it, red where a monster would
  stand on air.

On the right are RQ MOD's errors and notes, the five places, and the background's light, ambient,
fog and colour, drawn as RQ MOD draws them in a fight, with the `rq.battle.background` line that
gives them, and **Copy**. The window reads the file again when it changes: export again from
Blender and it shows at once.

![Rance Browser's 3D models tab on the starter's export, by the fight's camera: a Cockroach on each place, the places' rings, and RQ MOD's report and the Lua line on the right](/fight-backgrounds/browser.png)

From a command line, `--check-model` with `--background` prints the same and ends with 3 when RQ
MOD would refuse the file; `--shot 3d` draws it, with its look as the Lua line gives it:

```
rance-browser.exe --check-model backgrounds\my-background.glb --background
rance-browser.exe --shot 3d fight.png --model backgrounds\my-background.glb --background
rance-browser.exe --shot 3d dusk.png --model backgrounds\my-background.glb --background --color 255,190,150
```

## 6. In the game

Put the `.glb` in the mod's folder, such as `backgrounds/my-background.glb`. Call
`rq.battle.background` at the mod's top level, or later, and fight on it by its id:

```lua
-- backgrounds/my-background.glb, from the fight starter.
rq.battle.background({ id = "mymod:ruins", file = "backgrounds/my-background.glb" })

-- a fight of the mod's own on it (from a job, rq.spawn)
rq.battle.start({ enemies = { 0, rq.ids.monster.COCKROACH, 0 }, background = "mymod:ruins" })

-- every fight in an area of the mod's quest
rq.quests.define({
  id = "mymod:ruins_quest",
  name = "The Ruins",
  open = true,
  map = {
    tileset = rq.ids.map_kind.FIELD,
    background = "mymod:ruins",
    areas = { [6] = { exits = "N" }, [2] = { exits = "S" } },
  },
})
```

- A quest map, a floor or an area takes `background`; an area's wins over its floor's and its map's.
- The background gets a row of the game's list of fight backgrounds, its number made from the id
  (20000 to 29999), so a save that keeps a fight's background keeps it.
  `rq.battle.backgrounds()` lists it with its id, its mod, its file and its triangles.
- The file is read and checked at the call, its problems in the error and every one in
  `logs\rqmod.log` with the notes. It stays in memory while the mod runs.
- Called again by the mod with another file, the next fight on the id shows the new one.
- A fight on the number of a background whose mod is gone is fought on the game's Cave background,
  as the game fights on a number it lacks, with a line in the log.

**The look.** The Lua line also gives the fight's light, its fog and a colour over the view:

```lua
rq.battle.background({
  id = "mymod:ruins_dusk",
  file = "backgrounds/my-background.glb",
  light = { dir = { -0.5, -1, 0.4 }, color = { 1.2, 0.9, 0.7 } },  -- a low warm sun
  ambient = { 0.35, 0.3, 0.4 },                                     -- the shade's light
  fog = { near = 12, far = 45, color = { 0.55, 0.45, 0.5 } },       -- haze toward the hills
  color = { 255, 210, 190 },                                        -- the view tinted, multiplied
})
```

- `light` lights the background and the monsters on it with a sun: `dir` is the way it shines, x to
  the view's right, y up and z away from the camera (Blender's X, Z and Y), and `color` its colour.
  `ambient` is the light on a side turned away from it. Neither is drawn unless one is given: the
  game's fights are unlit, and a baked background needs neither.
- `fog` fades the fight's 3D to its colour from `near` to `far` metres from the camera.
- `color` is laid over the view as the game lays a colour over its castle and its night forest:
  `"multiply"` (the default) darkens and tints, `"add"` lightens, `"normal"` covers it at `alpha`.
- `replace` draws the background in the place of one of the game's in every fight on that one
  (its number in `rq.battle.backgrounds()`), so the game's map kinds and quests that fight there
  fight on it.

**Cost:** nothing per frame beyond what a game background of its size costs. The file is built when
a fight makes its 3D on it (the starter in under a millisecond, the Cave's background exported by
Rance Browser in about 30 ms), and kept while fights follow on it.

## What RQ MOD refuses, and what it notes

A background is refused, with the reason, when the fight's camera sees none of it: every point of
the file lies behind the camera. What refuses any model of a mod's own refuses a background too:
compression, a picture that is not PNG or JPEG, more than 64 MB
([A model of your own](./mod-models#what-rq-mod-refuses-and-what-it-leaves-out)).

The notes say what loads but may not be meant:

- a place with no floor within 0.5 m of 0 m under it (its monster stands on air);
- triangles wholly past 50 m, never drawn;
- bones and animations, which a background does not play: its meshes are drawn as they stand at
  rest.

## From a game background

Rance Browser's 3D tab lists the game's fight backgrounds (**Fight backgrounds**) and exports each
as a `.glb` for Blender (**Export the model as glTF (.glb)...**), seen by the fight's camera with the
colour of its row (**Its colour**). Open one in Blender to see how the game builds its distances
and its light, on the same camera and places as the starter. The export holds the game's own
pictures, read from your copy: it is for your own work. A mod ships its own background, with
pictures of its own.
