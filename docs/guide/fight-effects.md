# Effects in a fight

A fight shows its effects in two ways. The game's own are Flash animations played flat over the
fight: a skill's effect, a monster's attack, a breath over the whole screen. Since loader 2.77.0 a
mod can also draw an effect inside the fight's 3D, among the monsters: pictures that face the
camera, small models and a shake of the camera, from a file of its own.

This page shows both: which of the game's effects a mod can give its own file, and how a 3D effect
is made, checked in Rance Browser and played from a mod.

![A 3D effect of a mod's own in a fight: a ring of light growing round a Burner, and sparks bursting from it](/fight-effects/game.png)

| | Flash animations | 3D effects |
| --- | --- | --- |
| Drawn | flat, over the fight | in the fight's 3D, with the monsters |
| Made from | frames drawn in any program, built by `rqmod-aff` | a JSON file, with PNG pictures and glTF models |
| Played | by the game, for a skill (`ef`) or a monster's attack (`effects`); or by `rq.image.play_flash` | by `rq.battle.play_effect`, on an enemy, one of its bones or a point |
| Since | 2.63.0 | 2.77.0 |

## The game's effects

The game plays a Flash file for a skill used in a fight and for some monsters' attacks. A mod
gives its own file to one of them, or replaces one of the game's; [Animations](./animations) shows
how to draw the frames and build the file with `rqmod-aff`.

- **A skill's effect.** A skill's `ef` names the file a fight plays for it,
  `Data/Flash/Battle/<ef>.swf`. A skill of the mod's own (`rq.skill.define`) can name a file the
  mod adds under that name with `rq.image.add_flash`
  ([A skill's own effect](./animations#a-skills-own-effect)).
- **A monster's attack.** A monster's attack plays a file of `Data/Flash/Monster`, chosen by its
  model. A model of the mod's own names its own with `rq.monster.model`'s `effects`, one for its
  attack and one for its big attack, at the monster or over the screen
  ([A monster's attack effect](./animations#a-monsters-attack-effect)).
- **One of the game's, replaced.** A file added under the name of one of the game's plays in its
  place in every fight ([Replacing one of the game's](./animations#replacing-one-of-the-games)).

Rance Browser's **Flash** tab plays each of the game's files and names it as these calls take it.
Its **3D models** tab names each monster model's attack effects, each a button that opens the file
in the Flash tab.

## A 3D effect

A 3D effect is a JSON file in the mod's folder, with the pictures (PNG) and models (glTF) it names
beside it. Each of its objects is drawn from its first frame up to its end, at 30 frames a second:

- a **billboard**: a picture, or several shown in turn, that always faces the camera;
- a **model**: a glTF file's meshes, unlit, with no bones;
- a **shake**: the fight's camera shaken as the game shakes it.

A billboard or a model has `count` particles, each a copy of it. They stay at a place, go from one
place to another, or are born along the way and leave on their own ways; they grow, shrink, fade,
turn, orbit and bow as their life goes on.

### What you need

- **A text editor.** The file's `$schema` line names the
  [effect schema](/schemas/effect.schema.json), so an editor such as VS Code completes its keys and
  marks a wrong one ([Editor setup](./editor-setup)).
- **Pictures**, PNG with transparency, at most 1024 pixels a side: a spark, a ring, a soft dot.
  Drawn on black and blended with `"add"`, as fire and light are, a picture needs no transparency.
- **Models**, if any: a `.glb` or `.gltf` with no bones, exported from Blender as for
  [A model of your own](./mod-models).
- **Rance Browser**, `rance-browser.exe` in the game's `xsystem4` folder, which plays the file on a
  monster in a fight frame by frame.

### 1. The file

This effect, `effects/burst.json`, is the one in the picture above: sparks born at the enemy's
middle that rise and spread, and a ring of light at its middle that grows from half a metre to three
and fades.

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/effect.schema.json",
  "objects": [
    {
      "name": "sparks",
      "frames": [0, 30],
      "count": 40,
      "move": "emitted",
      "from": { "target": [0, 0.5, 0] },
      "to": { "target": [0, 1.5, 0] },
      "emit": { "frames": [0, 20], "life": 24, "length": 1, "spread": [20, 100] },
      "pictures": ["spark-0.png", "spark-1.png", "spark-2.png", "spark-3.png"],
      "picture_frames": 3,
      "size": [0.35, 0.1],
      "fade_out": 8,
      "blend": "add"
    },
    {
      "name": "flash",
      "frames": [0, 12],
      "move": "fixed",
      "from": { "target": [0, 1, 0] },
      "pictures": "ring.png",
      "size": [0.5, 3],
      "fade_out": 10,
      "blend": "add"
    }
  ]
}
```

- `frames` is when the object is drawn: from its first frame up to its end, at 30 a second. An
  emitted object goes on until its last particle's life ends, here frame 44 (born up to frame 20,
  each living 24). The effect lasts from its objects' first frame to their last end, here 44
  frames, about a second and a half.
- `kind` is `"billboard"` (the default), `"model"` or `"shake"`. A shake takes only `name`, `kind`
  and `frames`: its strength is the game's.
- `count` is how many particles; `move` how they go:
  - `"fixed"`: each at `from`;
  - `"straight"` (the default): from `from` to `to` over the object's frames, `ease` saying how
    (1 evenly, 2 slow then fast, -2 fast then slow);
  - `"emitted"`: born along the line from `from` to `to` over `emit`'s `frames`, each living `life`
    frames and going `length` metres at an angle from that line between `spread`'s two (0 along
    it, 180 back).
- `pictures` is a billboard's PNG, or a list of them shown in turn, `picture_frames` frames each.
  `model` is a model's `.glb` or `.gltf`.
- `size` is a billboard's width in metres (its height follows its picture's) or a model's scale,
  a number or `[start, end]` over each particle's life; `sizes` gives one a frame. `stretch`
  multiplies it across and up.
- `fade_in` and `fade_out` are the frames a particle takes to show and to fade before its end.
- `turn` turns it round x, y and z in degrees over its life; `orbit` sends it round its way at a
  distance (`{ "y": { "angle": [0, 720], "distance": 0.6 } }`); `arc` bows its way up or aside at
  its middle. A fixed object with an orbit turns round its place, and one with an arc hops on it.
- `blend` is `"normal"`, or `"add"`, which lightens what is behind as fire and light do.
- `up` and `anchor` stand a billboard: `"up": "y"` keeps it upright, `"move"` turns it along its
  way, `"particle"` along each particle's own; `"anchor": [0, -1]` puts its bottom's middle on its
  place.

The schema describes each key with its range and default.

### 2. Places

The fight's 3D is in metres: x to the view's right, y up and z away from the camera. The enemies
stand on the ground at 0 m: the front three at x -1, 0 and 1, the back two at x -0.65 and 0.65 and
z 1. The camera stands 3.4 m before the middle one and 0.7 m up, so a place more than about a metre
and a half to a side is out of the view.

`from` and `to` are places:

| Place | Where |
| --- | --- |
| `[x, y, z]`, `{ "point": [x, y, z] }` | that point of the fight |
| `{ "target": [x, y, z] }` | that far from where it plays: the enemy's place on the ground, or the play's point |
| `{ "bone": "B_head", "offset": [x, y, z] }` | that bone of the enemy, moving with it, and the offset in metres from it |
| `{ "bone": "" }` | the bone `rq.battle.play_effect`'s `bone` names; the enemy's place when it names none |
| `{ "random": 0.3 }`, `{ "random_up": 0.3 }` | that far in a random direction, or a random direction upwards |
| `[{ "bone": "" }, { "random": 0.2 }]` | up to three, added |

A monster's bones are named by its model: `rq.battle.bones(on)` lists them in a fight, and Rance
Browser's 3D tab shows them. A bone the monster lacks puts that place at its place. A file meant
for any monster names its bone `""` and lets the play choose it.

### 3. Check it in Rance Browser

In Rance Browser's **3D models** tab, **Open a model, room or effect file...** (or a drop of the
file on the window) reads a `.json` whose top level has `objects`, or any `.json` in a folder named
`effects`, as RQ MOD reads an effect. It plays it on the monster shown, in a fight: the Cockroach on
the Cave's background by the fight's camera when the model shown is no monster.

![Rance Browser's 3D models tab playing the burst on the Cockroach at frame 10: the effect's objects, particles and files on the right, the frame's slider, and the two Lua lines](/fight-effects/browser.png)

On the right are RQ MOD's errors and notes, the effect's objects, particles, files and frames, and:

- a slider over its frames, **Play** and **Pause**, **From its start** and **Again**;
- **Its bone**: the bone its places named `""` are on, from the model's bones;
- **At a point, not on the model**: the play's `at` in the place of `on`;
- the `rq.battle.effect` line and the `rq.battle.play_effect` line, each with **Copy**.

The tab reads the file again when it changes: save it and the view shows it at once.

From a command line, `--check-model` prints the same, plays the file through every frame and ends
with 3 when RQ MOD would refuse it; `--shot 3d` draws it at a frame, on a bone or at a point:

```
rance-browser.exe --check-model effects\burst.json
rance-browser.exe --shot 3d burst.png --effect effects\burst.json --frame 10
rance-browser.exe --shot 3d burst-at.png --effect effects\burst.json --frame 10 --at 0.8,0,0
```

`--bone NAME` puts the places named `""` on that bone of the monster shown.

### 4. Play it in a fight

Make the effect at the mod's top level with `rq.battle.effect`, which reads and checks the file and
raises an error naming what is wrong. `rq.battle.play_effect` plays it in a fight: on an enemy
(`on`, its place 1 to 5), which it follows as it moves, or at a point (`at`).

A skill of the mod's own plays it on the enemy it hits from its `on_use`: `ctx.target_unit` is 11 to
15 for an enemy, so its place is that less 10.

```lua
rq.battle.effect({ id = "mymod:burst", file = "effects/burst.json" })

rq.skill.define({ id = "mymod:burst_strike", kind = "special", name = "Burst Strike", target = 2,
  desc = "Sparks and a flash.$One enemy.",
  on_use = function(ctx)
    rq.battle.play_effect("mymod:burst", { on = ctx.target_unit - 10 })
    ctx:damage(300)
  end })
```

From a job (`rq.spawn`), `wait = true` holds it until the effect ends:

```lua
rq.spawn(function()
  rq.log(table.concat(rq.battle.bones(2) or {}, ", "))          -- the enemy at place 2's bones
  rq.battle.play_effect("mymod:burst", { on = 2, wait = true })  -- held here until it ends
  rq.battle.play_effect("mymod:burst", { at = { 0, 0, 0.5 } })   -- at a point
end)
```

- `play_effect` gives back the play's handle, with `frame()`, `playing()` and `stop()`, or nil and
  the reason when it cannot play: outside a fight, no monster at the place, 64 effects playing
  already.
- An effect plays at the game's speed (Config's and `rq.speed`) and ends by itself; the fight's end
  ends every one still playing.
- `rq.battle.effects()` lists the mods' effects, each with its objects, particles, files, frames and
  the bones its places name.
- Called again by the mod with another file, an id plays the new one from then on, and the plays
  of the old one stop.

**Cost:** nothing while no effect plays. The file is read and checked at the call (under half a
millisecond for the burst and its five pictures); its pictures and models go to the graphics card at
its first play in a fight, in under half a millisecond. With 64 effects playing at once, the time
between a fight's frames was the same as with none.

## What RQ MOD refuses

`rq.battle.effect` raises an error, and changes nothing, for:

- a file outside the mod's folder, missing, not JSON, or larger than 256 KB;
- a key the schema does not know, or a value out of its range, each named with its object;
- a picture that is not a PNG beside the file, or larger than 1024 pixels a side; a model that is
  not a `.glb` or `.gltf`, has bones or has no mesh;
- more than 64 objects, 2000 particles together, 64 files, or 16 million pixels in the pictures
  together;
- an emitted object with no `emit`, a billboard with no `pictures`, a shake with pictures.

`logs\rqmod.log` lists every problem with the notes: what loads but may not be meant, such as a
model's animations (an effect never plays them), an orbit whose angle stays 0, or an emitted object
whose `from` and `to` are the same place.
