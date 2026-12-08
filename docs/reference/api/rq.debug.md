# rq.debug

`since 0.2.0`

Adds rows to the engine's F3 debug menu.

Hold F3 to show the menu. It redraws every frame and does not take normal play keys; F3 and the
keys listed on it are swallowed only so the game does not also see them. Key 6 toggles Rendering
Stats, which the engine owns. A menu holds up to 32 rows.

While F3 is held, `rqmod-ctl ui` lists the rows under `debug.actions`, so a test can press them
with `hold f3`, `key 7`, `release f3`.

## Functions

| Name | Summary |
| --- | --- |
| [`rq.debug.action`](#rqdebugaction) | Adds a row to the F3 menu, replaces it, or removes it. |
| [`rq.debug.stats`](#rqdebugstats) | Returns the game's frame and CPU times, and the GPU and monitor it draws for. |

### rq.debug.action

```lua
rq.debug.action(action) -> boolean
```

`since 0.2.0`

Adds a row to the F3 menu, replaces it, or removes it.

Pass a `rq.DebugAction` to add a row; a row with the same `id` is replaced. Pass just the id (a
string, or `{ id = id }` without label, key or onPress) to remove the row; call this when a mod
no longer needs it. Loading a mod again drops its old rows first.

Raises an error for a missing label, key or onPress, an unknown or reserved key, an id the engine
owns, a page name of 24 characters or more, or a 33rd row.

```lua
rq.debug.action({
  id = "my-toggle",
  label = "My Toggle",
  key = "7",
  onPress = function() rq.log("my-toggle") end,
})
rq.debug.action("my-toggle")  -- remove it again
```

| Parameter | Type | Description |
| --- | --- | --- |
| `action` | [`rq.DebugAction`](../types/rq.DebugAction.md) `\|string` | The row, or the id of a row to remove. |

| Returns | Type | Description |
| --- | --- | --- |
| `ok` | `boolean` | true when the row was added, replaced or removed. |

### rq.debug.stats

```lua
rq.debug.stats() -> rq.DebugStats
```

`since 2.69.0` `changed 2.71.0` `changed 2.72.0` `changed 2.73.0` `changed 2.87.0`

Returns the game's frame and CPU times, and the GPU and monitor it draws for.

The engine keeps these numbers always, at the cost of two clock reads a frame and one an update,
whether or not F3's Rendering Stats shows them. For a stretch's average, take the counts at its start and end:
`(b.time_ms - a.time_ms) / (b.frames - a.frames)` is the mean time between frames, and
`(b.cpu_ms - a.cpu_ms) / (b.time_ms - a.time_ms) * 100` the CPU in percent of one core.

The window's monitor and its GPU are also written to `logs\rqmod.log` when the game starts and
when the window moves to another monitor.

```lua
local a = rq.debug.stats()
rq.after(3000, function()
  local b = rq.debug.stats()
  local frames = b.frames - a.frames
  rq.log(("%.2f ms a frame, CPU %.0f%% of a core on %s"):format(
    frames > 0 and (b.time_ms - a.time_ms) / frames or 0,
    (b.cpu_ms - a.cpu_ms) / (b.time_ms - a.time_ms) * 100, b.gpu))
end)
```

| Returns | Type | Description |
| --- | --- | --- |
| `stats` | [`rq.DebugStats`](../types/rq.DebugStats.md) | The numbers now. |

> Changed in 2.71.0: `pictures`, `picture_mb`, `picture_decodes` and `picture_drops`.

> Changed in 2.72.0: `hd`, `hd_ms`, `hd_frames`, `hd_fallbacks`, `hd_texts`, `hd_text_mb`, `hd_pictures` and `hd_picture_mb`.

> Changed in 2.73.0: `models` and `model_mb`.

> Changed in 2.87.0: `wide`, `wide_frames`, `wide_fallbacks` and `wide_why`; F3's Rendering Stats shows the wide frame's size and bands, or why it is off, while a mod asks for it.
