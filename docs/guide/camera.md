# The camera

Since loader 2.83.0 a mod can take the 3D view's camera, on a quest's map and in a fight: show the
gate a lever opens, look down on the party while a scene plays, come close to a boss as its fight
begins. While the mod holds the camera, the game's own camera goes on out of sight (on the map it
follows the party) and the view draws the mod's pose. When the mod gives it back, the view eases
back to where the game's camera is by then.

Set `loader` to `2.83.0` in the mod's `mod.json`. The calls are in the reference's
[`rq.camera`](../reference/api/rq.camera.md); a boss's entrance also uses
[`rq.battle.on_shown` and `rq.battle.motion`](../reference/api/rq.battle.md).

## A move

`rq.camera.move` eases the camera from where it is to a pose, in `ms` milliseconds. Here, from a job,
it stands a cell from the party and 3 m up, looks at the party a metre above its feet, holds there
two seconds, then gives the camera back:

```lua
rq.spawn(function()
  local p = rq.dungeon.grid().player
  rq.camera.move({ to = { cell = { p.x + 1, p.z }, up = 3 }, look = { party = true, up = 1 }, ms = 1200, wait = true })
  rq.wait(2000)
  rq.camera.release({ ms = 800, wait = true })
end)
```

![A quest's map seen from beside the party: Rance from behind, a lit corridor and a door ahead](/camera/map.png)

- A move holds the camera for the mod when nobody holds it. `rq.camera.hold()` holds it where it is,
  with no move.
- With `wait = true` the call returns at the move's end. While it waits the game waits with it, as
  under a scene: the party does not walk and the player's input is held. Without `wait` the move goes
  on by itself and the player can walk under it.
- `rq.camera.release` eases the view back to the game's camera, following it if the party walks
  meanwhile, then gives the camera back. `ms = 0` gives it back at once.
- `ease` is how a move goes over its time: `"in_out"` (the default) starts and ends slowly,
  `"linear"` goes evenly, `"in"` starts slowly and `"out"` ends slowly.

## Points and angles

A point is `{ x, y, z }` in metres as the game gives them, y up, or a place in the view:

- On a quest's map, `{ cell = { x, z } }` is a cell's middle on its floor (a cell is 4 m wide, so
  cell 10, 6's middle is at 42, 26), and `{ party = true }` is the party's figure at its feet, where
  it stands at the call. [Rance Browser](file-browser.md) names each cell of a room under the mouse.
- In a fight, `{ on = 1 }` to `{ on = 5 }` is the enemy at that place, at its feet.
- Each takes `up`, metres above it.

A pose has `to` (where the camera stands) and either `look` (a point it looks at) or `pitch` and
`yaw`, in degrees: a yaw of 0 looks along +z and 90 along -x, a pitch below 0 looks down. `roll`
tilts the picture, and `fov` is the field of view in degrees across, `false` for the game's again. A
field a pose leaves out keeps what the camera had.

On the map the game's camera looks down at the party at 52 degrees, as far out as the player zooms,
60 degrees across. In a fight it stands at `{ 0, 0.7, -3.4 }` and looks along +z, 40 degrees across,
at the enemies near `{ 0, 0, 0 }`. `rq.camera.get()` reads the camera: the pose drawn, who holds it,
and while a mod holds it, `game`, where the game's camera would be.

## A path

`path` passes through up to 64 poses in turn along a smooth curve, each taking an equal share of
`ms`. With `look` on each, the camera keeps its eye on the party while it circles it:

```lua
local p = rq.dungeon.grid().player
rq.camera.move({ path = {
  { to = { cell = { p.x - 1, p.z - 1 }, up = 3 }, look = { party = true } },
  { to = { cell = { p.x + 1, p.z - 1 }, up = 4 }, look = { party = true } },
  { to = { party = true, up = 20 }, pitch = -88, yaw = 0 },
}, ms = 3000, wait = true })
```

## A lever that shows its gate

A quest object's function is a place the game waits for, so the camera can fly to what the lever
opens, show it and come back before the party walks on. The gate's cell is the room's own; Rance
Browser's room view names it.

```lua
local GATE = { 24, 14 } -- the gate's cell in the area's room

local function lever(ctx)
  rq.quests.set_run({ no_warp = { south = false } })
  rq.camera.move({ path = {
    { to = { party = true, up = 8 }, look = { cell = GATE } },
    { to = { cell = { GATE[1] - 2, GATE[2] }, up = 4 }, look = { cell = GATE, up = 1 } },
  }, ms = 2500, wait = true })
  rq.scene.play(function(s) s.narrate("The gate grinds open.") end)
  rq.camera.release({ ms = 1500, wait = true })
end
```

`lever` is an object's `run`, as in [A lever](new-quests.md#a-lever). A scene played while the camera
is held draws its lines over the held view.

## In a scene file

A scene file's step `camera` takes `"hold"`, `"release"` (with its `ms`) or a move with the fields of
`rq.camera.move`; it waits for the move's end unless the step has `"wait": false`:

```json
{ "format": 1, "steps": [
  { "camera": { "to": { "party": true, "up": 12 }, "pitch": -75, "ms": 1500 } },
  { "narrate": "From up here the whole cellar shows." },
  { "camera": { "path": [ { "to": { "party": true, "up": 4 }, "yaw": 90 }, { "fov": 35 } ], "ms": 1200 } },
  { "say": 2000, "text": "Down there. Let's go." },
  { "camera": "release", "ms": 800 }
] }
```

A file that held the camera gives it back at its end, so a file that ends early or forgets the
release leaves the game's camera. Away from a quest's map and a fight, the step is passed by and the
log says so. [The scene editor](scene-editor.md) has the step as **CAMERA**: Hold, Move or Give it
back, with the move's pose edited in the step's JSON.

## A boss's entrance

`rq.battle.on_shown` runs once a fight, when its 3D view has shown with the enemies in it and before
the first turn; the fight waits for it. `rq.battle.motion` plays an enemy's idle, attack, big attack
or damage as the fight plays them, and [`rq.battle.play_effect`](fight-effects.md) an effect on it:

```lua
local KING = rq.monster.no("mymod:king")

rq.battle.on_shown(function(ctx)
  for _, e in ipairs(ctx.enemies) do
    if e.monster == KING then
      rq.camera.move({ to = { -1.2, 0.9, -2.4 }, look = { on = e.on, up = 0.6 }, ms = 1200, wait = true })
      rq.battle.play_effect("mymod:roar", { on = e.on })
      rq.battle.motion(e.on, "big_attack", { wait = true })
      rq.camera.release({ ms = 800, wait = true })
    end
  end
end)
```

![A fight seen from higher and further back than the game's camera: the Burner on the stone floor beside two Cockroaches](/camera/fight.png)

- `ctx.enemies` lists the enemies shown, each with its place `on`, its roster slot `iic` and its
  monster's number `monster`.
- An attack, a big attack or a damage plays once and the enemy goes back to its idle; with `wait`
  the call returns then. A model with no big attack plays its attack, as in its turn. The game's next
  motion for the enemy (its turn, a hit) takes the place of one that plays.
- The camera can also be held in a turn, from a job or a skill's `on_use`; the fight's end gives it
  back.

## What ends a hold

- One mod holds the camera at a time. Another mod's `hold`, `move` and `release` get nil and
  `"the camera is held by"` that mod.
- The fight's end gives back a camera held in the fight, and leaving the quest's map gives back one
  held on the map. A camera held on the map stays held through a fight on it.
- `rq.on_frame` cannot wait: a move or a release with `wait` straight from it raises an error. Wait
  in a scene, a job of `rq.spawn`, an object's function or `rq.battle.on_shown`.

**Cost:** nothing while no mod holds the camera: the game's own camera calls test one flag. While a
mod holds it, its pose is set once a frame.
