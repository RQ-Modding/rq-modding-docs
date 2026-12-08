# Characters

A mod can add characters of its own and change the game's: what they say in a fight, after it and
on a quest's map, the scenes they play on a map, the figure that walks the map while they lead,
the familiar they carry and the names and pictures of their classes. This page puts those calls
together. Each example is part of one `init.lua`; set `loader` to `2.80.0` in its `mod.json`.

## A character of your own

[`rq.chara.define`](../reference/api/rq.chara.md#rqcharadefine) registers a character, a template
the game makes when the character joins; [`rq.chara.recruit`](../reference/api/rq.chara.md#rqchararecruit)
makes it and puts it in the roster:

```lua
rq.chara.define({
  id = "mymod:alice", name = "Alice", short = "Alice",
  class = rq.ids.class.HEALER, level = 5,
  face = "faces/alice.png",       -- 196 by 232, as the game's faces
  portrait = "faces/alice-big.png",
})

-- Alice joins the reserve the first time a save is loaded with the mod
rq.saves.on_load(function()
  if not rq.chara.find("mymod:alice") then rq.chara.recruit("mymod:alice", { state = 2 }) end
end)
```

`recruit` gives the character's roster slot (`iic`), which the party calls take
([`rq.party`](../reference/api/rq.party.md)). A game character is reached by its number
(`rq.ids.chara`); a mod's by its id or its number (`rq.chara.number`). In a game of the mod's own
([A game of your own](own-game.md)) the party at a new game's start is the mod's.

## Lines

The game gives each character a few lines in pools by kind and draws one line of each kind each
time it registers the character's lines. [`rq.chara.lines`](../reference/api/rq.chara.md#rqcharalines)
(since 2.80.0) gives any character, a game character too, lines of a mod's own by kind:

| Kind | When the game shows it |
| --- | --- |
| `own_turn` | in a fight, in the character's balloon while the player picks its move |
| `other_turn` | in a fight, while another party member's move is picked |
| `attack`, `special`, `support` | in a fight, with a basic attack, a special attack, a support skill |
| `win`, `draw` | after a fight, over its last screen |
| `map`, `map_tense` | on a quest's map now and then, `map_tense` in the game's story quests that are tense |
| `poison`, `low_hp` | in the place of the turn lines while the character is poisoned or low on HP |

```lua
rq.chara.lines("mymod:alice", {
  own_turn = { "Leave it to me.", "Let's see..." },
  win = "Everyone's fine? Good.",
  map = { "This place is cold.", "I hear water." },
  poison = "Ugh... I feel sick...",
})

-- Rance keeps his own lines and says these among them
rq.chara.lines(rq.ids.chara.RANCE, { win = { "Gahahaha! Too easy!", "Who's next?" } }, { add = true })
```

Each kind is a text or a list of up to 20, as the game's own pools. A `$` or a new line starts the
balloon's next line, and a line in `(` is a thought. Without `add` the kinds given take the place of
the character's own and the others stay. A turn's line shows once the player's pick has waited 3
seconds, and a map's line every few seconds when no message is shown, as the game shows its own.

![On a quest's map, a balloon by the card of a character of the Lab's own says "LAB map 2"](/characters/map-line.png)

A mod's character had no lines after a fight or on the map before 2.80.0, as the game has none for
a character it does not know. `rq.chara.define`'s `lines` take the same kinds, and
`rq.chara.edit`'s `lines` replace a character's lines for as long as the edit holds.

## Events on a quest's map

At the third new area the party walks into, the game picks a party member and plays that member's
next event, a short scene on the map. [`rq.chara.events`](../reference/api/rq.chara.md#rqcharaevents)
(since 2.80.0) gives a character events of a mod's own, each played once per save:

```lua
rq.chara.events("mymod:alice", {
  "scenes/alice-1.json",
  { id = "alice-2", scene = "scenes/alice-2.json",
    when = function(iic) return rq.quests.state("mymod:ruins") == 2 end },
  function(s, iic) s.narrate("Alice stops and listens.") end,
})
```

An event is a scene file, its path or a function as [`rq.scene.play`](scenes.md) takes it. The
first event not seen yet whose `when` allows it plays; a game character's own events wait until the
mods' are all seen. Give an event an `id` so its seen flag holds when the list changes.
`rq.chara.define`'s `events` take the same list.

## The figure on the map

On a quest's map the party is drawn as one figure, Rance's. A mod may draw it as a model of its own
made in Blender ([A model of your own](mod-models.md)) or, since 2.80.0, as one of the game's models
or a monster's model of the mod's:

```lua
-- everyone's figure: the game's model 216 from the model table
rq.dungeon.figure({ id = "mymod:hero", model = 100216 })

-- Alice's figure while she leads: a Cockroach in a mod's colours, at twice its size
rq.monster.model({ id = "mymod:blue-roach", base = 100122, textures = { ["*"] = { hue = 200 } } })
rq.chara.figure("mymod:alice", { id = "mymod:alice-figure", model = "mymod:blue-roach", scale = 2 })
```

[`rq.dungeon.figure`](../reference/api/rq.dungeon.md#rqdungeonfigure) sets everyone's figure and
[`rq.chara.figure`](../reference/api/rq.chara.md#rqcharafigure) a character's, shown while that
character leads the party. A `model` is a game model's number in the model table (100000 and its
row, as `rq.monster.models` and Rance Browser's 3D tab name them) or the id of a model a mod made
with `rq.monster.model`. The figure walks with the model's walk and stands with its idle; a monster
has no walk, so it walks with its idle. It has the model's own size unless `scale` gives another: a
monster's is its size in a fight, which can look small on the map. When the mod makes its model
again, with other pictures, the figure follows.

A walk of the mod's own (since 2.89.0): export the game model with Rance Browser, animate a walk on
its bones in Blender, name it `aruki` and export the animations
([A model of your own](mod-models.md)); `rq.monster.model`'s `animations` gives the model that walk,
and the figure made from it walks with it. The mod ships its animations file alone: the game's
meshes and pictures stay in the player's copy.

```lua
rq.monster.model({ id = "mymod:roach-walk", base = 100122, animations = "models/roach-walk.glb" })
rq.dungeon.figure({ id = "mymod:roach-figure", model = "mymod:roach-walk", scale = 2 })
```

![On a quest's map the party's figure is a Cockroach in the Lab's magenta](/characters/figure.png)

## Familiars

A familiar is an item its owner holds in the item slot: with Familiar Knowledge (321) it calls a
monster into each fight, which fights on the party's side, with a picture by its owner's card and a
cut-in when it acts. [`rq.item.define`](../reference/api/rq.item.md#rqitemdefine)'s `familiar`
(since 2.80.0) makes a familiar of the mod's own:

```lua
rq.image.add_flash("mymod_fox_icon", "flash/fox-icon.aff")
rq.image.add_flash("mymod_fox_cutin", "flash/fox-cutin.aff")

rq.item.define({
  id = "mymod:fox_charm", name = "Fox Charm", icon = "icons/fox-charm.png", price = 3000,
  info = "A fox follows whoever carries it.",
  familiar = { monster = "mymod:fox", class = 2, growth = 100,
               icon = "mymod_fox_icon", cutin = "mymod_fox_cutin" },
})
```

- **`monster`**: the monster it calls, a game monster's number or a monster the mod defined
  ([Monsters and enemy groups](monsters.md)).
- **`class`**: how surely it comes, 1 always, 2 to 4 less and less often; a higher rank of Familiar
  Knowledge calls it more often.
- **`growth`**: its strength, 0 to 5000; the game adds to it after each fight it joins.
- **`icon`** and **`cutin`**: the two Flash files it shows, by their names in `Data/Flash/System`.
  The game picks them by the item's icon, so the item needs an icon of its own. A mod's files are
  made with `rqmod-aff` ([Animations](animations.md)) and added with `rq.image.add_flash`; the
  game's familiar icon is 71 by 63 and its cut-in 334 by 170. Added at the top level of
  `init.lua`, they are found at the first fight that needs them.

Without `icon` and `cutin`, an item with a game familiar's icon (6500 to 6516, 6632) shows that
familiar's look for a monster of the mod's choice.

![A fight: a familiar of the Lab's shows its picture, a pulsing ring, over Rance's card](/characters/familiar.png)

## Classes

The game has eight classes: 1 Fighter, 2 Guard, 3 Gunner, 4 Sorcerer, 5 Healer, 6 Ranger, 7 Brawler
and 8 Civilian (`rq.ids.class`). [`rq.chara.class`](../reference/api/rq.chara.md#rqcharaclass)
(since 2.80.0) gives one of them a name, a short name, an icon and a vault filter of the mod's:

```lua
rq.chara.class(rq.ids.class.SORCERER, {
  name = "Witch", short = "WI",
  icon = "icons/witch.png",        -- fitted to the game's class icon
  filter = "icons/witch-filter.png", -- the vault's button for the class's gear, 72 by 30
})
```

The name shows on the status page, the party screen, the character creator and in `rq.units`; the
short name in an item card's list of the classes that may equip it; the icon on the cards and the
item card. They show on the screens the game makes after the call, so call it at the top level of
`init.lua`. A class's stats, skills and gear stay the game's rules, which `rq.chara.on_recalc`,
`rq.chara.on_offer` and `rq.item.on_can_equip` change. A new class, 9 and up, is not made.

![The status page: Rance's class named Lab Knight, with the Lab's icon](/characters/class.png)

[`rq.chara.set_class`](../reference/api/rq.chara.md#rqcharaset_class) changes a character's class
as the game's character creator does: the old class's starting skills go, the new one's come with
the creator's uses and ranks, and the character is recalculated.

```lua
local old = rq.chara.set_class(iic, rq.ids.class.HEALER)
```

## Where to look

- The reference: [`rq.chara`](../reference/api/rq.chara.md), [`rq.item`](../reference/api/rq.item.md),
  [`rq.dungeon`](../reference/api/rq.dungeon.md), [`rq.monster`](../reference/api/rq.monster.md).
- The game's characters, monsters and models, with their numbers: Rance Browser's Names, Data and
  3D tabs ([Looking through the game's files](file-browser.md)).
