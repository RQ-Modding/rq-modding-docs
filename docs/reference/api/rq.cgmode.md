# rq.cgmode

`since 2.82.0`

CG mode's entries of a mod's own: pictures and recollections the player unlocks, beside the game's.

The game's CG mode (SYSTEM, CG MODE) shows its 219 entries 20 a page, each a thumbnail that shows
its picture when clicked, some with a REPLAY that plays their scene again. `rq.cgmode.add` puts an
entry of the mod's own there, after the game's, at the numbers 220 to 300 that the game's lists
hold past its own: in the order the entries were made, or at the number its `at` asks for. In a
game of a mod's own (`rq.game.own`) the game's entries are left out and the mods' start at 1, at
least one page shown. The count at the top, the pages and the scroll bar follow, and so does the
mini-map over the tiles: past 220 entries its columns are drawn closer, so the 75 columns of 300
entries fit its width.

An entry is locked, its tile dark as the game's are, until the player unlocks it: when the game
shows its picture (`rq.scene.cg`, `rq.scene.set` or a scene file's `cg` step on that number, as the
game unlocks its own) or when the mod calls `rq.cgmode.unlock`. It stays unlocked in CG mode's own
file, as the game's pictures do, for every save of that copy of the game. Its seen mark (its dot on
the mini-map no longer new) and how many times it was viewed are kept by the entry beside the
game's own flags, not in a save. Nothing of the entries goes into a save: CG mode's lists are
written when it opens and emptied when it closes.

An unlocked entry clicked shows its picture, then each of its extra pictures the game has shown or
`unlock` unlocked, a click between them, as the game's viewer shows a scene's variations. Its REPLAY
plays its `scene` as the mod: a function, as `rq.scene.play` plays one, or a scene file, whose
`{replay}` is true. While it plays, `rq.cgmode.replaying()` is true, `rq.scene.seen` reads and does
not write, `rq.scene.once` and a scene file's `once` play without asking or marking, so the
save's flags stay as they were, and a scene file's steps `fight` and `item` are passed by, nothing
fought or given (their `into` gets nothing); a function's own code should change nothing else of
the save (money, items, quests), as a recollection only shows. The music before it comes back
after it.

```lua
rq.cgmode.add({
  id = "harbour-night",
  cg = "pictures/harbour-night.png",
  extra = { "pictures/harbour-night-2.png" },
  scene = "scenes/harbour-night.json",
})
-- Shown in the quest's scene, it unlocks the entry; or at once:
rq.cgmode.unlock("harbour-night")
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.cgmode.add`](#rqcgmodeadd) | Makes an entry of the mod's own in the game's CG mode, or changes one it made. |
| [`rq.cgmode.unlock`](#rqcgmodeunlock) | Unlocks one of the mod's entries in CG mode, and its extra pictures, as a scene that showed them. |
| [`rq.cgmode.lock`](#rqcgmodelock) | Locks one of the mod's entries in CG mode again, as it was before the player unlocked it. |
| [`rq.cgmode.entries`](#rqcgmodeentries) | Returns the mods' entries in CG mode, in the order they were first made, with their numbers now. |
| [`rq.cgmode.replaying`](#rqcgmodereplaying) | Whether a recollection of one of the mods' entries plays now, from CG mode's REPLAY. |

### rq.cgmode.add

```lua
rq.cgmode.add(def)
```

`since 2.82.0`

Makes an entry of the mod's own in the game's CG mode, or changes one it made.

See `rq.cgmode` for where it shows, how the player unlocks it and what its REPLAY does. It can be
called at the top level of `init.lua`; entries last while the game runs. Up to 300 entries in all.

Raises an error for a field it does not know or of the wrong type, an id that is not 1 to 64
letters, digits, `_`, `-` or `.`, no `cg`, a picture file it cannot read, more than 16 extra
pictures, an `at` that is not 1 to 300 or that another entry has (naming its mod), a `scene` that
is not a function, a scene file or a path, or a 301st entry. A scene file is read when its REPLAY
plays it, a file with problems ending the recollection, logged.

```lua
rq.cgmode.add({ id = "camp", cg = 12008 })          -- a game CG, unlocked where the game shows it
rq.cgmode.add({ id = "dock", cg = "cg/dock.png", at = 250,
  scene = function(s, ctx)
    s.cg(rq.image.add("mymod:dock", "cg/dock.png"))
    s.say(2000, "Again, the dock.")
  end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.CgModeEntry`](../types/rq.CgModeEntry.md) | The entry. |

See also: [`rq.cgmode.unlock`](rq.cgmode.md#rqcgmodeunlock), [`rq.cgmode.entries`](rq.cgmode.md#rqcgmodeentries)

### rq.cgmode.unlock

```lua
rq.cgmode.unlock(id)
```

`since 2.82.0`

Unlocks one of the mod's entries in CG mode, and its extra pictures, as a scene that showed them.

It is kept in CG mode's own file, for every save of that copy of the game. Call it once the game
runs (in a scene, a callback or a job), not while `init.lua` loads.

Raises an error for an id the mod has no entry for, or before CG mode's file is open.

```lua
rq.quests.define({ id = "dock", name = "The Dock", run = function()
  rq.scene.play(dock_scene)
  rq.cgmode.unlock("dock")
end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id. |

### rq.cgmode.lock

```lua
rq.cgmode.lock(id)
```

`since 2.82.0`

Locks one of the mod's entries in CG mode again, as it was before the player unlocked it.

Its mark in CG mode's file goes, and its extra pictures' marks, and the marks of those of its
pictures that are the mod's own pictures. A game CG the game has shown keeps its mark, which is the
game's: an entry on one stays unlocked. Its seen mark and views stay.

Raises an error for an id the mod has no entry for.

```lua
rq.cgmode.lock("dock")
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id. |

### rq.cgmode.entries

```lua
rq.cgmode.entries() -> rq.CgModeInfo[]
```

`since 2.82.0`

Returns the mods' entries in CG mode, in the order they were first made, with their numbers now.

```lua
for _, e in ipairs(rq.cgmode.entries()) do
  rq.log(("%s %s at %s: %s"):format(e.mod, e.id, tostring(e.no), e.unlocked and "open" or "locked"))
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `entries` | [`rq.CgModeInfo`](../types/rq.CgModeInfo.md) `[]` | A copy of each. |

### rq.cgmode.replaying

```lua
rq.cgmode.replaying() -> boolean
```

`since 2.82.0`

Whether a recollection of one of the mods' entries plays now, from CG mode's REPLAY.

While it is true, `rq.scene.seen` reads and does not write, `rq.scene.once` and a scene file's
`once` play without asking or marking, and a scene file's `fight` and `item` are passed by: the
save stays as it was. A function's own fights, gold and items are its to guard with it.

```lua
if not rq.cgmode.replaying() then rq.game.add_gold(500) end
```

| Returns | Type | Description |
| --- | --- | --- |
| `replaying` | `boolean` | true while one plays. |
