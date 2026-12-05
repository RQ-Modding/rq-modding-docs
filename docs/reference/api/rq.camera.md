# rq.camera

`since 2.83.0`

The 3D view's camera, held and moved by a mod, on a quest's map and in a fight.

While a mod holds the camera, the game's own camera goes on out of sight (on the map it follows the
party) and the view draws the mod's pose. `rq.camera.move` eases the pose from where it is to
another, or through a path of them, in a time; `rq.camera.release` eases it back to the game's
camera as it is at each frame, then gives the camera back. A move holds the camera when it is not
held, and `rq.camera.hold` holds it where it is. One mod holds it at a time. A hold ends by itself
when its view goes: at the fight's end, or when the map is left.

The view is the fight's while a fight runs, else the quest's map's. A point is `{ x, y, z }` in
metres as the game gives them, y up, or a place in the view: on the map `{ cell = { x, z } }`, the
cell's middle on its floor (each cell is 4 m wide, so cell x, z's middle is at x * 4 + 2, z * 4 + 2),
or `{ party = true }`, the party's figure at its feet; in a fight `{ on = N }`, the enemy at place N
at its feet; each with `up`, metres above it. Angles are in degrees: a yaw of 0 looks along +z and 90
along -x, a pitch above 0 looks up, and a roll tilts the picture. The field of view is in degrees
across.

On the map the game's camera looks down at the party at 52 degrees, as far as the player zooms
(`rq.dungeon.camera` sets the zoom's range), 60 degrees across. In a fight it stands at
`{ 0, 0.7, -3.4 }` and looks along +z, 40 degrees across a view 1024 by 378 (about 15 high), at the
enemies, who stand near `{ 0, 0, 0 }`; the Burner is about 1 m high there.

A move or a release with `wait` returns at its end. While it waits it runs the game's frames, as the
game's own waits do, so the game waits with it: the party does not walk and the fight's next turn
does not come, the player's input held as under a scene. It can wait in a scene, a job of `rq.spawn`
or a callback the game waits for (an object's function, `rq.battle.on_shown`); straight from
`rq.on_frame` it raises an error. Without `wait` the move goes on by itself while the game runs, and
the player can walk under it.

Nothing is done while no mod holds the camera; while one does, a pose is set each frame.

```lua
rq.dungeon.on_object("mymod:lever", function(ctx)
  -- the camera flies to the gate the lever opens, shows it, and comes back
  rq.camera.move({ path = {
    { to = { party = true, up = 8 }, look = { cell = { 24, 14 } } },
    { to = { cell = { 22, 14 }, up = 4 }, look = { cell = { 24, 14 }, up = 1 } },
  }, ms = 2500, wait = true })
  rq.ui.notice("The gate is open.")
  rq.camera.release({ ms = 1500, wait = true })
end)
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.camera.hold`](#rqcamerahold) | Holds the camera of the view where it is, for the calling mod. |
| [`rq.camera.move`](#rqcameramove) | Moves the camera from the pose it has to a pose, or through a path of poses, in `ms`. |
| [`rq.camera.release`](#rqcamerarelease) | Gives the camera back to the game, easing the view back to the game's camera in `ms`. |
| [`rq.camera.get`](#rqcameraget) | Reads the view's camera: the pose drawn, and while a mod holds it the game's own. |

### rq.camera.hold

```lua
rq.camera.hold() -> true|nil, string?
```

`since 2.83.0`

Holds the camera of the view where it is, for the calling mod.

The view keeps the pose it has until the mod moves the camera or gives it back. Held again in the
same view, it stays held, and a release under way stops; held in another view (a fight after the
map), the first view's camera is given back at once.

```lua
if rq.camera.hold() then rq.after(3000, function() rq.camera.release() end) end
```

| Returns | Type | Description |
| --- | --- | --- |
| `held` | `true\|nil` | true when held. |
| `why` | `string?` | Why not: `"no 3D view: not on a quest's map or in a fight"`, `"the fight has no 3D view yet"` (before `rq.battle.on_shown`), or `"the camera is held by"` another mod. |

### rq.camera.move

```lua
rq.camera.move(opts) -> true|nil, string?
```

`since 2.83.0`

Moves the camera from the pose it has to a pose, or through a path of poses, in `ms`.

It holds the camera for the calling mod when it is not held. A move called while another goes on
starts from where the camera is then. Its points are found at the call: `{ party = true }` is where
the party stands then, not as it walks. With `look` the camera keeps looking at a point on the way;
a pose by its angles turns to them evenly. At its end the camera stays at the last pose until the
next move or the release.

Raises an error for an option it does not know or out of its range, a point that is not one of the
forms of `rq.camera`, a pose with `look` and `pitch` or `yaw`, a pose with no field, a `path` beside
a pose's fields, or `wait` straight from `rq.on_frame`.

```lua
rq.spawn(function()
  local p = rq.dungeon.grid().player
  rq.camera.move({ to = { cell = { p.x + 2, p.z }, up = 2 }, look = { party = true, up = 1 }, ms = 1500, wait = true })
  rq.camera.move({ fov = 30, ms = 800, wait = true })  -- nearer
  rq.camera.release({ ms = 1000, wait = true })
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `opts` | [`rq.CameraMove`](../types/rq.CameraMove.md) | The move. |

| Returns | Type | Description |
| --- | --- | --- |
| `moved` | `true\|nil` | true when it moves (with `wait`, when it has moved). |
| `why` | `string?` | Why not: no view or another mod's hold, as `rq.camera.hold` says, a point it cannot find there (`"to: a point by an enemy's place is in a fight"`, `"path[2].look: no monster at place 4"`), or a `look` at the camera's own place. |

### rq.camera.release

```lua
rq.camera.release(opts) -> boolean|nil, string?
```

`since 2.83.0`

Gives the camera back to the game, easing the view back to the game's camera in `ms`.

The way back follows the game's camera as it goes on (the party may walk meanwhile, without
`wait`). A move called on the way stops it and holds the camera again.

Raises an error for an option it does not know or out of its range, or `wait` straight from
`rq.on_frame`.

```lua
rq.camera.release({ ms = 1200, ease = "out", wait = true })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `opts` *(optional)* | [`rq.CameraRelease`](../types/rq.CameraRelease.md) | The way back. |

| Returns | Type | Description |
| --- | --- | --- |
| `released` | `boolean\|nil` | true when it gives it back (with `wait`, when it has); false when no mod holds the camera. |
| `why` | `string?` | `"the camera is held by"` another mod. |

### rq.camera.get

```lua
rq.camera.get() -> rq.CameraInfo|nil
```

`since 2.83.0`

Reads the view's camera: the pose drawn, and while a mod holds it the game's own.

Returns nil away from a quest's map and a fight.

```lua
local c = rq.camera.get()
if c then rq.log(("%s camera at %.1f %.1f %.1f, yaw %.0f"):format(c.view, c.at[1], c.at[2], c.at[3], c.yaw)) end
```

| Returns | Type | Description |
| --- | --- | --- |
| `camera` | [`rq.CameraInfo`](../types/rq.CameraInfo.md) `\|nil` | The camera, or nil. |
