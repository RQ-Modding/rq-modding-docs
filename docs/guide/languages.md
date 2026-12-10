# The game in other languages

A language pack is a mod that holds the game's text in another language. The player picks the
language in the game, and the game's scenes, menus, items, skills, quests and characters show in
it. Words drawn into the game's pictures (the hub's titles, some buttons) stay English.

## Playing in another language

Install the pack as any mod. On the next start the title asks once whether to play in the new
language; the answer can be changed any time in **Config**, **Other 2**, **Language**, which lists
English, the game's own, and each language installed, with who made it.

![Config's Other 2 with Language picked: English and Labês on the right, and the setting's comment below](/lang/config.png)

The pick is kept with the save profile's window settings, and the game starts in it. A pick takes
hold at once: what the game shows next is in the new language, and a text already on the screen
changes when the game draws it again.

The saves stay in the game's English, whatever the language: a save plays in any language, and
without the pack.

## A pack of your own

A pack is a mod whose `init.lua` declares the language and the folder of its files:

```lua
rq.lang.pack({
  code = "pt-BR",
  name = "Português (Brasil)",
  folder = "lang",
  credits = "Translated by Ana and Rui.",
})
```

`code` is the language's code (letters, digits and `-`, such as `pt-BR`, `es`, `fr`), `name` its
name in itself as Config shows it, `credits` who made it. A pack of fixes to the English takes a
code of its own, such as `en-US`. The files are read only when the language is picked, so a pack
costs nothing to a player who plays in another language. See `rq.lang.pack` in the reference.

::: tip
RQ Scene Editor writes this line and the pack's files for you: its **Translate** mode shows each of
the game's scenes and texts, and the mods' texts, with the English beside your translation, the page
as the game will lay it out, and plays a scene in the game with your lines. See
[Translating the game](scene-editor.md#translating-the-game).
:::

The folder holds JSON files, in it and in folders inside it, as you like to sort them. Each is one
of three kinds: a scene's lines, texts of the game's code, and a mod's texts (see
[A mod's own texts](#a-mods-own-texts)).

**A scene's lines:**

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/lang.schema.json",
  "format": 1,
  "scene": "アリス／１１５",
  "lines": {
    "8f0d5a3c1b2e4d67": "Lição 1: ação, coração e pão.",
    "1e9a2b3c4d5f6071": "Que história é essa?"
  }
}
```

`scene` is the scene's name in the game's code. Each key is the English line's key, each value its
text in the language.

**Texts of the game's code** (menus, items, skills, quests, characters):

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/lang.schema.json",
  "format": 1,
  "texts": {
    "c508f49f7c527b74": "Masmorra de Malgrid, 5º Estrato"
  }
}
```

A text is put wherever the code shows it. A text the code uses as a name (a file's, a picture's, a
key's) stays English, so the saves and the game's files are found as before.

The [language pack schema](/schemas/lang.schema.json) describes the three kinds, so an editor such
as VS Code completes the keys and marks a mistake.

### The keys

A key is the English text's `rq.lang.key`: 16 hexadecimal digits, a hash of the English as the
game holds it. So a pack holds none of the game's English, only the language's text.

```lua
rq.log(rq.lang.key("Rance Quest"))  -- ddee87b03ca6a0f4
```

`rq.game.texts` finds the game's lines and texts with their whole English and, for a line, its
scene (`where`). This job, run in the game, writes the lines of one scene that hold a space into a
file of the mod's folder (its folder `lang/scenes` made first), each with its key, ready to fill
in:

```lua
local SCENE = "アリス／１１５"
local function json(s)
  return '"' .. s:gsub('[%c"\\]', function(c) return string.format("\\u%04x", c:byte()) end) .. '"'
end
local rows, seen = {}, {}
for _, t in ipairs(rq.game.texts(" ")) do
  if t.kind == "line" and t.where == SCENE and not seen[t.text] then
    seen[t.text] = true
    rows[#rows + 1] = "    " .. json(rq.lang.key(t.text)) .. ": " .. json(t.text)
  end
end
local f = io.open("lang/scenes/alice-115.json", "w")
f:write('{\n  "format": 1,\n  "scene": ' .. json(SCENE) .. ',\n  "lines": {\n')
f:write(table.concat(rows, ",\n"), '\n  }\n}\n')
f:close()
```

### What a text may hold

- UTF-8, with the characters the game's text can hold: Shift JIS's (English, Japanese and the
  usual signs) and the accented letters RQ MOD adds (Latin-1 and Latin Extended-A, such as á, ç,
  ñ, ü, ł, and the dashes – and —). A text with another character (an emoji, a Greek or Cyrillic
  letter) is left out.
- `$` is a line break, as in the game's own texts.
- The same format codes as the English (`%d` a number, `%s` a text), in the same order, or the text
  is left in English: the game fills them in.

A line or text the pack lacks stays English, so a pack can be translated a part at a time.

![A line of the Lab's made-up language in a scene of the game's, with its accents in the game's font](/lang/line.png)

## Trying it

The game's log (`logs/rqmod.log`) names each pack's problems (a file that is not JSON, a key that is
not 16 hexadecimal digits, a character the game cannot hold, a scene the game does not have), the
first 20 of a language, then what was put in place:

```
rq.lang: pt-BR read from 1 pack (my-pack) in 112 ms: 1556 files, 84798 lines, 8397 texts
rq.lang: pt-BR: アリス／１１５: 1 of 13 lines left in English
rq.lang: pt-BR applied in 21 ms (the walk 24 ms): 88128 lines, 14270 texts; 1467 lines left in English; ...
```

While the game runs, `rqmod-ctl lang reload` reads the packs again after you change a file, and
`rqmod-ctl lang status` gives the counts; `rq.lang.list` gives them to a mod. RQ Scene Editor checks a
pack without the game (`--check --lang`), and its **Play in the game** plays one scene with your
lines in the game in any language.

Several packs of one language are read in the mods' load order, a later one's text over an earlier
one's, so a pack of fixes can sit on top of another.

## A mod's own texts

A mod translates its own texts (its HUD, its pages, its questions) with `rq.lang.text`: each text
gets a name, and the mod asks for it where it shows it.

```lua
rq.on_frame(function()
  rq.hud.text(20, 20, rq.lang.text("found", "Found {n} items.", { n = #found }))
end)
```

The answer is the text in the language in use, else the default given, else the mod's
`lang/en.json`, else the name. `{n}` takes the value of `n`, <code v-pre>{{</code> and <code v-pre>}}</code> are braces. Each answer is
kept until the language changes, so asking on each frame costs a table look-up.

The mod's English goes in `lang/en.json`, the list a translator works from:

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/lang.schema.json",
  "format": 1,
  "texts": { "found": "Found {n} items.", "title": "Loot" }
}
```

A mod that translates itself adds `lang/<code>.json` of the same shape for each language,
`lang/pt-BR.json` for `pt-BR`. A language is picked only when a pack of its code is installed.

A language pack translates other mods in files that name the mod, anywhere in its folder
(`mods/loot-preview.json` is a good place):

```json
{
  "$schema": "https://rq-modding.github.io/rq-modding-docs/schemas/lang.schema.json",
  "format": 1,
  "mod": "loot-preview",
  "texts": { "found": "{n} itens encontrados.", "title": "Saque" },
  "scenes": {
    "scenes/intro.json": { "3e5c0a9b7d214f68": "Bem-vindo à loja!" }
  }
}
```

A file for a mod that is not installed is left out, so a pack can carry every mod it translates. A
mod's own `lang/<code>.json` wins over a pack's text for it.

`scenes` translates the mod's scene files, each by its path in the mod as `rq.scene.file` takes it.
Every text a scene file shows is one of its lines (a line, a speaker's name, a choice's rows and
comments, a place's name, the credits), keyed by its English as written in the file, before its
values: `rq.lang.key("You have {n} keys.")`.

Ask for a text when it is shown: at the top level of `init.lua` the language is not in place yet,
so the answer there is English. When the player picks another language, `rq.lang.on_change` runs:
the time to build again what the mod made ahead with its texts, such as a picture with words in it.

```lua
rq.lang.on_change(function()
  -- build again what holds the mod's words
end)
```

RQ MOD's own texts (Config's Other 2, its RQ MOD page, the title's links and their questions) are
the mod `rqmod`, their English in the game folder's `xsystem4/lang/en.json`. A pack translates them
as any mod's. Where RQ MOD copies one of the game's own words (the dialogs' Yes and No), the pack's
text for the game's word is used.

A line or text a mod changes with `rq.game.replace_text` keeps the mod's text in every language.
