# A game of your own

Since loader 2.79.0 a mod can make Rance Quest its own game: a new game that starts with the
mod's party and the mod's first quest in the place of the game's prologue, none of the game's own
quests opened by its story, the mod's name on the window and in the game's texts, the world set
where the mod's story needs it, and a roll of credits at its end. Everything else stays the
game's: the title screen, the hub, the vault, the shop, the fights and the saves.

This page puts those calls together. Each example is part of one `init.lua`; set `loader` to
`2.79.0` in its `mod.json`. The quests, scenes, characters and maps the mod's story is made of
have pages of their own: [Quests of your own](new-quests.md), [Scenes](scenes.md),
[The scene editor](scene-editor.md), [Characters](characters.md), [A room of your own](mod-rooms.md)
and [A dungeon from pieces](map-editor.md).

## The switch

`rq.game.own` makes the game the mod's own. Call it at the top level of `init.lua`, so the game's
first start already runs under it:

```lua
rq.chara.define({ id = "edo:hana", name = "Hana", short = "Hana", class = 4, level = 3 })

rq.quests.define({
  id = "edo:arrival",
  name = "Arrival",
  text = "Hana reaches the city at dusk.",
  run = function(q)
    return rq.scene.play(rq.scene.file("scenes/arrival.json"))
  end,
})

rq.game.own({
  name = "Edo Quest",
  start = { party = { "edo:hana", 1 }, gold = 500, quest = "edo:arrival" },
})
```

A new game is the title's START with no autosave. There the game would run its prologue, quest
25, the Epiphany Cave. Under the switch the mod's `start` runs instead:

- **`party`**: 1 to 5 characters in rank order, each a defined character's id or a game
  character's number. They are recruited and made the party, and the game's starting characters
  (Rance, 19 and 22) that the list leaves out leave the roster. Above, Hana leads and Rance
  follows.
- **`gold`**: the money, the game's 200 when left out.
- **`items`**: items given into the vault, each an id or a number, one each (list an item twice
  for two).
- **`quest`**: the first quest, run in the prologue's place and as the game runs it: its clear
  counts, and the hub and the first autosave come after it. Or **`scene`**, a scene file played
  in its place, then the hub. With neither, the hub at once.

A save the player loads is played as it is: the switch changes only what a new game is and what
the game's story opens from then on.

### The game's own quests

The game opens its quests 1 to 301 by its story: each quest's clear, each visit to the quest list
and each load opens the next ones. Under the switch none of them opens, so the quest list holds
the mod's own quests. `keep` names the game's quests that may still open as its story opens them:

```lua
rq.game.own({
  start = { quest = "edo:arrival" },
  keep = { 77, 126 },  -- these two open as the game's story would open them
})
```

A quest a save has already opened stays open, and `rq.quests.set_state` and `unlock` still open
any quest, a game one too, when the mod's story wants one.

### Rance Castle

The game opens Rance Castle at one of its quests' clear. Under the switch it stays shut unless
`castle = true`, which opens it from the new game on, with the rooms the game makes for a new
game and every mod's `rq.castle.room`.

### CG mode

Under the switch CG mode leaves the game's 219 pictures out: it shows the mods' own entries
alone, numbered from 1, which `rq.cgmode.add` makes (since 2.82.0, [In CG mode](pictures.md#in-cg-mode)).

### Trivia

A new game of the game's unlocks its first two Trivia entries, which tell of its story. A new game
of the mod's own leaves them locked, so Trivia shows the entries the mod adds and unlocks, after the
game's numbers (since 2.82.0, [Trivia](scenes.md#trivia)). The extras' music room lists the mod's
own tracks after the game's ([A track of your own](music.md#a-track-of-your-own)).

### Other mods

One mod at a time makes the game its own; a second mod's call names both. `rq.game.owner()` gives
the mod that did, so another mod can step aside or fit in:

```lua
if rq.game.owner() == nil then
  rq.quests.define({ id = "mymod:side", name = "A Side Story", open = true, run = function() return "clear" end })
end
```

`rq.game.on_new_game` runs a callback at every new game, with or without the switch: after the
game made the new game's state and, under the switch, after the owner's party, gold and items,
before the first quest. A mod that gives the player something at the start works the same in the
game's story and in a game of a mod's own:

```lua
rq.game.on_new_game(function(ctx)
  rq.item.give("mymod:starter-ring")
  rq.log("a new game; its first quest: " .. tostring(ctx.quest) .. ", its owner: " .. tostring(ctx.owner))
end)
```

## The window's name

`rq.game.own`'s `name` puts the mod's name in the window's title in the game's place, RQ MOD's
version still after it. Without the switch, `rq.ui.set_window_name` does the same:

```lua
rq.ui.set_window_name("Edo Quest")
```

Only the title changes. The game's own name stays where the game uses it, as in the folder of its
saves, so a game of a mod's own keeps the player's saves where they were.

## The game's texts

The game names itself in some of its texts: a line of Alice's, the trivia's title "Last Time on
Rance Quest", the title screen's notice. `rq.game.replace_text` replaces a text in what the game
shows, every line of its scenes and every text of its code that the code shows:

```lua
rq.game.replace_text("Rance Quest Magnum", "Edo Quest")
rq.game.replace_text("Rance Quest", "Edo Quest")
```

The longer text first, so "Rance Quest Magnum" becomes "Edo Quest" and not "Edo Quest Magnum".

A text of the game's code is also a name now and then: a file's, a picture's, a save's. RQ MOD
follows the code from each text to where it goes and changes it only where the code shows it and
never uses it as a name, so the saves and the game's files are found as before. `rq.game.texts`
lists what a replace would change, each row with whether it is shown and, when not, why:

```lua
for _, t in ipairs(rq.game.texts("Rance Quest")) do
  rq.log(t.kind, t.shown, t.where, t.text, t.why or "")
end
```

A replace changes the game's code in memory while the game runs, never its files, and lasts
until the game closes: call it from `init.lua`. The game's pictures with words on them (a CG with
the game's logo) are pictures, not texts: [Pictures](pictures.md) replaces them.

## Chapters and the world

The game's code reads the world, 1, 2 or 3, in much of what it does: the shop's stock, the
monsters' strength, the items, the quests, the castle and the world's badge on the system bar.
`rq.world.set` sets it:

```lua
rq.world.set(2)                    -- only the number, as Alice's "Return to World 1/2"
rq.world.set(2, { reset = true })  -- with the game's own transfer, as Alice's "Go to World 2/3"
```

With `reset` the game's world transfer runs after it, as at the end of a world: what it keeps and
what it starts again is under [`rq.world`](../reference/api/rq.world.md), and
`rq.world.on_transfer` and `on_transfer_after` run around it. It is refused while a quest runs.

A mod's chapters are its own: keep them in the save's data ([Data that follows the
save](save-data.md)) and open its quests by them. The world is for what the game's code reads.

```lua
rq.quests.define({
  id = "edo:the-pass",
  name = "The Mountain Pass",
  run = function(q)
    -- ...
    rq.savedata.set("chapter", 2)
    rq.world.set(2)  -- the monsters of chapter 2 are the game's second world's
    rq.quests.unlock("edo:the-capital")
    return "clear"
  end,
})
```

## Credits

`rq.scene.credits` plays a roll of the mod's own, in the look and the time of the game's staff
roll: the screen goes black while the background fades in and the music starts, then a page
every 10 seconds, its sections sliding up on the right and a character sliding down on the left,
the character's text fading in while the page stands. A left click asks the game's "Abridge staff
roll?", as in the game's roll.

![A roll of credits of a mod's own: on the left Rance's face in the game's frame with his name and a line of text under it, on the right the sections Story and Pictures in the game's green letters, over the game's own background of its staff roll](/own-game/credits.png)

```lua
rq.quests.define({
  id = "edo:the-end",
  name = "The Last Gate",
  run = function(q)
    rq.scene.play(rq.scene.file("scenes/ending.json"))
    rq.scene.credits({
      sections = {
        { title = "Story", names = { "Mira" } },
        { title = "Pictures", names = { "Mira", "Tomo" } },
        { title = "Testing", names = { "Ana", "Bea", "Caio" }, page = true },
      },
      cast = {
        { face = 2000, name = "Rance", text = "Off to find the next adventure." },
        { face = rq.image.add("edo:hana-face", "faces/hana.png"), name = "Hana", text = "Home, at last." },
      },
      music = "music/ending.ogg",
      logo = "EDO TEAM",
    })
    return "clear"
  end,
})
```

- **`sections`**: a title in the game's large green letters, and its lines (`names`), a text with
  line breaks or a list. A page holds up to four sections; `page = true` starts a new one, and a
  section of more than 14 lines goes on over the next pages under its title. The game's own roll
  starts each line with "・".
- **`cast`**: the characters, the first beside the first page and so on, each a face in the
  game's frame, a name on its plate and a text under it, laid out as the game's box lays out a
  character's. With more characters than pages, the rest have pages of their own.
- **`background`**: a CG of 1024 by 768, the game's or one from `rq.image.add`, or false for black;
  the game's roll's own by default.
- **`music`**: a game track, or a sound file in the mod's folder, played once from its start; the
  game's roll's track by default, false to leave the music as it is. When the roll ends the track
  that played before it comes back.
- **`logo`**: the text that ends the roll on the right side of the screen, as the game's "ALICE
  SOFT", 10 seconds.
- **`speed`**: faster or slower than the game's roll, 0.25 to 10 times. Handy while the mod is made.
- **`skip`**: false lets no click stop it.

It returns true when the roll played to its end and false when the player stopped it. It waits
until the roll ends, running the game's frames as the game's roll does, so call it in a quest's
`run`, a scene, or a job from `rq.spawn`, not straight from `rq.on_frame`.

In a scene file it is the step `credits`, with the same fields and `into` for what it returns:

```json
{ "credits": {
    "sections": [ { "title": "Story", "names": ["Mira"] } ],
    "cast": [ { "face": "hana", "text": "Home, at last." } ],
    "music": "music/ending.ogg",
    "logo": "EDO TEAM"
  },
  "into": "watched" }
```

A character's `face` may name an entry of the file's cast: its face, and its name on the plate
when the step gives none. `rq.scene.check` and RQ Scene Editor's check read the step as RQ MOD
plays it. The editor has no row of its own for it yet: it shows the step's JSON and keeps it as
written.

The game's own roll, at its endings, stays the game's: a game of a mod's own never reaches them.

## What stays the game's

- The title screen and its START, CONTINUE and the rest; the opening before the title.
- The hub, the vault, the shop, Rance Castle's own rooms, the party screen, Config.
- The fights and their rules, the result screen after a quest. A scene can play a fight in its
  middle and go on after it, and voice its lines (since 2.82.0: [Fights and items](scenes.md#fights-and-items),
  [Voices](scenes.md#voices)).
- The game's characters, items and monsters, which the mod uses or leaves alone; a mod's own come
  from [`rq.chara.define`](../reference/api/rq.chara.md), [`rq.item.define`](../reference/api/rq.item.md)
  and [Monsters and enemy groups](monsters.md). Their lines in a fight, after it and on a quest's
  map, and their events on a quest's map, come from
  [`rq.chara.lines`](../reference/api/rq.chara.md#rqcharalines) and
  [`rq.chara.events`](../reference/api/rq.chara.md#rqcharaevents) (since 2.80.0), as
  [Characters](characters.md) shows with their figures, familiars and classes.
- The save files and their folder.
