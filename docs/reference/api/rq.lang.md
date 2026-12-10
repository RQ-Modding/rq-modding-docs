# rq.lang

`since 2.90.0`

Language packs: the game's text in another language, picked in the game.

A language pack is a mod with a folder of JSON files, declared by `rq.lang.pack` in its
`init.lua`. The player picks the language in Config, Other 2, Language (English, the game's own,
and each language installed); on the first start after a pack is installed, while the game is in
English, the title asks once whether to play in it. The pick is kept with the save profile's
window settings, and the language is put in place at the start, before the game's code runs. A
pick changes the language at once: what the game shows next is in it, a text already on the screen
changes when the game draws it again.

A pack changes the lines of the game's scenes and the texts of its code that the code shows
(menus, items, skills, quests, characters), as `rq.game.replace_text` does: a text the code uses
as a name (a file's, a picture's, a key's) stays the game's, so saves and the game's files are
found as before. Words drawn into the game's pictures stay English. A line or text a mod changed
with `rq.game.replace_text` keeps the mod's text.

The files are found in the folder and every folder in it, up to 8 deep, each `.json` read:

* a scene's lines: `{ "format": 1, "scene": "アリス／１１５", "lines": { KEY: TEXT, ... } }`, where
  `scene` is the game's scene, as `rq.game.texts` gives a line's `where`;
* texts of the code: `{ "format": 1, "texts": { KEY: TEXT, ... } }`.

A key is the English text's `rq.lang.key`: 16 hexadecimal digits, so a pack holds none of the
game's English. A text is UTF-8 with the characters the game's text can hold (Shift JIS's, and
the accented letters RQ MOD adds, Latin-1 and Latin Extended-A, and the dashes – and —), `$` a
line break as in the game's own texts, and the same format codes (`%d`, `%s`) as the English, else
it is left in English. A line or text the pack lacks stays English. A file of at most 16 MB; a
problem in a file is logged (the first 20 of each language) and the rest of it is read. Several
packs of one code are read in the mods' load order, a later one's text over an earlier one's.
The docs' `lang.schema.json` describes a file, for an editor's completion.

The saves stay in the game's English: the texts the game holds are put back in English while
it writes a save and in the language again after it and after each load, so a save plays in any
language, or without the pack.

Costs: nothing when the game is in English. A language read and put in place at the start or at
a switch in about 0.15 s for a pack of the whole game (85,000 lines and 8,400 texts, 6.8 MB of
JSON), about 20 MB more memory; the game's code is read once at the first (20 to 30 ms).

```lua
--- init.lua of a language pack
rq.lang.pack({
  code = "pt-BR",
  name = "Português (Brasil)",
  folder = "lang",
  credits = "Translated by Ana and Rui.",
})
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.lang.pack`](#rqlangpack) | Declares a language pack of the mod: a folder of JSON files of the game's text in a language. |
| [`rq.lang.current`](#rqlangcurrent) | Returns the code of the language in use: `en` for the game's English. |
| [`rq.lang.list`](#rqlanglist) | Lists the languages: English first, then each language installed, in the mods' load order. |
| [`rq.lang.key`](#rqlangkey) | Returns a text's key in a language pack: the FNV-1a 64 hash of its bytes in the game's text. |
| [`rq.lang.set`](#rqlangset) | Puts the game in a language and keeps it as the player's pick, as Config's Language does. |

### rq.lang.pack

```lua
rq.lang.pack(spec)
```

`since 2.90.0`

Declares a language pack of the mod: a folder of JSON files of the game's text in a language.

Call it at the top level of `init.lua`, while the mods load. Its files are read only when the
language is picked, so a pack not in use costs nothing. See `rq.lang` for the files.

Raises an error after `init.lua`, for a key it does not know, a code that is not a language's,
`en`, a name of no or more than 40 characters, credits over 200, a folder outside the mod or
missing, the same folder twice, or past 64 packs.

```lua
rq.lang.pack({ code = "es", name = "Español", folder = "lang", credits = "Translated by Ana." })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `spec` | [`rq.LangPack`](../types/rq.LangPack.md) | The pack. |

See also: [`rq.lang.list`](rq.lang.md#rqlanglist)

### rq.lang.current

```lua
rq.lang.current() -> string
```

`since 2.90.0`

Returns the code of the language in use: `en` for the game's English.

```lua
if rq.lang.current() == "pt-BR" then rq.log("in Portuguese") end
```

| Returns | Type | Description |
| --- | --- | --- |
| `code` | `string` | The language's code. |

### rq.lang.list

```lua
rq.lang.list() -> rq.LangInfo[]
```

`since 2.90.0`

Lists the languages: English first, then each language installed, in the mods' load order.

The language in use has its counts: what it changed and what it left in English.

```lua
for _, l in ipairs(rq.lang.list()) do rq.log(l.code, l.name, l.mods or "") end
```

| Returns | Type | Description |
| --- | --- | --- |
| `languages` | [`rq.LangInfo`](../types/rq.LangInfo.md) `[]` | The languages. |

### rq.lang.key

```lua
rq.lang.key(text) -> string
```

`since 2.90.0`

Returns a text's key in a language pack: the FNV-1a 64 hash of its bytes in the game's text.

The key of a line or a text is its English's, as the game holds it (a `$` for a line break):
`rq.game.texts` gives each line's and text's whole text.

Raises an error for a value that is not a text, or a character the game's text cannot hold.

```lua
rq.log(rq.lang.key("Rance Quest"))  -- ddee87b03ca6a0f4
```

| Parameter | Type | Description |
| --- | --- | --- |
| `text` | `string` | The English text, in UTF-8. |

| Returns | Type | Description |
| --- | --- | --- |
| `key` | `string` | 16 hexadecimal digits. |

### rq.lang.set

```lua
rq.lang.set(code)
```

`since 2.90.0`

Puts the game in a language and keeps it as the player's pick, as Config's Language does.

Its packs are read and put in place at once; the game builds its characters' and items' texts
again with its own functions, as at a load, and the `rq.lang.on_change` callbacks run.

Raises an error for a value that is not a text, or a code no pack has.

```lua
rq.lang.set("en")  -- the game's English
```

| Parameter | Type | Description |
| --- | --- | --- |
| `code` | `string` | The language's code, `en` for English. |

See also: [`rq.lang.on_change`](rq.lang.md#rqlangon_change)

## Events

| Name | Summary |
| --- | --- |
| [`rq.lang.on_change`](#rqlangon_change) | Calls a function each time the language changes: picked in Config, by `rq.lang.set` or when `rqmod-ctl lang reload` reads its packs again. |

### rq.lang.on_change

```lua
rq.lang.on_change(fn) -> fun()
```

`since 2.90.0`

Calls a function each time the language changes: picked in Config, by `rq.lang.set` or when
`rqmod-ctl lang reload` reads its packs again.

It runs after the game's text is in the new language, so a mod can draw its own text again in
it. One that raises an error is logged, and the next still runs.

Raises an error for a value that is not a function.

```lua
rq.lang.on_change(function(ctx)
  rq.log("now in " .. ctx.code .. ", before in " .. ctx.from)
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.LangChange`](../types/rq.LangChange.md) `)` | The callback. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes the callback. |
