# Places and the hub

Since loader 2.81.0 a mod can put places of its own on the game's world map: a harbour, a village,
a tower. A place has an id, a name and a point on the map. Its id goes where the game takes a
place: a scene's world map, a quest's place, the quest list. A travel map shows the mod's places
to pick, and the quest list can open with only one place's quests in it.

Each example here is part of one `init.lua`; set `loader` to `2.81.0` in its `mod.json`. The quests
themselves are made as [Quests of your own](new-quests.md) says, and scenes as [Scenes](scenes.md)
says.

## A place

`rq.world.place` makes a place, at the top level of `init.lua` or later:

```lua
rq.world.place({ id = "edo:harbour", name = "Old Harbour", x = 300, y = 420 })
rq.world.place({ id = "edo:peak", name = "Frost Peak", x = 812, y = 180 })
```

- **`id`**: 1 to 64 bytes. Start it with the mod's id, so two mods never meet: an id another mod's
  place has is refused, naming that mod.
- **`name`**: what its tag shows, 1 to 40 characters on one line.
- **`x`** and **`y`**: where the tag points on the game's 1024 by 768 screen, over the game's world
  map (CG 5530). The tag opens to the right of a point left of 512 and to the left of one at 512 or
  more, as the game's own.

Called again with the same id, the place changes: a new name shows wherever the place is named.
Places last while the game runs and are not saved, so make them each time the mod loads.
`rq.world.places()` lists them, with the mod that made each. The game's own 40 places
(`rq.scene.world_map(1)` to `40`) are not in that list.

## On a scene's world map

A scene shows a place as the game's quests show theirs at a quest's start:

```lua
rq.scene.play(function(s)
  s.world_map("edo:harbour")
  s.text("The ship came in at dusk.")
end)
```

A scene file takes the id too, as `"world_map": "edo:harbour"`. A place no mod has made when the
scene plays ends the scene with an error. In [The scene editor](scene-editor.md) the step's **A
mod's place** takes the id; its Play shows the map alone there, as only the game knows the place.

![The game's world map with the tag "Lab Harbour" over the west coast](/places/scene.png)

## A quest's place

A quest's `place` can be a place's id, in `rq.quests.define` and in `rq.quests.edit`. The quest
list then shows the place's name under "[Quest Location]", and follows it when the place is
renamed:

```lua
rq.quests.define({
  id = "edo:smugglers",
  name = "Smugglers",
  text = "Lights on the water after midnight.",
  place = "edo:harbour",
  run = function(q)
    return rq.scene.play(rq.scene.file("scenes/smugglers.json"))
  end,
})
```

`rq.quests.get(no).place` gives the name the list shows, and `place_id` the id when the place is a
mod's. A place's id given before its place is made shows as the id until the place is made.

## A map to travel on

`rq.uikit.travel_map` opens the game's world map with the mod's places on it to pick. Each place
is the game's own tag with its name; the tag under the mouse or the keys' cursor plays the game's
light over it, and `current` marks where the party is, its name in gold:

```lua
rq.on_frame(function()
  if rq.ui.get().screen ~= "hub" then return end
  if rq.uikit.button("Travel", { x = 880, y = 70, w = 120 }) then
    rq.uikit.travel_map({
      title = "Where to?",
      places = { "edo:harbour", "edo:peak" },
      current = "edo:harbour",
      on_pick = function(place, map)
        map.close()
        rq.quests.show_list({ place = place.id })
      end,
    })
  end
end)
```

![The world map with three places' tags and the title "Where to?"; the harbour's tag is lit](/places/travel.png)

- **`places`**: the places to show by their ids, up to 32. Every place the mods made when left out.
- **`picture`**: a map of the mod's own in the place of the game's, a CG number (`rq.image.add`
  gives one for a PNG of 1024 by 768 in the mod's folder).
- **`title`**: a line at the top, in the game's font.
- **`on_pick`**: called with the place picked (its `id`, `name`, `x`, `y` and `mod`) and the map. The
  map stays open until `map.close()`, so a pick can ask something first.
- **`on_close`**: called once when the map closes, whatever closed it.

The map takes the mouse and the keys from the game while it shows: the hub under it takes no click,
the kit's widgets of every mod under it take nothing either, and what the mods draw on the HUD is
hidden under it. The arrows move between the
places and Enter picks one; Esc, the right button and the close button at the top right close it,
and so does a change of screen. Make it once, from a button or a callback: it shows until it
closes, and one shows at a time. For agents the map is `map-travel` in `rq.ui.get`, each place
`place-<id>` (`selected` on the current one) and the close button `button-close-travel-map`.

## The quest list by place

`rq.quests.show_list` opens the game's quest list from the hub, Frostbuy, the castle or the Party
screen, as the quest tab does, or makes it again on the list itself. With `place`, only the quests
of that place are on it; with `filter`, only those the function does not answer `false` for:

```lua
rq.quests.show_list({ place = "edo:harbour" })

rq.quests.show_list({ filter = function(ctx)
  return ctx.id ~= nil -- only the mods' own quests
end })
```

![The quest list with only the two quests of the Lab's harbour](/places/list.png)

The player takes a quest from it as from any list. The next time the list opens it is whole again.

For a list that always leaves some quests out, `rq.quests.list_filter` sets the mod's filter on
every list the game makes, until the mod changes it or takes it away with nil:

```lua
rq.quests.list_filter(function(ctx)
  -- the game's quests only once the harbour is reached
  return ctx.id ~= nil or rq.savedata.get("harbour_reached") == true
end)
```

The function gets a ctx for each quest the list would show (`rq.QuestListCtx`): `quest`, its
number; `id`, the id of a quest a mod defined; `place`, its place's id or text; and `kind`, the
list's tab (`"all"`, `"favourites"`, `"open"`, `"cleared"`, `"main"` or `"magnum"`). A quest any
mod's filter leaves out is not on the list, nor in the count at its top. The quests stay what they
are: a quest left out is still open or cleared, only not listed. An error in a filter is logged
once and the quest is shown.

## Starting a quest from any tab

`rq.quests.start` starts a quest from Frostbuy, the castle and the Party screen too, not only from
the hub and the quest list: the screen leaves for the quest list as its quest tab does, and the
quest starts from there. The Party screen leaves only with one character or more in the party.

## What it costs

Nothing per frame, and nothing without the calls. `rq.world.place` takes microseconds. A filter is
asked once per quest each time the game makes the list; the game makes it as the list opens and as
its tab, sort or storage changes, so keep a filter quick. The travel map draws its names and
buttons on the HUD's top layer while it shows.
