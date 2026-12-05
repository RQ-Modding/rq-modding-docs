# rq.mod

`since 2.0.0`

Finds out about other mods, and reaches what they share.

Every mod has its own global variables and its own `require` cache: a global set in one mod
is not seen by another, and two mods that each have a `util.lua` each get their own. A mod
shares only what its `init.lua` returns. A mod that lists that mod's id in `dependencies` in
`mod.json` gets it with `require("<id>")`; any mod can get it with `rq.mod.get`.

What is shared is the same value, not a copy, so a library mod can keep state in it. The
library's own modules, globals and files stay its own, also when another mod calls its
functions.

```lua
-- mods/ui-lib/init.lua (mod.json: "id": "ui-lib")
local M = {}
function M.title(text) rq.log("title: " .. text) end
return M

-- mods/my-mod/init.lua (mod.json: "dependencies": ["ui-lib"])
local ui = require("ui-lib")
ui.title("Hello")
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.mod.get`](#rqmodget) | Returns what a loaded mod's `init.lua` returned. |
| [`rq.mod.id`](#rqmodid) | Returns the id of the mod whose code calls it. |
| [`rq.mod.list`](#rqmodlist) | Returns the ids of the mods that finished loading, in load order. |
| [`rq.mod.info`](#rqmodinfo) | Returns what is known of a mod found in the mods folder: its `mod.json`, whether it loaded and why not, and its newer version when RQ Manager's list has one. |
| [`rq.mod.updates`](#rqmodupdates) | Returns what RQ Manager last found newer for this game: a newer RQ MOD and the mods in the mods folder that have a newer version. |

### rq.mod.get

```lua
rq.mod.get(id) -> any
```

`since 2.0.0`

Returns what a loaded mod's `init.lua` returned.

For optional support of another mod, without listing it in `dependencies`. A mod's value is
there once its `init.lua` has finished, so during your own `init.lua` you see only the mods
loaded before yours: list the other mod in `loadAfter` to be sure, or call this later (in a
callback). To need a mod, list it in `dependencies` and use `require("<id>")` instead.

```lua
-- mod.json: "loadAfter": ["ui-lib"], so ui-lib loads first when it is installed
local ui = rq.mod.get("ui-lib")    -- nil when ui-lib is not installed
if ui then ui.title("Hello") end
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The mod's `id` in its `mod.json`. |

| Returns | Type | Description |
| --- | --- | --- |
| `value` | `any` | What its `init.lua` returned; `nil` when that mod is not loaded, did not finish loading, or returned nothing. |

See also: [`rq.mod.list`](rq.mod.md#rqmodlist)

### rq.mod.id

```lua
rq.mod.id() -> string|nil
```

`since 2.0.0` `changed 2.24.1`

Returns the id of the mod whose code calls it.

It is the `id` in that mod's `mod.json`. When a mod calls a function of another mod, the code
running is the other mod's, so that mod's id is returned.

The mod is found on the call stack: the nearest code that runs from a file in a mod's folder. A
tail call into another file's function, such as `return rq.ui.confirm(...)` in a callback, is a
plain call in RQ MOD, so your mod stays on the stack. A tail call within one file stays a tail call.

the top of a coroutine counted as outside any mod.

| Returns | Type | Description |
| --- | --- | --- |
| `id` | `string\|nil` | The calling mod's id; `nil` outside any mod's code. |

> Changed in 2.24.1: Found through a tail call. Before, `return rq.ui.confirm(...)` in a callback or at

### rq.mod.list

```lua
rq.mod.list() -> string[]
```

`since 2.0.0`

Returns the ids of the mods that finished loading, in load order.

A mod whose `init.lua` raised an error is not in the list, nor is one that is still loading
(your own mod, during its `init.lua`).

```lua
for _, id in ipairs(rq.mod.list()) do rq.log(id) end
```

| Returns | Type | Description |
| --- | --- | --- |
| `ids` | `string[]` | The mods' `id`s, in the order they loaded. |

See also: [`rq.mod.get`](rq.mod.md#rqmodget)

### rq.mod.info

```lua
rq.mod.info(id) -> rq.ModInfo|nil
```

`since 2.85.0`

Returns what is known of a mod found in the mods folder: its `mod.json`, whether it loaded and
why not, and its newer version when RQ Manager's list has one.

Every folder of the mods folder is found, also one whose mod did not load (it needs a newer
RQ MOD or another mod, it conflicts, its `init.lua` raised an error), which `rq.mod.list` leaves
out. The newer version comes from the file RQ Manager writes each time it reads its list
(`rq-manager\updates.json` in the game folder): RQ MOD reads it at the start, and again when
Config's RQ MOD page opens or the title first shows if it changed. Only a version newer than the
installed one is given.

```lua
local m = rq.mod.info("binoculars")
if m and m.latest then
  rq.log(m.name .. " " .. m.latest .. " is out")
elseif m and not m.loaded and m.why then
  rq.log(m.name .. " did not load: " .. m.why)
end
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The mod's `id` in its `mod.json`. |

| Returns | Type | Description |
| --- | --- | --- |
| `info` | [`rq.ModInfo`](../types/rq.ModInfo.md) `\|nil` | A new table; nil when no folder of the mods folder has that id. |

See also: [`rq.mod.updates`](rq.mod.md#rqmodupdates)

### rq.mod.updates

```lua
rq.mod.updates() -> rq.Updates|nil
```

`since 2.85.0`

Returns what RQ Manager last found newer for this game: a newer RQ MOD and the mods in the mods
folder that have a newer version.

RQ Manager writes `rq-manager\updates.json` in the game folder each time it reads its list (when
it opens, and `rq-manager check`). RQ MOD reads it at the start, and again when Config's RQ MOD
page opens or the title first shows if it changed. A file RQ Manager did not write, or one of a
newer format, is noted once in `rqmod.log` and not taken. Config's Mods tab shows the same on its
RQ MOD page, and the title shows "Update available" while something is newer.

```lua
local up = rq.mod.updates()
if up and up.rqmod then
  rq.log("RQ MOD " .. up.rqmod.latest .. " is out")
end
for _, m in ipairs(up and up.mods or {}) do
  rq.log(m.name .. " " .. m.latest .. " is out")
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `updates` | [`rq.Updates`](../types/rq.Updates.md) `\|nil` | A new table; nil when there is no such file, or it is not taken. |

See also: [`rq.mod.info`](rq.mod.md#rqmodinfo)
