# Scenes

A scene is the game's dialogue: lines under a face, narration, pictures behind them, music, and
choices. A mod writes one in two ways:

- **In Lua**, with [`rq.scene.play`](../reference/api/rq.scene.md) and the calls of the scene's
  `s` (since loader 0.18.0).
- **As a file**, a JSON file in the mod's folder that RQ MOD plays (since loader 2.60.0). It needs
  no code for the lines, other programs can read and write it, and
  [the scene editor](scene-editor.md) writes it in fields and plays it in the game.
  Its Lua calls only what only Lua knows, through functions the mod names.

Both play the same way: over the current screen (the hub, a quest's map, the castle), taking the
clicks, with the game's read flags (skip mode passes only lines the player has read). Faces,
backgrounds and music are the game's CG and music numbers; [Rance Browser](file-browser.md) shows
them with their numbers. A face can also be a picture of the mod's own ([Pictures](pictures.md)),
and the music a file of the mod's own ([A track of your own](music.md#a-track-of-your-own)).
Rance Browser's Events tab also shows each of the game's own scenes as the game writes it, and
writes one as a scene file, as the scene editor's **New from a game scene...** does: a way to learn
how the game builds a scene, or to start one of your own.

## A scene in Lua

```lua
rq.scene.play(function(s)
  s.set(0, 5240, 0, 0)                  -- a background
  s.music(72)
  s.say(2310, "\"We are back here again?\"")
  s.say(2000, "\"The loot was good last time.\"")
  s.think(2000, "(This is going to be a long day.)")
  s.say(2310, "\"Which way?\"", { wait = false })
  local pick = s.choice({ "Left", "Right" })
  s.clear_text()
  s.narrate(pick == 1 and "They go left." or "They go right.")
end)
```

`rq.scene.play` waits until the scene ends and returns what the function returns. From
`rq.on_frame`, a callback or anywhere else, `rq.scene.start` plays it at the next frame in a
coroutine of its own and returns at once; `rq.scene.once(flag, fn)` plays it once per save. The
[reference](../reference/api/rq.scene.md) lists every call of `s`.

### Beeps

While a line's letters come in, the game plays two little sounds in turn for the letters inside
quotes and brackets (`"`, `“ ”`, `( )` and the Japanese ones), at most one per wait, unless the
player has Config's message speed at its fastest. Each face of the game has its pair (Rance's
915 and 916; most faces 901 and 902, 70 ms apart), and a picture of the mod's gets 901 and 902.
`rq.scene.beeps` (since loader 2.78.0) gives a face others: a sound file of the mod's
(`rq.sound.add` gives it a number the game plays as its own), the game's sounds, another face's
pair, or none.

```lua
local mira = rq.image.add("mira-face", "faces/mira.png")
local tick = rq.sound.add("sounds/tick.wav")
rq.scene.beeps(mira, { sounds = { tick }, wait = 90 })   -- one sound, every 90 ms at most
rq.scene.beeps(2310, 2000)                               -- this game face sounds as Rance's
```

`sounds` holds one or two sounds, played in turn, and `wait` the time before the next beep, one for
both or `{ 140, 70 }` one for each. A face keeps its beeps while the game runs, in the game's own
scenes too, so a voice pack is a list of these calls in `init.lua`; `nil` gives the face the game's
own again. One line can have its own with `{ beeps = ... }` in its options, and a scene file's cast
entry with its `beeps` ([The cast](#the-cast)).

### Voices

Rance Quest voices none of its lines, but its engine has a voice channel, and since loader 2.82.0 a
line can have a voice: `{ voice = ... }` in the options of `s.say`, `s.think` or `s.narrate`, a sound
file of the mod's by its path or a sound by its number.

```lua
rq.scene.play(function(s)
  s.say(2310, "\"Which way?\"", { voice = "voice/magic-which-way.ogg" })
  s.narrate("A bell rings far away.", { voice = 903 })   -- a sound of the game's
end)
```

The voice plays as the line's first letter shows. A file plays on the game's Voice mixer, which a
row of its own in Config's sound tab sets (**Voices**, under Beep Voices: its volume, Default and
Mute), so a player can turn the voices down or off and keep the other sounds. The backlog (Page Up
while a line waits) shows a voiced line in its own colour, and a click on it plays
its voice again.

![Config's sound tab with its rows Master, BGM, SFX, Jingles, Beep Voices and, under them, Voices, each with Low to High, Default and Mute](/voices/config-voices.png)

`rq.sound.add(path, { mixer = "voice" })` gives the file's number on the Voice mixer, for a mod that
gives its numbers out once in `init.lua`; a path in `voice` does the same. A voice and its line's
beeps both play: a mod that voices a face may give it `beeps = false` ([Beeps](#beeps)).

### Fights and items

`s.fight(opts)` plays a fight in the middle of a scene (since loader 2.82.0): it takes
`rq.battle.start`'s options and gives its two values, then shows the scene's pictures again as
they were, with a fade, and plays its track again, so the scene goes on over its own background.

```lua
rq.scene.play(function(s)
  s.background(5280)
  s.say(2000, "\"Something moves under the bed.\"")
  local how = s.fight({ enemies = { 0, rq.ids.monster.COCKROACH, 0 } })
  if how == "won" then
    s.say(2000, "\"Ha! Nothing to it.\"")
  else
    s.say(2000, "\"...That never happened.\"")
  end
end)
```

A lost fight does not end the game here: the scene goes on with the party as the fight left it,
and what a loss means is the scene's to say. `s.item(ii)` shows an item the party got, as the game
shows an item a scene hands over: its jingle, then its window, which waits for a click. Give the
item first, with `rq.item.give`.

## A scene as a file

Set `loader` to `2.60.0` in `mod.json`. A scene file goes in the mod's folder, by convention
`scenes/<name>.json`:

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/scene.schema.json",
  "format": 1,
  "cast": {
    "pluepet": { "face": 2816 },
    "rance": { "face": 2005 }
  },
  "steps": [
    { "set": { "wallpaper": 5510, "background": 5280 } },
    { "music": 93 },
    { "say": "pluepet", "text": "\"Hellooo! Mr. Rance, the Pluepet Company has found your {item}!\"" },
    { "say": "rance", "text": ["\"About time.\"", "\"Next time, be quicker.\""] },
    { "end": "clear" }
  ]
}
```

```lua
rq.scene.play(rq.scene.file("scenes/delivery.json", { vars = { item = "Lens" } }))
```

`rq.scene.file` takes a path in the mod's folder and gives a scene file, which `rq.scene.play`,
`once` and `start` take in place of a function. It reads nothing: the file is read and checked each
time it plays, so an edit shows at the next play, with no reload.

The `$schema` line points at the format's specification, the
[scene schema](/schemas/scene.schema.json). With it, VS Code checks the file as you type, completes
the steps' names and options, and shows what each one does on hover. A file has:

| Field | |
| --- | --- |
| `format` | `1`. RQ MOD plays every format it knows and refuses a newer one, saying so. |
| `steps` | The scene, played in order. |
| `once` | Optional. An event flag: the scene plays once per save, as `rq.scene.once`. |
| `cast` | Optional. Names for faces ([The cast](#the-cast)). |

### Steps

Each step is an object named by its one step key, which holds its main value; its options sit
beside it. One step per object.

| Step | Example | What it does |
| --- | --- | --- |
| `say`, `think` | `{ "say": 2310, "text": "\"Hey.\"" }` | A character's line, or thought. The face is a CG number, a [cast](#the-cast) name or a picture path. Options: `name` (the name plate), `hide_face`, `page` (the game's E frame), `wait` (false: no click, as above a choice), `voice` (a sound number or a sound file's path, played with the line's first page; since RQ MOD 2.82.0, see [Voices](#voices)). |
| `narrate` | `{ "narrate": "The bathhouse is quiet." }` | Narration. Options: `paper` (the paper frame), `page`, `wait`, `voice`. |
| `clear_text` | `{ "clear_text": true }` | Clears the message window. |
| `speed` | `{ "speed": 0 }` | The text speed, in milliseconds per character. |
| `background`, `wallpaper`, `mask_wallpaper`, `portrait`, `mini`, `cg` | `{ "background": 5280, "effect": 1, "time": 500 }` | A picture on that layer: a CG number or a picture path. `effect` is the game's transition, `time` its length in milliseconds. |
| `background_in`, `background_out` | `{ "background_out": true, "time": 800 }` | A background coming in, or going. |
| `set` | `{ "set": { "wallpaper": 5510, "background": 5280 } }` | Several layers at once (`wallpaper`, `background`, `portrait`, `mini`, `cg`), with an `effect`. |
| `black`, `white`, `clear` | `{ "black": true, "time": 800 }` | The screen to black or white, or cleared. |
| `flash`, `shake`, `shake_face`, `shake_portrait` | `{ "shake": true }` | A flash, or a shake (`mode`). |
| `music`, `sound`, `jingle` | `{ "music": 93 }` | Music by number (`effect`, `time` for its fade), until the scene ends: then the track before it comes back. A sound, a jingle (`wait`): the game's by its number, or a sound file of the mod's by its path, `{ "sound": "sounds/door.ogg" }` (WAV, OGG, FLAC, Opus or MP3; since RQ MOD 2.78.0). |
| `wait_click` | `{ "wait_click": true }` | Waits for a click. |
| `world_map` | `{ "world_map": 1 }` | The game's world map with a place's tag, as a quest's start shows it: a place of the game's (1 to 40; 1 is Cidade), a place a mod made with `rq.world.place` by its id, `"edo:harbour"` (since RQ MOD 2.81.0; see [Places and the hub](places.md)), or a point of the mod's own, `{ "x": 640, "y": 300, "name": "Our Camp" }`. A click goes on, and the pictures and the message window are cleared after it. Since RQ MOD 2.62.0. |
| `credits` | `{ "credits": { "sections": [ { "title": "Story", "names": ["Mira"] } ] }, "into": "watched" }` | A roll of credits of the mod's own, in the look and the time of the game's staff roll, with the fields of `rq.scene.credits`; `into` gets true when it played to its end. A cast entry's `face` may be a [cast](#the-cast) name. See [Credits](own-game.md#credits). Since RQ MOD 2.79.0. |
| `fight` | `{ "fight": { "enemies": [0, "Cockroach", 0] }, "into": "how" }` | A fight, as `s.fight`: `enemies` by rank (a monster's number, its name as RQ MOD names it, a mod's monster's id, or 0 for none) and their `names`, or a mod's enemy `group`, with `background`, `music` (a number or a path), `boss`, `strong`, `double_hp`, `escape`, `gold` and `exp` as `rq.battle.start` takes them; `into` gets `"won"`, `"lost"` or `"other"`. See [Fights and items](#fights-and-items). Since RQ MOD 2.82.0. |
| `item` | `{ "item": "Leather Armor", "into": "armor" }` | Gives the party an item (its name, number or a mod's item's id), in the vault or, with `"place": "quest"`, the quest's storage, and shows it in the game's item window with its `fanfare` (the jingle, 1008 by default: a sound's number or path, or false); `into` gets its instance. Since RQ MOD 2.82.0. |
| `camera` | `{ "camera": { "to": { "party": true, "up": 12 }, "pitch": -75, "ms": 1500 } }` | The 3D view's camera, on a quest's map or in a fight: `"hold"`, `"release"` (with `ms`, its way back's time) or a move with the fields of `rq.camera.move` (`to`, `look`, `pitch`, `yaw`, `roll`, `fov`, or a `path` of poses, with `ms` and `ease`). It waits for the move's end unless `"wait": false`. A file that held the camera gives it back at its end; away from a map and a fight the step is passed by. See [The camera](camera.md#in-a-scene-file). Since RQ MOD 2.83.0. |
| `choice` | [Choices](#choices) | The game's choice menu. |
| `if` | [Conditions](#conditions) | Steps that play when a condition holds (`then`), or else (`else`). |
| `flag`, `unflag` | `{ "flag": "mymod:met_mira" }` | Sets or clears an event flag, as `rq.scene.seen`. |
| `call` | `{ "call": "deliver", "args": [1], "into": "item" }` | A function of the mod ([The mod's functions](#the-mods-functions)). |
| `label`, `goto` | `{ "label": "ask" }`, `{ "goto": "ask" }` | A place in the file, and a jump to it, also into or out of nested steps. |
| `end` | `{ "end": "clear" }` | Ends the scene. Its value is what `rq.scene.play` returns. |
| `cmd` | `{ "cmd": "字色", "args": [255, 200, 200] }` | Any game command, as `rq.scene.cmd`. |
| `note` | `{ "note": "A comment." }` | Does nothing: a comment for whoever reads the file. |

### Lines and pages

The game's lines are speech in quotes, so a line in JSON has them escaped: `"\"Hello.\""`. `\n`
breaks a line in the window. A `text` (or `narrate`) that is a list is one page per entry, each
waiting for a click, the way the game writes a long line:

```json
{ "say": "magic", "text": ["\"Fine.\nBut only one more round.\"", "\"Then we go home.\""] }
```

`wait: false` shows the last page without waiting, as the game does for a question above its menu.

### The cast

`cast` gives faces names, so a line reads `{ "say": "mira", ... }`. Each name has a `face` (a CG
number or a picture path), and optionally a `name`, shown on the name plate, and its lines'
`beeps` ([Beeps](#beeps), since RQ MOD 2.78.0: a game face's number, `false`, or `sounds` and
`wait`, a sound by its number or by its path in the mod's folder). A character's other looks are
more names:

```json
"cast": {
  "pluepet": { "face": 2816 },
  "mira": { "face": "faces/mira.png", "name": "Mira", "beeps": { "sounds": ["sounds/tick.wav"], "wait": 90 } },
  "mira_angry": { "face": "faces/mira_angry.png", "name": "Mira", "beeps": { "sounds": ["sounds/tick.wav"], "wait": 60 } }
}
```

A step's own `name` replaces the cast's for that line. A picture path is added with `rq.image.add`
under a key of the mod, so each picture takes one of the 256 mod images.

### Choices

```json
{ "say": "pluepet", "text": "\"Which one shall we track down?\"", "wait": false },
{ "choice": [
    { "text": "The steam room", "steps": [ { "narrate": "Hot. Very hot." } ] },
    "-",
    { "text": "The cold pool", "comment": "Brr.", "if": { "seen": "mymod:pool" }, "goto": "pool" },
    { "text": "Leave", "end": "abandon" }
  ], "into": "pick" }
```

A row has a `text`, and optionally a `comment` (shown in the game's comment window), `r`, `g`, `b`
(its color), a `sound` (a number or a sound file's path), an `id`, an `if` (the row shows only when the condition holds), and where it
goes: its own `steps` (then the scene goes on after the choice), a `goto`, or an `end`. A row that is
only a text has no way of its own: the scene goes on. `"-"` is a separator line. `into` keeps the
pick's id in a variable; a row's id is its place in the list, from 1, unless it has one. The menu
cannot be cancelled. `x` and `y` place it.

Rows only Lua can build come from a function: `{ "choice": { "call": "lost_items" }, "into":
"pick" }` shows the rows the function returns, as `s.choice` takes them.

### Conditions

```json
{ "if": { "all": [ { "gold": 100 }, { "not": { "seen": "mymod:paid" } } ] },
  "then": [ { "say": "teller", "text": "\"Well, traveller?\"" } ],
  "else": [ { "say": "teller", "text": "\"Come back later.\"" } ] }
```

| Condition | Holds when |
| --- | --- |
| `{ "seen": "mymod:met" }` | The event flag is set (a mod's, or one of the game's). |
| `{ "var": "pick", "is": 2 }` | A variable is that value; `at_least` and `at_most` compare numbers. `"is": null` holds for a variable not set. |
| `{ "call": "owned", "args": [412] }` | The mod's function returns anything but nil and false. |
| `{ "not": c }`, `{ "all": [c, ...] }`, `{ "any": [c, ...] }` | |
| `{ "cleared": 126 }` | A quest was cleared at least once. |
| `{ "recruited": "Kaoru Quincy" }` | A character is in the roster. |
| `{ "in_party": "KAORU_QUINCY" }` | A character is in the party. |
| `{ "has_item": 412 }` | The player has the item: worn, in the vault or in the storage. |
| `{ "gold": 50000 }` | The player has at least that much gold. |
| `{ "chance": 30 }` | A roll of 30 in 100. |

A quest, a character or an item is a number, a name or key as [`rq.ids`](ids.md) gives it, or the
id of one a mod defined (`"mymod:lotion"`). Anything else is a function's job.

### Variables in text

`{name}` in a line, a name plate, a row's text or comment takes the variable `name`: one set by
`into` (a choice's pick, a function's result), or given at the start in `rq.scene.file`'s `vars`. A
variable that is not set shows as written, and the log names the line. <code v-pre>{{</code> and <code v-pre>}}</code> are
braces.

### The mod's functions

A file calls only the functions its mod names, by name:

```lua
rq.scene.functions({
  found_alone = function(ctx) return rq.item.count(contract_item()) > 0 end,
  deliver = function(ctx, s)
    local ii = rq.item.give(contract_item(), { place = "vault" })
    s.item(ii)                                  -- the game's moment for an item
    return rq.item.get(ii).name                 -- into "item"
  end,
  lost_items = function(ctx)
    return { { id = 11, text = "Boots" }, { id = 12, text = "Gloves" } }
  end,
})
```

Each gets `ctx` first: `ctx.vars` (the file's variables; a change shows in the file), `ctx.path`,
`ctx.step` (the step's place, such as `steps[4].then[1]`) and `ctx.mod`. Then the scene's `s`, so it
can play steps of its own, and the step's `args` (JSON's `null` as nil). What it returns goes to the
step's `into`, decides a `call` condition, or is a choice's rows. An error in a function ends the
scene and is logged with the step's place.

### Labels and goto

`goto` jumps to a `label` anywhere in the file, also inside an `if` or a row's steps: after the
nested steps end, the scene goes on after the step that holds them. A loop is a `goto` back to a
label; one that would show nothing at all (no line, choice or wait) is stopped after 10000 steps.
`rq.scene.file`'s `from` starts the file at a label, or at any step by its place as the problems
name it (`steps[4]`, `steps[3].then[0]`, `steps[2].choice[0].steps[1]`, from 0; since 2.61.0). From
a step inside an `if`'s branch or a choice's row, the rest of that list plays, then the steps after
the `if` or the choice, as if the branch had been taken.

### A quest's run

`end`'s value is what `rq.scene.play` returns, so a [quest's](new-quests.md) `run` can end as the
file says:

```lua
rq.quests.define({
  id = "mymod:lotion_quest", name = "The Lost Lotion", open = true,
  run = function(q) return rq.scene.play(rq.scene.file("scenes/bathhouse.json")) end,
})
```

```json
{ "format": 1, "steps": [
  { "narrate": "The bathhouse is quiet. Two doors lead on.", "wait": false },
  { "choice": [
      { "text": "The steam room", "steps": [
          { "narrate": "A small bottle shines on the bench." },
          { "call": "give_lotion" },
          { "end": "clear" } ] },
      { "text": "The cold pool", "steps": [
          { "narrate": "Only cold water here. Nothing to find." },
          { "end": "abandon" } ] }
  ] }
] }
```

A scene file can also play inside a Lua scene: `rq.scene.file("scenes/intro.json")(s)` plays its
steps there and returns its `end` value.

### Problems

A file with problems does not play: each problem is logged with its place, and the scene does not
open (from `rq.scene.play`, it returns nothing). `rq.scene.check(path)` gives them without playing:

```lua
for _, p in ipairs(rq.scene.check("scenes/delivery.json")) do rq.log(p) end
```

```
scenes/delivery.json: steps[4].then[0].say: "pluepett" is not in the file's cast
scenes/delivery.json: steps[6]: "say" has no field "txt"
```

The checks are those of the schema, and what a schema cannot say: each `goto`'s label, each label
once, each function named by `rq.scene.functions`, each game name, and each picture's file.

### Playing a file from outside

`rqmod-ctl playscene MOD FILE [FROM] [name=value ...]` plays a mod's scene file in the running
game, read anew, as `rq.scene.start` would: from FROM when given (a label or a step's place), with
the file's values (`vars`) given as `name=value`, each a whole number, a number with a decimal
point, `true`, `false`, or else the text as written (since 2.61.0); a value in single quotes is the
text inside them, so `n='5'` gives the text "5" where `n=5` gives the number (since 2.62.1). It
answers `ok`, `err busy` while a mod scene plays or waits to, or the file's problems, one per line.
`rqmod-ctl playscene stop` ends it before its next step.
[The scene editor's Play button](scene-editor.md#playing-it-in-the-game) and agents use it; the
file's functions run for real, so play on a save you can lose.

```powershell
.\xsystem4\rqmod-ctl.exe playscene mymod scenes/delivery.json
.\xsystem4\rqmod-ctl.exe playscene mymod scenes/delivery.json "steps[2].choice[0].steps[1]" alone=true "item=Iron Sword"
.\xsystem4\rqmod-ctl.exe playscene mymod scenes/delivery.json "code='0042'"
```

While another program talks to the game (the scene editor, another `rqmod-ctl`), `rqmod-ctl` waits
its turn, up to 10 seconds (since 2.62.1).

`rqmod-ctl playscene status` says what plays (since 2.61.0): `idle`, `waiting MOD FILE` while the
file waits for the game to let it in, or a line per file that plays, the outermost first, as
`playing MOD FILE PLACE`, PLACE the step that plays or waits for a click or a pick:

```
playing mymod scenes/delivery.json steps[2].choice[0].steps[1]
```

`rqmod-ctl scenefunctions MOD` gives `ok`, then the names the mod gave `rq.scene.functions`, one per
line (since 2.61.0).

## Trivia

The game's Trivia (TRIVIA on the system bar) keeps what its scenes teach the player: pages of text
over a picture, unlocked as the story goes, listed with the unread first. `rq.trivia` (since loader
2.82.0) adds entries of the mod's own beside the game's:

```lua
rq.trivia.add({
  id = "harbour", title = "The Harbour", kind = "information",
  text = "Ships from JAPAN dock here.$The fish market opens at dawn.",
  below = "Seen from the castle, the lights look like a second sky.",
})
```

- `text` is the page's text, `$` a line break as in the game's entries; `below` the lower part,
  under the picture's band; `cg` the picture, 700 by 700 (a CG number or a picture file of the
  mod's), the game's plain page by default; `kind` the filter that shows it (`"important"`,
  `"profile"` or `"information"`); `sort` its place in the list, smaller first, 400 by default,
  after the game's. `text` can be a function, run each time the page shows, for a page that changes
  with the game.
- An entry is locked until the mod unlocks it. In a scene, `rq.trivia.unlock(id, { show = true })`
  does what the game does: it says the entry was added and asks whether to read it now.

```lua
rq.scene.play(function(s)
  s.say(2000, "\"So that's how the harbour works.\"")
end)
rq.trivia.unlock("harbour", { show = true })
```

- Each entry is numbered after the game's 93, by the mod's id and the entry's id for each save, so
  it keeps its place and whether it was read. The save keeps both, as it keeps the game's. With the
  mod removed, its entries are hidden at the save's load and come back with it.
- In a [game of your own](own-game.md), the game's first two entries, which a new game unlocks,
  stay locked.

![A Trivia entry of the Test Lab's, with its lower part, and the Lab's entries in the list](/trivia/trivia-page.png)
