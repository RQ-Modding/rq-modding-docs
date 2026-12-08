# Learning 3D

Rance Quest's monsters, the party's small figures on the map, the dungeon rooms and the fight
backgrounds are 3D models. This page explains the words for what a model is made of, each with a
picture of one of the game's models: where Rance Browser shows it, and where it is in Blender.
[Game models in Blender](./game-models) then opens one there, step by step, and [A model of your
own](./mod-models) makes one for a mod.

The pictures show Rance's figure (`shujinkou` in the game's files), a bear (`kuma`) and a dungeon
room, as Rance Browser and Blender 5.2 draw them.

## Mesh

A model's surface is a **mesh**: points (vertices) joined into triangles. Rance's figure has 16
meshes (the body, the head, the hair, the cape, each piece of armour) with 4,468 triangles in all.

![Rance's figure in Blender with its triangles drawn (the Wireframe overlay)](/3d/mesh.png)

- **In the game:** a model's folder holds a POL file with all its meshes. Rance Browser's 3D models
  tab counts them under the model's name ("16 meshes · 4468 triangles").
- **In Blender:** each mesh is an object. Select one and press **Tab** for Edit Mode, where its
  points and edges show. **Overlays**, **Wireframe** draws every mesh's triangles.

## Texture and UV

A **texture** is a picture painted over a mesh. Each point of the mesh has a **UV**: where it sits
on the picture, from 0 to 1 across and down. Each triangle shows the part of the picture its three
points' UVs cut out, stretched over it.

![The picture of Rance's body, with each triangle of the body laid where its UVs put it](/3d/uv.png)

- **In the game:** the pictures are files in the model's folder (`ransu_karada.png` for Rance's
  body), and the UVs are in the POL. The pictures repeat past their edges, so a UV of 1.25 shows
  the same spot as 0.25. Rance Browser lists a model's pictures under **Its textures**; a click opens
  one in the 3D textures tab.
- **In Blender:** the **UV Editing** workspace (the tabs at the top): the picture on the left with
  the UVs of the mesh in Edit Mode, the model on the right.
- **In a mod:** `rq.image.texture` puts a picture of yours, or new colours, in the place of a game
  model's texture ([A monster in new colours](./model-textures)).

## Material

A **material** says how a mesh is drawn: which pictures, whether parts are see-through, whether
both sides show, whether light falls on it. The game also gives some meshes an outline, a light map
(a second picture of light and shade laid over the first, as the rooms have), a picture that
scrolls (water, lava) or a glow that adds to what is behind it.

- **In the game:** in the POL and in the names of its meshes (`(alpha)` for see-through, `(both)`
  for both sides), with an `.opr` file for the outline and the scrolling and an `.amt` file for
  shine. Rance Browser's **Outline** and **Light map** boxes turn those two off and on.
- **In Blender:** the **Material** tab of the Properties editor (the red ball), or the **Shading**
  workspace. What glTF has no word for is kept in custom properties named `rq_...` (see
  [what Blender does not show](./game-models#what-blender-does-not-show)).

## Bones and skeleton

**Bones** are invisible sticks inside a model that move its points. A model's bones together are
its **skeleton**; Blender calls it an **armature**. Each bone hangs from another (a hand from a
forearm, the forearm from an upper arm), so turning one carries the ones below it.

![Rance's figure, and the same with Bones on in Rance Browser: 114 bones, the cape's included](/3d/skeleton.png)

- **In the game:** in the POL. Rance's figure has 114 bones, named as 3ds Max names them
  (`Bip01 Spine`, `Bip01 R Hand`), with its cape's own (`manto_...`). Rance Browser's **Bones** box
  draws them.
- **In Blender:** select the armature and choose **Pose Mode** to turn its bones.
- **In a mod:** a model of the mod's own has an armature of its own, of up to 308 bones, and
  `rq.monster.model`'s `animations` moves a game model's own bones with the mod's animations
  ([A model of your own](./mod-models)).

## Weights

**Weights** say how much each bone pulls each point: 1 moves the point with that bone, 0 not at
all, and a point between two bones (an elbow, a waist) is pulled by both. Moving points by bones
is called skinning.

![Weight Paint in Blender on Rance's body for the bone Bip01 Spine1: red where it pulls fully, through yellow and green, to blue where it does not pull](/3d/blender-weights.png)

- **In the game:** in the POL. The game moves a point by at most 4 bones.
- **In Blender:** each bone's weights are a **vertex group** of the mesh (the Object Data tab, the
  green triangle). Select the mesh, choose **Weight Paint** mode and click a group to see it.
- **In a mod:** a point of a mod's model follows at most 4 bones, as Blender exports by default.
  Selecting the mesh, then the armature, then **Ctrl+P**, **With Automatic Weights** binds the mesh
  to the armature and paints first weights to start from.

## Rest pose

The **rest pose**, or bind pose, is where the bones stand when the weights are given: the mesh as
it was modelled. An animation moves each bone away from its rest, and the points follow by their
weights.

- **In the game:** in the POL, each bone's place at rest. The game's own bones only move and
  turn; none grows or shrinks.
- **In Blender:** the armature's **Object Data** tab (the running figure) switches between **Pose
  Position** and **Rest Position**; **Edit Mode** on the armature moves the bones' rest.
- **In a mod:** keep the armature's scale the same on its three axes (**Ctrl+A**, **Scale**,
  applies it). Since RQ MOD 2.89.0 an animation may grow or shrink a bone, the same on its three
  axes (**S** alone, not **S** and an axis), and the bones under it with it: a head drawn larger, a
  fist that swells. RQ MOD refuses a bone sized along one axis.

## Animation and keyframes

An **animation** says where each bone is at each moment; each stored moment is a **keyframe**.
The game keeps one for every frame, at 30 frames a second.

![Seven frames of Rance's walk, every third frame from 22 to 40](/3d/walk-cycle.png)

- **In the game:** a MOT file per animation, named after the model and the move: `taiki`
  (standing), `aruki` (walking), `kougeki` (attacking), `daikougeki` (a big attack), `damage` (being
  hit). The game often plays part of one, once or in a loop: Rance's walk is frames 22 to 42 of
  its 43, his standing 61 to 541 of 605. Rance Browser's motion list says which frames the game
  plays and how, and plays them.
- **In Blender:** each animation is an **action**, named after its MOT (`aruki`, `taiki`). The
  **Animation** workspace's Dope Sheet, set to **Action Editor**, picks the action and shows its
  keyframes.
- **In a mod:** RQ MOD finds a model's actions by the same names: `taiki`, `kougeki`,
  `daikougeki` and `damage` for a monster, `taiki` and `aruki` for the party's figure
  ([A model of your own](./mod-models)).

## Texture animation

Some motions change a mesh's picture frame by frame instead of moving bones: a face that changes in
an attack, a coin that glints.

![A bear's attack at frame 1 and at frame 15: its face is another picture](/3d/texture-animation.png)

- **In the game:** a `.txa` file beside the MOT says which picture shows on each frame, from the
  pictures named `face.png`, `face[1].png`, `face[2].png` and so on. Some motions also fade or tint
  a mesh, from an `.mpr` file. Rance Browser plays both.
- **In Blender:** glTF has no place for either, so Blender plays neither. An exported model keeps
  the `.txa` lists in its `rq_motions` property and the pictures as images.

## Walk mesh

A room's **walk mesh** is an invisible floor: the game finds the party's height on it, keeps them
inside its edges and finds paths across it.

![A dungeon room in Rance Browser with Walk mesh on: the blue lines are where the party can walk](/3d/walk-mesh.png)

- **In the game:** a mesh of the room named `collision`, which the game never draws. Rance
  Browser's **Walk mesh** box draws it over the room.
- **In Blender:** an object named `collision`, drawn like the others; hide it (its eye in the
  Outliner) to see the room.
- **In a mod:** a room of the mod's own has one, the object named `walk` or `collision`
  ([A room of your own](./mod-rooms)).

## Baked light

**Baked light** is light and shade worked out once and kept in a room's colours, so the darker
corners and the glow of a lamp cost nothing as the game draws.

- **In the game:** a room keeps it in its points' colours and in a light map, a second picture of
  light and shade laid over the first. Rance Browser's **Light map** box turns the light map off
  and on. The map's own lights fall on the room as well.
- **In Blender:** a colour attribute (the Object Data tab's **Color Attributes**), painted in
  Vertex Paint mode or baked by Cycles. A material uses it through a **Color Attribute** node.
- **In a mod:** the room starter keeps its light in the colour attribute `Light`, which each
  material multiplies by its colour ([A room of your own](./mod-rooms#3-your-room-in-its-place)),
  and the fight starter the same way
  ([A fight background of your own](./fight-backgrounds#3-your-background-in-its-place)).

## Light, ambient and fog

A **light** shines from one way: a side of a model turned to it is lit, a side turned away is in
shade. The **ambient** is the light that is everywhere, how bright that shade is. **Fog** fades
what is far into a colour, as haze does.

- **In the game:** a fight's 3D is drawn unlit and with no fog. Its backgrounds carry their light
  baked, and the monsters are drawn by their pictures alone.
- **In Blender:** a Sun lamp lights the scene from its way, and the World's colour lights it
  everywhere, in Material Preview and Rendered shading.
- **In a mod:** a fight background of the mod's own can give its fight a light, an ambient and a
  fog in its Lua line, which light the background and the monsters on it alike
  ([A fight background of your own](./fight-backgrounds#6-in-the-game)). RQ MOD takes them from the
  line, not from the file.

## glTF

**glTF** is the open format most 3D programs read and write: meshes, pictures, skeletons and
animations in one file. Its binary form, a `.glb` file, is what Rance Browser writes when it
exports a model, and Blender, Godot, three.js and many other programs open it.

What a game model has that glTF has no word for (the outline, the light map, the texture
animations, the frames the game plays) goes into the file's extras, which Blender keeps as custom
properties named `rq_...`.

A mod's own model is a glTF file too, exported from Blender into the mod's folder, which RQ MOD
reads as it is ([A model of your own](./mod-models)).
