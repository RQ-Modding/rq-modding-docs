# A model of your own

Since loader 2.73.0 a mod draws 3D models of its own: a monster in a fight, an object on a quest's
map, the party's figure on the map. A model is a glTF file, the open format Blender and most 3D
programs export, put in the mod's folder: RQ MOD reads it as it is and draws it with the game's
renderer, its outline and its shadow. A mod can also move one of the game's monsters with
animations of its own.

The mod template's starter file holds a small creature ready to export, made to be replaced by
yours. Rance Browser opens the exported file as the game will read it, says what RQ MOD cannot use,
and gives the Lua lines. The words are explained in [Learning 3D](./learning-3d).

![The starter's creature from its file, standing in a fight](/mod-models/fight.png)

## What you need

- **Blender** 4.2 LTS or newer, free from [blender.org](https://www.blender.org/download/). The
  starter file is checked with Blender 4.2.23 and 5.2.4; this page's pictures are 5.2's.
- **Rance Browser**, `rance-browser.exe` in the game's `xsystem4` folder. A model of a mod's own
  opens there since its 1.5.0, in RQ MOD's package from loader 2.73.0.
- **The starter file**, `models/starter.blend` in the
  [mod template](https://github.com/RQ-Modding/rq-mod-template). A mod made from the template has
  it; delete the `models` folder if the mod draws no model. Blender's files stay out of the mod's
  release zip, and the `.glb` they export goes in.

## 1. The starter file

Open `models/starter.blend`. It holds:

- the collection **Model**, what is exported: the creature, one mesh of boxes with two materials,
  its armature `Rig` with five bones, and five actions named as RQ MOD plays them;
- the collection **Sizes**, never exported: boxes as big as the game's Cockroach and Zombie in a
  fight, and as Rance's figure on the map;
- a text, **Read me** (in the Scripting workspace), saying the same in short.

![The starter in Blender 5.2: the creature beside the Sizes boxes, and the Properties editor on the collection Model with its exporter](/mod-models/blender-starter.png)

| Action | Frames | What plays it |
| --- | --- | --- |
| `taiki` | 0 to 60 | Standing, round and round: a monster, the party's figure |
| `kougeki` | 0 to 24 | A monster's attack |
| `daikougeki` | 0 to 36 | A monster's big attack (without one, the attack plays) |
| `damage` | 0 to 16 | A monster being hit |
| `aruki` | 0 to 24 | The party's figure walking |

The model faces Blender's front, -Y (**Numpad 1** looks at it from there), stands on the ground at
the origin, and is measured in metres. The scene runs at 30 frames a second from frame 0, as the
game does.

## 2. Your model in its place

Make your model in the collection **Model**, in the creature's place, or delete the creature and
bring yours in. What the game draws:

- **Meshes and materials:** any number of each, up to 200,000 triangles in all.
- **Colours.** The game draws a material's **Base Color** as it is: a colour, or a picture (PNG or
  JPEG, up to 4096 pixels a side) through an Image Texture node. No light falls on a model, so
  shade and shine are painted in, as the creature's two flat colours show; metallic, roughness and
  emission are left out. A picture's alpha, linked to the shader's **Alpha**, makes parts
  see-through.
- **Both sides.** A new material in Blender draws both sides of its faces (in the material's
  **Settings**, **Backface Culling**, **Camera** off), and the game does the same: a cape or a leaf
  shows from behind. Tick it for a closed mesh to draw one side, as the game draws most of its
  monsters; shadows then fall on it too.
- **Bones.** One armature: the mesh follows it through an **Armature** modifier and a vertex group
  per bone, as the creature does (select the mesh, then the armature, **Ctrl+P**, **With Automatic
  Weights**). A point follows at most 4 bones, which is what Blender exports by default, and a model
  has at most 308 bones. Keep the armature's scale the same on X, Y and Z (**Ctrl+A**, **Scale**,
  applies it). An animation may grow or shrink a bone (since 2.89.0), the same on X, Y and Z: scale
  it with **S** alone.
- **No bones.** A model with no armature is drawn too: still, or its objects moved by animations of
  their own (a crystal that spins).
- **The size.** A monster is drawn at its file's size: the Sizes boxes show the Cockroach's and the
  Zombie's in a fight, and the creature is as tall as the Zombie, 0.67 m. The party's figure is
  drawn at twice its file's size, as the game draws Rance's: a file as tall as the box "Rance's
  figure" (1.78 m) stands as tall as Rance. `scale` in the Lua line changes either.
- **The outline.** The game draws a black outline around each mesh, 0.003 thick. The creature's
  mesh has it as its custom property `rq_edge` (the **Object Data** tab, the green triangle, under
  **Custom Properties**): red, green and blue from 0 to 1, then the size. A text property `rq_flags`
  of `no_edge` draws a mesh with none.

## 3. The animations

Each moment is an action, found by its name:

| Moment | Its action | Needed |
| --- | --- | --- |
| A monster standing | `taiki` | Yes |
| A monster's attack | `kougeki` | Yes |
| A monster's big attack | `daikougeki` | No: the attack plays |
| A monster being hit | `damage` | Yes |
| The party's figure standing | `taiki` | Yes |
| The party's figure walking | `aruki` | Yes |
| An object on the map standing | `idle` | No: it stands still |
| An object on the map, stepped on | `touch` | No |

- A name ending in `_` and the moment's name works too (`slime_taiki`), as the game names its own.
  The Lua line's `motions` names any other.
- Each plays from its first frame to its last at 30 frames a second: the standing and the walk round
  and round, so their last frame matches their first, and the others once.
- An attack's hit lands where its base monster's does, 60% into the animation for most of the
  game's monsters; `hit` in the Lua line gives another.
- **A new action.** In the **Animation** workspace's Dope Sheet, set to **Action Editor**, with the
  armature selected: **New** copies the action shown. Rename it, key its bones, then press **Push
  Down**, which puts it on an NLA track of its own. Blender's exporter writes the actions on the
  armature's tracks and the one it shows: an action on no track is left out. The starter's tracks
  are muted (their ticks off, in the Nonlinear Animation editor), so only the action shown plays in
  Blender.

![The starter's five actions in the Nonlinear Animation editor, each on a track of its own, the attack shown at frame 13](/mod-models/blender-nla.png)

## 4. Export it

The collection **Model** has an exporter with RQ MOD's settings. In the Properties editor's
**Collection** tab (the white box), under **Exporters**, **Export All**, or the export button by
**glTF 2.0**, writes `my-model.glb` beside the `.blend`; its **File Path** changes the name.
**File**, **Export All Collections** does the same, and **File**, **Export**, **glTF 2.0** opens with
the same settings, which the file keeps.

From another file or program, export glTF 2.0 with:

- **Format** glTF Binary (`.glb`), or glTF Separate (a `.gltf` with its files beside it);
- **Include**, **Custom Properties** on, for `rq_edge` and `rq_flags`;
- no compression: a compressed file is refused;
- images as PNG or JPEG (Blender's **Automatic**): WebP is refused;
- **Animation** in **Actions** mode, sampled on every frame.

## 5. Check it in Rance Browser

In Rance Browser's **3D models** tab, **Open a model, room or effect file...** (or a drop
of the file on the window) draws the model as the game will, with every animation. On the right:

- what RQ MOD says of the file: each **error** in red (the game would refuse it: what is wrong and
  where), each **note** in grey (it loads with something left out);
- what the model holds: meshes, triangles, bones, pictures, its box in metres, each animation;
- **As a monster**: the animation each moment of a fight plays, and the game monster it is based
  on; on a fight background (the list over the view) the two stand as a fight of three places them,
  so the sizes compare;
- **From a mod**: the Lua lines for a monster, an object's look and the party's figure, each with
  **Copy**.

The window reads the file again when it changes: export again from Blender and it shows at once.

![Rance Browser's 3D models tab on the starter's export: its report, its moments as a monster beside the Cockroach on a fight background, and the Lua lines](/mod-models/browser.png)

From a command line, `rance-browser.exe --check-model models\my-model.glb` prints the same report;
it ends with 3 when RQ MOD would refuse the file.

## 6. In the game

Put the `.glb` in the mod's folder, such as `models/my-model.glb`, and call one of these at the
mod's top level:

```lua
-- A monster of the mod's own: the Cockroach's attack effects, shadow kind and hit timing.
local CREATURE = rq.monster.model({ id = "mymod:creature", base = 100122, file = "models/my-model.glb" })
rq.monster.define({ id = "mymod:creature", base = rq.ids.monster.COCKROACH, name = "Creature",
  model = CREATURE })

-- A look for the mod's objects on a quest's map: it plays its attack when the party steps on it.
rq.dungeon.look({ id = "mymod:creature-look", file = "models/my-model.glb",
  motions = { idle = "taiki", touch = "kougeki" } })

-- The party's figure on a quest's map.
rq.dungeon.figure({ id = "mymod:creature-figure", file = "models/my-model.glb" })
```

- `base` is the game model whose attack effects, shadow kind and hit timing the monster takes
  (Rance Browser's **Its base**, or `rq.monster.models()`). `scale` (1 for a file), `x`, `y` and `z`
  place it; `motions` and `hit` are as above; `effects` gives it attack effects of its own
  ([A monster's attack effect](./animations#a-monsters-attack-effect)), and a 3D effect of the mod's
  own can play on its bones ([Effects in a fight](./fight-effects)).
- The file is read and checked at the call. An error names its first problems; `logs\rqmod.log`
  lists every one, with the notes and the animation each moment plays.
- A monster shows from the next fight that loads it, a look on the cells drawn after the call, and
  the figure from the next map, or on this one as soon as it stands still. `rq.chara.figure` gives
  one character a figure of its own, while it leads the party.
- The file stays in memory while the game runs (`rq.debug.stats()`'s `model_mb`). The game's Burner
  as a file (5,062 triangles, 41 bones, 7 pictures, 855 KB) is read in about 3 ms, and built in
  about 7 when a fight first shows it.

[Monsters and enemy groups](./monsters) defines monsters and their groups, and
[Quests and maps](./quests-maps#objects-on-a-map) places objects and sets the figure.

## Animations for a game monster

`rq.monster.model`'s `animations` moves one of the game's monsters with animations of the mod's
own: the game draws its own mesh and pictures, and the file's animations move its bones, found by
their names.

1. Export the monster from Rance Browser and open it in Blender, as
   [Game models in Blender](./game-models) shows.
2. Make actions on its armature: named as the moments they play, or as you like (`dance`).
3. Delete the game's meshes, or export with **Include**, **Selected Objects** and the armature
   alone selected: the file holds bones and animations, none of the game's model.
4. Check it: `rance-browser.exe --check-model models\roach-dance.glb --animations-for gokiburi`
   draws the game model with the file's moves.

```lua
local DANCER = rq.monster.model({ id = "mymod:dancer", base = 100122,
  animations = "models/roach-dance.glb", motions = { attack = "dance" } })
```

- A moment with no animation of its name in the file plays the game's own; one moment at least
  plays the file's.
- Bones move, turn and, since 2.89.0, grow or shrink the same on their three axes; a bone sized
  along one axis is refused. A bone the file lacks keeps its place from its parent (a note).
- `motions`' `walk` (since 2.89.0) is no moment of a fight: it is the walk a figure made from the
  model plays on a quest's map. A game model with no walk, a character's or a monster's, can walk
  there with an animation named `aruki` (or one `motions.walk` names); see
  [Characters](characters.md#the-figure-on-the-map).
- Blender's importer turns the bones' rest another way; that changes nothing. A joint moved more
  than a millimetre from the game's bends the mesh about the new place (a note).

## What RQ MOD refuses, and what it leaves out

A file is refused, with the reason, for:

- compression (Draco, meshopt) or an extension the game does not read;
- no mesh to draw;
- more than 200,000 triangles, more than 308 bones, a point that follows more than 4 bones, or a
  second armature;
- a bone sized unevenly at rest, or an animation that sizes a bone along one axis (or more than a
  hundred times);
- a picture that is not PNG or JPEG, or over 4096 pixels a side;
- more than 64 MB, or a file or picture outside the mod's folder.

A file loads, with a note in the log and in Rance Browser, leaving out:

- shape keys, lines and points, and every scene but its main one;
- metallic, roughness and emission;
- a picture's clamp or mirror: the game repeats every picture past its edges;
- in a model with an armature, an animated object that is no bone.

Two animations of one name are kept, the second with a number.

## Things to know

- **Custom properties** (`rq_edge`, `rq_flags`) go on the mesh, in its **Object Data** tab: an
  object that has custom properties of its own has those read in their place.
- **`rq_flags` replaces** what the material gives: beside `no_edge`, write `both` for a mesh drawn
  on both sides and `alpha` for a blended one.
- **What a mod ships** is its own work. A game model exported by Rance Browser belongs to
  AliceSoft: compare sizes and moves with it, and never ship it or a model made from its mesh or
  pictures. An animations file ships bones and animations only.

The reference has every rule and error: [`rq.monster.model`](../reference/api/rq.monster.md#rqmonstermodel),
[`rq.dungeon.look`](../reference/api/rq.dungeon.md#rqdungeonlook),
[`rq.dungeon.figure`](../reference/api/rq.dungeon.md#rqdungeonfigure) and
[`rq.chara.figure`](../reference/api/rq.chara.md#rqcharafigure).
