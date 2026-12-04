# rq.world

The world and the game's world transfer.

The game has three worlds. At the end of a world it sets the new world, then resets much of the run
(`ワールド切り替え処理`): every quest and its map flags, the shop's stock and the quest list made
again, the quest storage emptied, every event, three skills of three characters, ten key items
(255 to 263 and 267), in world 3 the "cannot be taken off" mark on every item, the fame rank divided
by 3 and the fame points, the donations count (0) and Frostbuy's goal (25), the count of cleared
quests, Rance Castle closed, and about 40 of the game's flags. Characters, their levels and skills,
gold and the items in the vault and the storage stay.

## Functions

| Name | Summary |
| --- | --- |
| [`rq.world.current`](#rqworldcurrent) | Returns the world being played. |
| [`rq.world.set`](#rqworldset) | Sets the world the game plays. |
| [`rq.world.place`](#rqworldplace) | Makes a place of the mod's own on the game's world map, or changes one it made. |
| [`rq.world.places`](#rqworldplaces) | Returns the places the mods made, in the order they were first made. |

### rq.world.current

```lua
rq.world.current() -> integer|nil
```

`since 2.23.0` `changed 2.56.1`

Returns the world being played.

```lua
if rq.world.current() == 3 then rq.log("last world") end
```
title, and this answered 1 there. A save counts as loaded from the game's load (the autosave or
the suspend save) or a new game's first quest until the title shows again.

| Returns | Type | Description |
| --- | --- | --- |
| `world` | `integer\|nil` | 1 to 3, or nil before a save is loaded (at the title too). |

> Changed in 2.56.1: nil at the title: the game sets the world to 1 when it starts, before the

### rq.world.set

```lua
rq.world.set(world, opts)
```

`since 2.79.0`

Sets the world the game plays.

The game's code reads the world in much of what it does: the shop, the monsters, the items, the
quests, the castle and the world's badge on the system bar. Without `reset` only the
world changes, as when the player goes back to an earlier world; with `reset` the game's own
transfer runs after it, as at the end of a world, any world to any world. A mod's chapters are
its own data (`rq.savedata`): this call is for the world the game's code reads.

Raises an error for a world other than 1, 2 or 3, an unknown key or a `reset` that is not true
or false, before a save is loaded, or for `reset` while a quest runs.

```lua
rq.world.set(2, { reset = true })  -- as Alice's "Go to World 2"
rq.world.set(1)                    -- as "Return to World 1"
```

| Parameter | Type | Description |
| --- | --- | --- |
| `world` | `integer` | 1, 2 or 3. |
| `opts` *(optional)* | [`rq.WorldSetOpts`](../types/rq.WorldSetOpts.md) | How. Default: only the number. |

See also: [`rq.world.current`](rq.world.md#rqworldcurrent)

### rq.world.place

```lua
rq.world.place(def)
```

`since 2.81.0`

Makes a place of the mod's own on the game's world map, or changes one it made.

A place has an id, a name and a point on the game's world map (CG 5530, the whole screen). Its id
goes where the game would take a place: `rq.scene.world_map(id)` and a scene file's `world_map`
show the map with its tag; a quest's `place` in `rq.quests.define` or `rq.quests.edit` that is a
place's id shows the place's name on the quest list and keeps the id for `rq.quests.show_list`
and the list's filters; `rq.uikit.travel_map` shows the places to pick. Called again with the same
id, the place changes, and the quests that name it show its new name. It can be called at the top
level of `init.lua`. Places last while the game runs; they are not saved.

Raises an error for a bad field, or for an id another mod's place has (naming that mod).

```lua
rq.world.place({ id = "mymod:harbour", name = "Old Harbour", x = 300, y = 420 })
rq.quests.define({ id = "mymod:smugglers", name = "Smugglers", place = "mymod:harbour", run = run })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.PlaceDef`](../types/rq.PlaceDef.md) | The place. |

See also: [`rq.world.places`](rq.world.md#rqworldplaces), [`rq.uikit.travel_map`](rq.uikit.md#rquikittravel_map)

### rq.world.places

```lua
rq.world.places() -> rq.PlaceInfo[]
```

`since 2.81.0`

Returns the places the mods made, in the order they were first made.

The game's own 40 places (`rq.scene.world_map(1)` to `40`) are not in it.

| Returns | Type | Description |
| --- | --- | --- |
| `places` | [`rq.PlaceInfo`](../types/rq.PlaceInfo.md) `[]` | A copy of each. |

## Events

| Name | Summary |
| --- | --- |
| [`rq.world.on_transfer`](#rqworldon_transfer) | Registers a function that runs at a world transfer, before the game's reset. |
| [`rq.world.on_transfer_after`](#rqworldon_transfer_after) | Registers a function that runs at a world transfer, after the game's reset. |

### rq.world.on_transfer

```lua
rq.world.on_transfer(fn) -> fun()
```

`since 2.23.0`

Registers a function that runs at a world transfer, before the game's reset.

The old values are still there: read here what a mod wants to keep, and write it back in
`rq.world.on_transfer_after`. A write made here is reset with the rest. An error is logged.

```lua
local kept
rq.world.on_transfer(function(ctx) kept = rq.shop.donations() end)
rq.world.on_transfer_after(function(ctx) rq.shop.set_donations(kept, (kept // 25 + 1) * 25) end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.TransferContext`](../types/rq.TransferContext.md) `)` | Runs before the reset. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this callback. |

See also: [`rq.world.on_transfer_after`](rq.world.md#rqworldon_transfer_after)

### rq.world.on_transfer_after

```lua
rq.world.on_transfer_after(fn) -> fun()
```

`since 2.23.0`

Registers a function that runs at a world transfer, after the game's reset.

Values written here last into the new world. An error is logged.

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.TransferContext`](../types/rq.TransferContext.md) `)` | Runs after the reset. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes this callback. |

See also: [`rq.world.on_transfer`](rq.world.md#rqworldon_transfer)
