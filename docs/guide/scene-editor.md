# Writing scenes in the scene editor

RQ Scene Editor (`rq-scene-editor.exe`) writes a mod's [scene files](scenes.md#a-scene-as-a-file)
without Lua and without typing JSON. It lists a mod's scenes and shows each one's steps with their
branches, edits each step in fields of its own, draws the stage as the game draws it from the game's
own pictures and font, checks the file with RQ MOD's own checker as you type, and plays it in the
running game. Its **Translate** mode puts the game's own text into another language, as a
[language pack](languages.md).

It came with RQ MOD 2.62.1, a program with
[a repository of its own](https://github.com/RQ-Modding/rq-scene-editor) that RQ MOD's package
carries. Its version (1.0.0 in 2.62.1, 1.0.1 in 2.63.0, 1.1.0 in 2.77.0, 1.2.0 in 2.90.0) shows at
the bottom left of its window.

![A line selected: the stage shows the speaker's face, the name plate and the page as the game lays them out, with the value given to {item}](/scene-editor/line.png)

## Opening it

`rq-scene-editor.exe` is in the game's `xsystem4` folder, beside `xsystem4.exe`. Double-click it:
it opens the game folder above it and lists the mods in its `mods` folder. Run from somewhere else,
it asks for the game folder once and remembers it in `rq-scene-editor.json` beside it, with the
look, the last mod and file, and the values for Play. Click the game's name at the bottom to pick
another folder.

```
rq-scene-editor.exe --game "D:\Games\Rance Quest Magnum"
rq-scene-editor.exe --mod-dir "D:\Work\my-mod"
```

`--mod-dir`, or **Another mod's folder...** in the mods box, opens a mod that is not in the game's
`mods` folder. The editor only reads the game's files; what it writes is the mod's scene files, when
you save. On a screen that Windows scales, the window grows with the scale; `--scale`, from 1 to 4,
sets another size.

## The window

| Part | What it holds |
| --- | --- |
| Top bar | The mod, the file, Save, Undo, Redo; **▶ Play**, **▶ From here** and **■ Stop**, with the game's state beside them; the look, Copandon (dark) or Parchment (light) |
| Scenes, at the left | The mod's scene files (every `.json` under `scenes`, and any other scene file in the mod's folder), each with its count of problems; **+ New scene** and **+ New from a game scene...**; the open file's labels |
| Steps, in the middle | The steps as a list, a branch's steps folded under it; **Cast and file** is the second tab |
| The step, at the right | The stage at the selected step, the step's fields, and its JSON, folded |
| The bottom panel | **Problems**, **Game log** and **Find**, folded to their tabs while the file has no problem |

## A scene from one of the game's

**+ New from a game scene...**, under **+ New scene**, starts a file from one of Rance Quest's 1,323
scenes (since 1.1.0). Search for it by its name in the game's code, which is Japanese (`カオル` for
Kaoru's scenes; Rance Browser's Events tab finds a scene by its speakers and its English text, and
shows its name), pick it, and name the file. The editor writes it into the mod's `scenes` folder
(`game-scene-0883.json` unless you name it) and opens it.

![New from a game scene: the game's scenes whose name has カオル, one of them picked](/scene-editor/from-game.png)

It is the file Rance Browser's **Export as a scene file...** writes ([Looking through the game's
files](./file-browser)): the scene's pages as lines with their faces in the cast, its pictures,
music and sounds, its choices with what each answer does, a test the scene files know as that
condition, and any other test as a value under **Values for Play**, so that Play from here and Play
in the game go the way you pick. What a scene file cannot do is a note with the game's code, and a
call of the game's a `cmd` step; read them before you play the file in the game, as some of the
game's calls change the save.

![A game scene made into a file: its first note, then its pages with the game's faces](/scene-editor/from-game-made.png)

Its first note says what it is: the game's text, for your own use, to learn how the game writes a
scene or to rewrite it into your own. A mod you share holds your own words.

## Steps

**+ Add step** puts a step of any kind after the selected one, and the **+** that shows between two
rows puts one there. Drag a row to move it, also into a branch or out of one. Each kind has fields
of its own: a line's speaker and pages, a picture's number with **Pick...**, an effect or a shake
by its name, a place of the world map (one of the game's, a mod's place by its id or a point of
the mod's own), a fight's monsters by rank or a mod's enemy group, an item and where it goes, a
line's voice (since RQ MOD 2.82.0). What you type shows in the list and on the stage at once,
and one Ctrl+Z takes back a field's whole change. An optional field left empty is taken out of the
file, so the game's default applies. **JSON**, under the fields, shows the step as the file holds
it and takes a change by hand.

For a line, pick the speaker from the cast or any face; each page is a field of its own, with
**+ page**. The stage lays the page out as the game's message box does: the game's font, a long line
broken between words, the indent after an opening quote, four lines a page. The editor warns of what
the box cannot show: a fifth line (the game cuts it off), a character the game's text cannot hold
(an emoji, a Greek or Cyrillic letter: the accented letters of the Latin alphabet it holds since
RQ MOD 2.90.0), and a `{name}` that nothing sets.

**▶** on the stage plays the selected step's motion: the game's transitions, a background sliding
in, shakes, the flash, the letters coming in at the text speed, the world map's tag. **Play from
here**, under the stage, plays the scene on from the selected step without the game: a click or
Space shows the next page, a choice waits for a click on a row, an `if` asks which way it goes,
music and sounds play. A mod's function is passed by and named under the stage, and so are a
fight and a roll of credits, which play only in the game; an item plays its fanfare and waits for a
click, as the game's item window does. Escape stops it.

A line's **Voice** is a sound by its number or a file of the mod's by its path; Play from here plays
it as the line's first page begins. In the game it plays on the Voice mixer, which Config's sound
tab sets in its Voices row ([Voices](scenes.md#voices)). A fight's **Into** gets its result
(`won`, `lost` or `other`) for an `if` after it, and an item's its instance for a `call`. The step
`credits` has its own row with **Into**; the roll itself is written in its JSON under the fields
([Credits](own-game.md#credits)). The step **CAMERA** (since RQ MOD 2.83.0) holds the 3D view's
camera, moves it or gives it back, with the way back's time and **Wait for its end**; a move's pose
or path is written in its JSON ([The camera](camera.md#in-a-scene-file)). Play from here passes it
by, as the camera moves only in the game.

A line makes the game's little sounds as its letters come in, as in the game: each face of the
game has its own pair, and a picture of the mod's gets the game's default pair, unless its cast
entry has **Beeps** of its own ([Cast and file](#cast-and-file)). They sound only inside quotes
(`"`, `“ ”`, `( )` and the Japanese ones), so a line written without quotes is silent, and
narration makes none.

## Faces, pictures, music and sounds

![Pick... on a line's speaker: the file's cast first, then the game's faces by character](/scene-editor/picker.png)

**Pick...** beside a picture, a face, a track or a sound opens a window of the game's own: the faces
and the standing pictures by character (RQ MOD's names), the backgrounds, the game's other CGs by
hundreds, and the pictures in the mod's folder. Search by a number or a name; a double click or
**Use** writes the pick. For a line's speaker the file's cast comes first, and **Add to the cast
as...** puts another face into the cast with a name. The scene CGs, the game's event pictures with
its adult scenes among them, show only after **Show the scene CGs**. A track or a sound plays with
**▶** before you pick it.

A sound, a jingle and a choice's row also take a sound file of the mod's: type its path in the mod's
folder (`sounds/door.ogg`; WAV, OGG, FLAC, Opus or MP3) in the place of a number. Its length shows
under the field and **▶** plays it; in the game RQ MOD gives it a sound number of its own as the
scene plays (since RQ MOD 2.78.0). A music step's track takes one too: RQ MOD plays it as a track of
the mod's own (`rq.music.add`, since RQ MOD 2.82.0), and **Play from here** stops the game's music
and plays the file once.

The pictures, the music and the font come from your copy of the game; the editor carries none.

## Choices and conditions

![A choice's row selected: its text, comment, the condition that shows it, and the menu on the stage](/scene-editor/choice.png)

A choice's rows are listed under it. Click a row for its fields: the text, the comment (shown in
the game's comment window), **Shown if** (the row shows only when its condition holds), **Does** (go
on after the choice, with steps of its own; go to a label; or end the scene with a value such as
`clear`), its colour and its sound. An `if` has its `then` and `else` under it.

A condition is built from checks, each a kind from a list: a flag, a variable, the mod's function,
a quest cleared, a character recruited or in the party, an item owned, the gold, a chance. **Not**
turns a check around, and **+ Group** adds a group: **All of**, **Any of**, **Not all of** or **None
of**. Quests, characters and items come from RQ MOD's names, by name or number, or as a mod's own id
(`mymod:thing`).

A `goto` picks one of the file's labels, and a label renamed takes the go-tos to it with it.

## Cast and file

![Cast and file: the cast, the values for Play, and the mod's functions the file calls](/scene-editor/cast.png)

The second tab of the steps. **Cast**: each entry's face, name plate, beeps and the lines that use
it; a renamed entry takes those lines with it. **Beeps** are the sounds its lines make as their
letters come in: the face's own (shown under the list), another face's of the game, one or two
sounds of its own (each the game's number or a file of the mod's) with the wait after each, or none.
Play from here plays them (since RQ MOD 2.78.0).

![A cast entry's Beeps: a sound file of the mod's and one of the game's sounds, with the wait after each](/scene-editor/beeps.png)

**Values for Play**: each `{name}` of the file, with the
value Play gives it (as a mod's `vars` would) and its type (a text, a number, true or false, or none),
and the choice or call that sets it in the scene; the stage shows the value too. **The mod's
functions this file calls**, each with where it is called and, with the game running, whether the mod
names it.

## Problems, the game's log and Find

The editor runs RQ MOD's own checker on the file as you type, the one the game runs before it plays a
scene, so its problems are the game's, in the game's words, with the game's names of quests,
characters and items. A file with a problem does not play in the game. Click a problem to go to its
step, row or cast entry. With the game running the mod, a call to a function the mod does not name
with [`rq.scene.functions`](scenes.md#the-mods-functions) is a problem too, as in the game.

**Game log** shows the lines the game writes in `logs\rqmod.log` for the open mod, as they come; a line
that names a place of a scene file opens that file there. **Find** (Ctrl+F) looks for a text in every
line, name plate, choice row and value of the mod's scene files, and a click on a hit opens it.

## Playing it in the game

Start the game with RQ MOD (2.61.0 or newer), with the mod in its `mods` folder: the folder the editor
has open. The pill beside the buttons says what the editor sees: the game not running, running with
RQ MOD's version, the mod not loaded, or loaded from another folder.

- **▶ Play** (F5) saves the file and plays it in the game from its first step.
- **▶ From here** (F6) plays it from the selected step.
- **■ Stop** (Shift+F5) ends it at its next step, after the click its line waits for.

The step the game plays is lit in the list. The game lets a scene in at its next frame, unless the
System menu or Config is open, a scene of its own plays, or it is saving. Play sends the **Values for
Play**; a text that looks like a number, true or false goes as a text from RQ MOD 2.62.1.

What plays is the saved file, with the mod's functions and the game's commands for real: play on a
save you can lose. Play is [`rqmod-ctl playscene`](scenes.md#playing-a-file-from-outside) from a
window.

## Translating the game

RQ MOD 2.90.0 shows the game in another language from a [language pack](languages.md): a mod that
names the language in its `init.lua` and holds the translation as JSON files. **Translate**, beside
**Scenes** at the top, writes those files for you, with each line's key as RQ MOD makes it.

Open the mod that will be the pack (a new one is a folder with a `mod.json`) and click
**Translate**. **Make a pack...** asks for the language's code (`pt-BR`), its name in the language
itself (`Português (Brasil)`), the folder of its files (`lang`) and the credits, writes the
`rq.lang.pack` line into the mod's `init.lua` and makes the folder. A mod with packs lists them in
the box beside the button.

![The Translate mode: a game scene's pages with each English line over its Portuguese, and the page on the stage](/scene-editor/translate.png)

- **Scenes**, on the left, lists the game's scenes by their name in its code, each with how many of
  its lines are done. **Texts** lists what the game's code shows (item names and descriptions,
  menus, quests, messages) by the source file it is in. **Mods** lists the mods' texts (see below).
  The search finds a scene, a source file, an English line or a translation, and **Only what is
  left to do** hides what is done.
- In the middle, a scene's pages, each with its face and name plate, and each line's English with
  its field under it. A line said again takes the first one's text, and a line with no English
  words (`......`) stays as it is. Under a field, what RQ MOD would leave in English: a character
  the game's text cannot hold, or format codes (`%d`, `%s`) that are not the English's.
- On the right, the page as the game will show it in the language, how many lines it takes of the
  box's four (three in a big frame), and the English page under it.
- **Play in the game** plays the scene in the running game with the pack's lines, as a scene file
  of the mod's, so nothing of your save changes. The game must run with the mod, as for
  [Play](#playing-it-in-the-game).
- **Save** (Ctrl+S) writes the pack's files: a scene's lines into `scenes/<scene>.json` under the
  pack's folder, the texts into `texts/<source file>.json`, a mod's texts into `mods/<mod id>.json`.
  The editor also saves when it closes.

![The Texts tab: the texts of a source file of the game's code, one found by the search, with its Portuguese](/scene-editor/translate-texts.png)

### The mods' texts

**Mods** lists RQ MOD's own texts (Config's Other 2, its RQ MOD page, the title's links) and each
mod of the game's `mods` folder that has texts to translate, with the mod you have open: the texts
of its `lang/en.json` by name, then the texts of each of its scene files (lines, speakers' names, a
choice's rows), as RQ MOD 2.91.0 shows them in the language (see
[A mod's own texts](languages.md#a-mods-own-texts)). Under a field, a `{value}` the English has
and the translation lacks, one the English does not have, and in a scene file's text a character
the game's text cannot hold.

![The Mods tab: RQ MOD's own texts, with Config's Other 2 in Portuguese](/scene-editor/translate-mods.png)

For a large translation, the command line hands out batches and takes them back:

```
rq-scene-editor.exe --lang-batch batch.json --pack "D:\Games\Rance Quest Magnum\mods\my-pack\lang" --scenes 100..120
rq-scene-editor.exe --lang-merge batch.json --pack "D:\Games\Rance Quest Magnum\mods\my-pack\lang"
rq-scene-editor.exe --check --lang "D:\Games\Rance Quest Magnum\mods\my-pack\lang"
```

`--lang-batch` writes the lines still to do (or `--texts`, the code's texts, or `--mods`, the
mods' texts, `--mods rqmod` RQ MOD's alone) with each key, page, speaker, the line before it and
the English, and an empty `text` to fill. `--lang-merge` takes the
filled file back into the pack and lists what it refuses. `--check --lang` checks the pack as
RQ MOD reads it, with the pages too long for the box. A batch holds the game's English: keep it out
of the pack and of any repository.

## Keys

| Key | |
| --- | --- |
| Ctrl+S | Save |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Up, Down | The step before, the step after |
| Alt+Up, Alt+Down | Move the selected step |
| Ctrl+D, Delete | Copy the selected step, delete it |
| F5, F6, Shift+F5 | Play, From here, Stop, in the game |
| Ctrl+F | Find |

## The file it writes

The editor writes every scene file in one layout, so that a change moves only the lines it changes:
a step on one line, a branch's steps under it, four spaces further in. A file laid out by hand or by
another program keeps its values, and its first save asks before it rewrites the file in this
layout. A file in a newer scene format than the editor knows opens read-only, as does one the game
cannot read: fix that one in a text editor, and the editor reads it again as soon as it changes.

## On the command line

```
rq-scene-editor.exe --check --game "D:\Games\Rance Quest Magnum" --mod my-mod --strict
```

`--check` reads every scene file of a mod (`--mod`), of all the game's mods, or of a folder (`--dir`)
as RQ MOD reads it, checks it with RQ MOD's checker and prints a JSON report; with `--strict` it exits
1 when RQ MOD would not play a file, for a check before you share a mod. `--format FILE...` writes
files in the editor's layout, and `--shot` draws the window into a PNG, as for this page. The
editor's [README](https://github.com/RQ-Modding/rq-scene-editor#on-the-command-line) lists them all.
