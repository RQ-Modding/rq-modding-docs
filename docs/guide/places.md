# Places and the hub

Since loader 2.81.0 a mod can put places of its own on the game's world map: a harbour, a village,
a tower. A place has an id, a name and a point on the map. Its id goes where the game takes a
place: a scene's world map, a quest's place, the quest list. A travel map shows the mod's places
to pick, and the quest list can open with only one place's quests in it. In the town, a mod's
place can have a button on the hub's first column, where Rance Castle is, and a shop of its own.
A mod can also put a whole hub of its own, a town, in the game's hub's place.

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

## A place in the town

`rq.gamebutton.add` with `group = "town"` puts a button of the mod's own on the hub's first
column, Rance Castle's:

```lua
local open = false
rq.gamebutton.add({ group = "town", id = "tavern", label = "Tavern",
  tip = "A drink and the news.",
  on_click = function() open = true end })
```

Once the story has opened the castle, the castle keeps its column, and the mods' buttons stand at
its foot in the town tabs' look, the first one added at the bottom, up to four. They show while
the hub takes input, with their `tip` beside them under the mouse:

![The hub with Rance Castle's column and two buttons of the Lab's at its foot, Lab Smithy over Lab Tavern](/places/town.png)

Before the story opens the castle, its column is only a greyed picture. There the first button
shown takes the whole column: a button of the hub itself, which F1 presses too, with the label on
the column's title plate, the column's yellow frame under the mouse, and the castle's picture
darkened, or a picture of the mod's own with `picture`:

```lua
local TAVERN = rq.image.add("edo:tavern", "pictures/tavern.png") -- 256 by 588
rq.gamebutton.add({ group = "town", id = "tavern", label = "Tavern", picture = TAVERN,
  on_click = function() open = true end })
```

![The hub with the Lab's tavern in the castle's column, a piece of the world map as its picture, and Lab Smithy at its foot](/places/column.png)

The picture is stretched to the column's 256 by 588 pixels, under its frame: keep what matters
out of the top 56 pixels and the 8 at each side. Frostbuy, the Quests screen and the Party screen
then show the column's tab in the castle's place; a click there goes back to the hub and runs
`on_click` once the hub shows. The other buttons stand at the column's foot as above.

- **`on_click`**: runs with the hub still there. Draw a page of the mod's own from `rq.on_frame`
  (a shop, below), and start anything that waits, a question or a scene, from a job (`rq.spawn`).
- **`enabled`**: false greys the button, and a click plays the deny sound.
- **`shown`**: false leaves the button out, and the next one takes its place, the column too.
  Both can be functions, asked every 200 ms while the hub shows.
- The handle's `set` changes the label, the tip, `enabled`, `shown` or `picture`, and `remove`
  takes the button away. With no button left, the castle's column is the game's again.

For agents the column and its tab are the control `<mod id>.<id>`, and a button at the column's
foot is `button-<mod id>-<id>`. `rq.gamebutton.groups()` says whether the castle was open when the
hub was made (`castle`) and where each button is.

## A shop of your own

`rq.uikit.shop` draws a shop over the hub: the shopkeeper and what they say on the left, the BUY
and SELL tabs on the right over the items in the look of the game's shop. Call it on every update
while the shop is open, as `rq.uikit.page`; it returns false on the update it closes:

```lua
local KEEPER = rq.image.add("edo:keeper", "pictures/keeper.png")
local stock = {
  { item = "edo:sake", price = 50, count = 2 },
  { item = 4 },
}
rq.on_frame(function()
  if not open then return end
  open = rq.uikit.shop({ id = "tavern", title = "Tavern", stock = stock, keeper = KEEPER,
    say = "Welcome to the tavern!\nTake a look around.",
    on_buy = function(entry, ii) rq.log("bought", entry.item) end })
end)
```

![The Lab's tavern over the hub: Rance's face as the keeper under a balloon, the BUY and SELL tabs, and three items with their prices](/places/shop.png)

- **`stock`**: what it sells, in order. Each entry's `item` is an item number of the game's or the
  id of an item a mod defined; `price` is the item's own price unless given; `count` is how many
  are left, none by default for no end. The shop lowers `count` after each purchase, in the
  table itself, so keep the table to keep the count.
- **`keeper`**: a CG drawn standing on the page's foot, shrunk to fit 580 by 467 pixels.
- **`say`**: what the keeper says, in Frostbuy's balloon.
- **`sell`**: false leaves the SELL tab out.
- **`on_buy(entry, ii)`** and **`on_sell(ii, price)`**: after a purchase, with the item's instance
  in the vault, and after a sale, with the gold it gave.

A purchase asks "Purchase NAME?" as Frostbuy asks, puts the item in the vault, takes its price and
counts it as money spent, with Frostbuy's sound. A row is greyed when the money is short or none
is left. SELL lists the vault's items the game lets go, each at what a sale gives in the game, and
sells one after the game's question. The close button at the top right, Esc and the right button
close the shop, and the buttons at the column's foot come back.

## A hub of your own

`rq.town.define` makes a town: a picture, music and up to six places, drawn as tabs along the top.
`rq.town.go` shows it in the hub's place from then on, in this save:

```lua
local HARBOUR = rq.image.add("edo:harbour", "pictures/harbour.png") -- 1024 by 588
local market = {
  { item = "edo:rope", price = 20, count = 5 },
  { item = 4 },
}
rq.town.define({ id = "edo:harbour", name = "Harbour", background = HARBOUR,
  music = "music/harbour.ogg",
  places = {
    { id = "crew", label = "Crew", go = "party" },
    { id = "board", label = "Notices", go = "quests", place = "edo:harbour" },
    { id = "market", label = "Market", shop = { id = "market", title = "Market", stock = market } },
    { id = "store", label = "Storehouse", go = "vault" },
    { id = "notes", label = "Harbour Notes", title = "Notes", page = function()
      rq.uikit.label("The tide comes in at noon.")
    end },
    { id = "sail", label = "Set Sail", on_click = function() rq.town.go("edo:camp") end },
  },
})
rq.game.on_new_game(function() rq.town.go("edo:harbour") end)
```

![The Lab's harbour in the hub's place: the world map as its picture, six tabs along the top (Crew, Notices, Market, Storehouse, Harbour Notes, Set Sail), the party's cards and the system bar below](/places/hub.png)

The hub's four columns are gone; the town's picture covers the hub's top, 1024 by 588, and the
party's cards and the system bar stay the game's. Without a `background` the hub's own picture
shows, darkened as the game's other screens lay it. Each place does one thing:

- **`go`**: one of the game's screens. `"party"`, `"quests"`, `"frostbuy"` and `"castle"` leave
  the town and come back to it; `"vault"` and `"trivia"` open over it as from the system bar.
  `"castle"` is greyed until the story opens Rance Castle, `"trivia"` until the game has some.
  With `go = "quests"`, `place` shows only that place's quests, as
  [`rq.quests.show_list`](#the-quest-list-by-place) does.
- **`shop`**: a shop of the mod's own under the tabs, drawn as `rq.uikit.shop` draws it (above).
- **`page`**: a page of the kit under the tabs, titled with `title` or the label; the function
  draws inside it at each update.
- **`on_click(town, place)`**: a function, run in a job, so it may ask, wait, open
  `rq.uikit.travel_map` or go to another town.

A tab is current while its shop or page shows. F1 to F4 pick the first four tabs. `shown` and
`enabled` work as on the town's buttons: true, false or a function asked every 200 ms.

On Frostbuy, the quest list, the Party screen and Rance Castle's screen, the game's tabs to screens
the town has no place for are taken away, their places left empty, so the player stays in the
town's places; here the harbour's Party screen, which has no tab for the castle or Frostbuy:

![The Party screen reached from the harbour: the Party tab current, the Quests tab beside it, and empty places where Rance Castle's and Frostbuy's tabs were](/places/hub-party.png)

`music` is a track of the game's (`rq.ids.music`) or a sound file in the mod's folder. It plays
wherever the game plays the town's music: on the town, Frostbuy, the Party screen and the quest
list. `rq.music.on_play`'s callbacks still see the game's track at the `"town"` moment.

The town shown is kept with the save: a save loads on the town it was made in, and
`rq.town.current()` gives its id. `rq.town.go(nil)` shows the game's hub again. A save whose town
no mod defines now, as when the mod was removed, shows the game's hub and keeps the id, so the town
comes back with its mod. Call `rq.town.define` again with the same id to change a town; while it
shows, its tabs change at once. `rq.town.towns()` lists the towns the mods defined.

While a town shows, the buttons of the `"town"` group (above) are not placed: the town's own
places are the way. For agents each tab is the control `tab-<town id>-<place id>`, and a place's
page is `page-town-<town id>-<place id>`.

## Starting a quest from any tab

`rq.quests.start` starts a quest from Frostbuy, the castle and the Party screen too, not only from
the hub and the quest list: the screen leaves for the quest list as its quest tab does, and the
quest starts from there. The Party screen leaves only with one character or more in the party.

## What it costs

Nothing per frame, and nothing without the calls. `rq.world.place` takes microseconds. A filter is
asked once per quest each time the game makes the list; the game makes it as the list opens and as
its tab, sort or storage changes, so keep a filter quick. The travel map draws its names and
buttons on the HUD's top layer while it shows. The town's buttons are asked whether they are shown
and enabled every 200 ms while the hub shows, and a shop takes about half a millisecond an update
while it is open. A town is nothing until it is defined; while it shows, its tabs are drawn on each
update the hub takes input, and `rq.town.go` makes the hub again in about 150 ms with the game's
fade.
