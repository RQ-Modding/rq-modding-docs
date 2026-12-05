# rq.pad

`since 2.84.0`

Reads the gamepad, and drives a pad for the game.

A gamepad plays the game as its keys do: each button holds the key that does that thing on the
game's screens (A Enter, B Space, X Z, Y Ctrl, LB Page Up, RB Page Down, Back Home, Start Esc,
the D-pad and the left stick the arrows, the triggers the mouse wheel), and answers the game's own
pad codes in its backlog, back scene and unread skip. So a mod's widgets that take the keys
(`rq.uikit.keys`) take the pad too, and `rq.input.key` sees the keys it holds. On a quest's map the
left stick walks the party the way it points, not only in the arrows' eight ways. In a fight whose
selection shows the mouse's way ("Display all actions" off, which reads no arrow), the pad's first
arrow turns it the keys' way, as Q does, and the game keeps that choice. The right stick
moves the mouse; while it moved the mouse last, A is the left button and B the right one, until
the next arrow (`rq.PadInfo.cursor`). Config's Other 2 turns the gamepad on and off (on by
default); while it is off nothing here reads a button.

SDL's names are used for every pad: on a PlayStation pad A is Cross and B is Circle, on a Nintendo
pad A and B are the buttons so labelled. The first pad connected is the player's.

The `set_*` calls press an agent's pad that stands in for the real one until `rq.pad.release`, as
a test or an automation would; `rqmod-ctl pad` does the same.

## Functions

| Name | Summary |
| --- | --- |
| [`rq.pad.info`](#rqpadinfo) | Returns the gamepad's state: the setting, the pad connected and what the player used last. |
| [`rq.pad.down`](#rqpaddown) | Returns whether a pad button is down on this update. |
| [`rq.pad.stick`](#rqpadstick) | Returns a stick's position on this update. |
| [`rq.pad.trigger`](#rqpadtrigger) | Returns how far a trigger is pulled on this update. |
| [`rq.pad.set`](#rqpadset) | Presses or lets go of a button of the agent's pad. |
| [`rq.pad.set_stick`](#rqpadset_stick) | Moves a stick of the agent's pad. |
| [`rq.pad.set_trigger`](#rqpadset_trigger) | Pulls a trigger of the agent's pad. |
| [`rq.pad.release`](#rqpadrelease) | Gives the pad back to the player. |

### rq.pad.info

```lua
rq.pad.info() -> rq.PadInfo
```

`since 2.84.0`

Returns the gamepad's state: the setting, the pad connected and what the player used last.

```lua
local p = rq.pad.info()
local ok = p.last == "pad" and "A" or "Enter"
```

| Returns | Type | Description |
| --- | --- | --- |
| `info` | [`rq.PadInfo`](../types/rq.PadInfo.md) | A new table. |

### rq.pad.down

```lua
rq.pad.down(button) -> boolean
```

`since 2.84.0`

Returns whether a pad button is down on this update.

The button names: `"a"`, `"b"`, `"x"`, `"y"`, `"lb"`, `"rb"`, `"back"`, `"start"`, `"l3"`, `"r3"`
(the sticks pressed in), `"up"`, `"down"`, `"left"`, `"right"` (the D-pad), `"lt"` and `"rt"` (a
trigger past half). It reads the agent's pad while one stands in. A mod that wants a button polls
it in `rq.on_frame`; the pad's own keys still go to the game.

Raises an error for an unknown name.

```lua
rq.on_frame(function()
  if rq.pad.down("r3") then rq.log("R3 is down") end
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `button` | `string` | A button's name. |

| Returns | Type | Description |
| --- | --- | --- |
| `down` | `boolean` | true while it is down; false while the setting is off. |

### rq.pad.stick

```lua
rq.pad.stick(stick) -> number, number
```

`since 2.84.0`

Returns a stick's position on this update.

Under about a quarter of its throw a stick reads 0, so one at rest never drifts; past that the
values grow from 0 to 1. y grows downward, as the screen's.

Raises an error for a side that is neither `"left"` nor `"right"`.

| Parameter | Type | Description |
| --- | --- | --- |
| `stick` | `"left"\|"right"` | The stick. |

| Returns | Type | Description |
| --- | --- | --- |
| `x` | `number` | -1 (left) to 1 (right). |
| `y` | `number` | -1 (up) to 1 (down). |

### rq.pad.trigger

```lua
rq.pad.trigger(trigger) -> number
```

`since 2.84.0`

Returns how far a trigger is pulled on this update.

Raises an error for a side that is neither `"left"` nor `"right"`.

| Parameter | Type | Description |
| --- | --- | --- |
| `trigger` | `"left"\|"right"` | The trigger. |

| Returns | Type | Description |
| --- | --- | --- |
| `value` | `number` | 0 (let go) to 1 (fully in). |

### rq.pad.set

```lua
rq.pad.set(button, down)
```

`since 2.84.0`

Presses or lets go of a button of the agent's pad.

The agent's pad stands in for the real one from the first `set` call until `rq.pad.release`, and
acts as a player's pad: its keys reach the game at the next update. A press lands when the button
comes up, as the keys' do, so hold it for a few updates. `"lt"` and `"rt"` pull a trigger fully in.

Raises an error for an unknown name.

```lua
rq.spawn(function()
  rq.pad.set("a", true)
  rq.wait(100)
  rq.pad.set("a", false)
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `button` | `string` | A button's name, as for `rq.pad.down`. |
| `down` | `boolean` | true to press it, false to let go. |

See also: [`rq.pad.release`](rq.pad.md#rqpadrelease)

### rq.pad.set_stick

```lua
rq.pad.set_stick(stick, x, y)
```

`since 2.84.0`

Moves a stick of the agent's pad.

The left stick holds the arrows past half its throw (eight ways) and lets go of them under a
third. `0, 0` lets the stick go.

Raises an error for a side that is neither `"left"` nor `"right"`, or a value out of range.

| Parameter | Type | Description |
| --- | --- | --- |
| `stick` | `"left"\|"right"` | The stick. |
| `x` | `number` | -1 (left) to 1 (right). |
| `y` | `number` | -1 (up) to 1 (down). |

### rq.pad.set_trigger

```lua
rq.pad.set_trigger(trigger, value)
```

`since 2.84.0`

Pulls a trigger of the agent's pad.

Past half a trigger turns the mouse wheel: the left one up, the right one down, a step at once and
one every 120 ms, every 60 ms fully in.

Raises an error for a side that is neither `"left"` nor `"right"`, or a value out of range.

| Parameter | Type | Description |
| --- | --- | --- |
| `trigger` | `"left"\|"right"` | The trigger. |
| `value` | `number` | 0 (let go) to 1 (fully in). |

### rq.pad.release

```lua
rq.pad.release()
```

`since 2.84.0`

Gives the pad back to the player.

Ends the agent's pad: everything it held is let go, and the real pad, if one is connected, plays
again.
