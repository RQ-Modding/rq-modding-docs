# rq.town

`since 2.81.0`

A hub of a mod's own: a town with its picture, its music and its places, in the game's hub's place.

`rq.town.define` makes a town and `rq.town.go` shows it. From then on the hub shows the town where
the game draws its four columns (Rance Castle, Frostbuy, Party, Quests): the town's picture over
the hub's top, 1024 by 588, and its places as tabs along the top, in the look of the tabs on the
game's Frostbuy, Party and Quests screens. The party's cards and the system bar (SYSTEM, VAULT,
TRIVIA, the money) stay the game's.

A place goes to one of the game's screens (the Party screen, the quest list, Frostbuy, Rance
Castle, the Vault or Trivia), which come back to the town; opens a shop of the mod's own
(`rq.uikit.shop`) or a page of its own (`rq.uikit.page`) under the tabs; or runs a function. The
town's music plays wherever the game plays the town's (the `"town"` moment of
`rq.music.on_play`): on the hub, Frostbuy, the Party screen and the quest list. On those three
screens and Rance Castle's, the game's tabs to screens no place of the town can be picked for now
(shown and enabled) are taken away, their places left empty, so the player stays in the town's
places.

The town shown is kept with the save, as `rq.savedata` keeps a mod's data: a save loads on the
town it was made in. A save whose town no mod defines now (its mod removed, its id renamed) shows
the game's hub, and keeps the id. While a town shows, `rq.gamebutton`'s group `"town"` places
nothing (no column, no button, no tab): the town's own places are the way.

```lua
rq.town.define({
  id = "mymod:harbour",
  background = rq.image.add("mymod:harbour", "pictures/harbour.png"),
  music = "music/harbour.ogg",
  places = {
    { id = "crew", label = "Crew", go = "party" },
    { id = "board", label = "Notices", go = "quests", place = "mymod:harbour" },
    { id = "market", label = "Market", shop = { id = "market", title = "Market", stock = {
      { item = "mymod:rope", price = 20 } } } },
    { id = "sail", label = "Set Sail", on_click = function() open_map() end },
  },
})
rq.game.on_new_game(function() rq.town.go("mymod:harbour") end)
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.town.define`](#rqtowndefine) | Makes a town of the mod's own, or changes one it made. |
| [`rq.town.go`](#rqtowngo) | Shows a town in the hub's place from now on, or the game's hub again. |
| [`rq.town.current`](#rqtowncurrent) | Returns the town the save shows. |
| [`rq.town.towns`](#rqtowntowns) | Returns the towns the mods defined, in the order they were first defined. |

### rq.town.define

```lua
rq.town.define(def)
```

`since 2.81.0`

Makes a town of the mod's own, or changes one it made.

The town shows once `rq.town.go` names it. Called again with the same id, the town changes: when
it shows, its tabs change at once, and the hub is made again for a new picture or music. It can be
called at the top level of `init.lua`. Towns last while the game runs; the town shown is kept with
the save.

Raises an error for a field it does not know or of the wrong type, no places or more than six, a
place with none or more than one of `go`, `shop`, `page` and `on_click`, a `go` it does not know,
`place` without `go = "quests"`, `title` without `page`, two places with one id, a shop that
`rq.uikit.shop` would refuse, a music file that is missing or not a sound, or an id another mod's
town has (naming that mod).

```lua
rq.town.define({ id = "mymod:camp", name = "Camp", places = {
  { label = "Party", go = "party" },
  { label = "Quests", go = "quests" },
  { label = "Vault", go = "vault" },
  { label = "Fire", page = function() rq.uikit.label("The fire crackles.") end },
} })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.TownDef`](../types/rq.TownDef.md) | The town. |

See also: [`rq.town.go`](rq.town.md#rqtowngo)

### rq.town.go

```lua
rq.town.go(id)
```

`since 2.81.0`

Shows a town in the hub's place from now on, or the game's hub again.

The town is kept with the save. When the hub shows, it is made again at once, with the town's
picture and music (the game's fade with it); else the town shows the next time the hub does. Call
it from `rq.game.on_new_game` for a game of the mod's own that starts in its town, or from a
place's `on_click` (or `rq.uikit.travel_map`'s `on_pick`) to travel between towns.

Raises an error for an id no mod defined, a value that is not a text or nil, or before a save is
loaded.

```lua
-- Each town is also a place of the world map, under the same id.
rq.uikit.travel_map({ places = { "mymod:harbour", "mymod:camp" }, current = rq.town.current(),
  on_pick = function(place, map)
    map.close()
    rq.town.go(place.id)
  end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string\|nil` | The town's id; nil for the game's hub. |

See also: [`rq.town.current`](rq.town.md#rqtowncurrent)

### rq.town.current

```lua
rq.town.current() -> string|nil
```

`since 2.81.0`

Returns the town the save shows.

| Returns | Type | Description |
| --- | --- | --- |
| `id` | `string\|nil` | The town's id; nil for the game's hub, before a save is loaded, or when the save's town is one no mod defines now. |

### rq.town.towns

```lua
rq.town.towns() -> rq.TownInfo[]
```

`since 2.81.0`

Returns the towns the mods defined, in the order they were first defined.

| Returns | Type | Description |
| --- | --- | --- |
| `towns` | [`rq.TownInfo`](../types/rq.TownInfo.md) `[]` | A copy of each. |
