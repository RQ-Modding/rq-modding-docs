# rq.game

`since 2.33.0` `changed 2.79.0`

The player's money and charisma, as the system bar shows them, the game's mode, and a game of a
mod's own (`own`, `owner`, `on_new_game`).

Every call that changes a value redraws the system bar. Not at the top level of a mod, where the
game is not running yet; `own` is the one call made only there.

```lua
--- Money and charisma for every level a character gains
rq.chara.on_level_up(function(ctx)
  rq.game.add_gold(ctx.level * 100)
  rq.game.add_charisma(5)
end)
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.game.gold`](#rqgamegold) | Returns the player's money. |
| [`rq.game.set_gold`](#rqgameset_gold) | Sets the player's money. |
| [`rq.game.add_gold`](#rqgameadd_gold) | Adds to the player's money, or takes from it. |
| [`rq.game.charisma`](#rqgamecharisma) | Returns the charisma rank and its points, as the system bar shows them. |
| [`rq.game.add_charisma`](#rqgameadd_charisma) | Adds charisma points, or takes them away. |
| [`rq.game.set_charisma`](#rqgameset_charisma) | Sets the charisma rank, and its points when given. |
| [`rq.game.mode`](#rqgamemode) | Returns the game's mode: Classic or TADA. |
| [`rq.game.set_mode`](#rqgameset_mode) | Sets the game's mode, as the choice at the support menu does. It stays in the save. |
| [`rq.game.own`](#rqgameown) | Makes the game the mod's own: its new game in the place of the game's prologue, and none of the game's own quests opened by its story. |
| [`rq.game.owner`](#rqgameowner) | Returns the mod that made the game its own (`rq.game.own`). |
| [`rq.game.texts`](#rqgametexts) | Lists the game's texts that hold a text: the lines of its scenes and the texts of its code. |
| [`rq.game.replace_text`](#rqgamereplace_text) | Replaces a text in what the game shows: every line of its scenes, and every text of its code that the code shows, that holds `from`. |

### rq.game.gold

```lua
rq.game.gold() -> integer
```

`since 2.33.0`

Returns the player's money.

| Returns | Type | Description |
| --- | --- | --- |
| `gold` | `integer` | 0 to 999,999,999. |

### rq.game.set_gold

```lua
rq.game.set_gold(n) -> integer
```

`since 2.33.0`

Sets the player's money.

The game keeps it between 0 and 999,999,999; a value outside is cut to that range.

| Parameter | Type | Description |
| --- | --- | --- |
| `n` | `integer` | The money, a whole number. |

| Returns | Type | Description |
| --- | --- | --- |
| `gold` | `integer` | The money now. |

### rq.game.add_gold

```lua
rq.game.add_gold(n) -> integer
```

`since 2.33.0`

Adds to the player's money, or takes from it.

The result stays between 0 and 999,999,999, as the game's own shop keeps it.

```lua
if rq.game.gold() >= 500 then rq.game.add_gold(-500) end
```

| Parameter | Type | Description |
| --- | --- | --- |
| `n` | `integer` | The amount; negative takes away. |

| Returns | Type | Description |
| --- | --- | --- |
| `gold` | `integer` | The money now. |

### rq.game.charisma

```lua
rq.game.charisma() -> integer, integer, integer
```

`since 2.33.0`

Returns the charisma rank and its points, as the system bar shows them.

The game calls it fame (`名声`). The points fill toward `max`; at `max` the rank goes up after the
next quest's result.

| Returns | Type | Description |
| --- | --- | --- |
| `rank` | `integer` | The rank. |
| `points` | `integer` | The points in this rank. |
| `max` | `integer` | The points the rank needs to go up. |

### rq.game.add_charisma

```lua
rq.game.add_charisma(n) -> integer, integer, integer
```

`since 2.33.0`

Adds charisma points, or takes them away.

Points added go up one rank at most, as the result screen does: when they fill the bar, the rank
rises once and the rest is kept for the next one. Points taken never go below 0 and never lower
the rank.

```lua
local rank = rq.game.add_charisma(100)
rq.log("rank now " .. rank)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `n` | `integer` | The points; negative takes away. |

| Returns | Type | Description |
| --- | --- | --- |
| `rank` | `integer` | The rank now. |
| `points` | `integer` | The points now. |
| `max` | `integer` | The points the rank now needs. |

### rq.game.set_charisma

```lua
rq.game.set_charisma(rank, points) -> integer, integer, integer
```

`since 2.33.0`

Sets the charisma rank, and its points when given.

The points the rank needs (`max`) follow from the rank, as the game sets them at a world transfer.

| Parameter | Type | Description |
| --- | --- | --- |
| `rank` | `integer` | The rank, 0 or more. |
| `points` *(optional)* | `integer` | The points, 0 or more. Default: keep them. |

| Returns | Type | Description |
| --- | --- | --- |
| `rank` | `integer` | The rank now. |
| `points` | `integer` | The points now. |
| `max` | `integer` | The points the rank now needs. |

### rq.game.mode

```lua
rq.game.mode() -> "classic"|"tada"|nil
```

`since 2.36.0`

Returns the game's mode: Classic or TADA.

TADA mode is the choice at the support menu (`◆２倍モード`). It doubles a fight's EXP and gold
and a familiar's growth; Custom TADA Mode changes those numbers.

There is no easy mode to report. Its flags (`◆ｅａｓｙモード`) are a leftover of the first Rance
Quest: Magnum never sets them, and the quest menu clears them each time it opens.

```lua
if rq.game.mode() == "tada" then rq.log("TADA mode") end
```

| Returns | Type | Description |
| --- | --- | --- |
| `mode` | `"classic"\|"tada"\|nil` | nil before a save is loaded. |

### rq.game.set_mode

```lua
rq.game.set_mode(mode)
```

`since 2.36.0`

Sets the game's mode, as the choice at the support menu does. It stays in the save.

Raises an error for another text, or before a save is loaded.

```lua
rq.game.set_mode("classic")
```

| Parameter | Type | Description |
| --- | --- | --- |
| `mode` | `"classic"\|"tada"` | The mode. |

### rq.game.own

```lua
rq.game.own(spec)
```

`since 2.79.0`

Makes the game the mod's own: its new game in the place of the game's prologue, and none of the
game's own quests opened by its story.

A new game is the title's START with no autosave. There the game's prologue would run quest 25,
the Epiphany Cave; with this switch the mod's `start` runs instead: its party, gold and items, the
castle, then `rq.game.on_new_game`'s callbacks, then its first quest, or its scene and the hub, or
the hub. A save the player loads is played as it is.

The game opens its quests 1 to 301 by its story: each quest's clear, each visit to the quest list
and each load write them. With the switch, none of them opens but those `keep` names; a quest a
save has already opened stays open. A mod's own quests (`rq.quests.define`) are the mod's, and
`rq.quests.set_state` and `unlock` still open any quest, a game one too.

One mod at a time makes the game its own. Call it at the top level of `init.lua`, so the game's
first start already runs under it; calling it again from the same mod replaces the switch. It
costs nothing to a game without it: the hooks are placed by this call.

Raises an error for a call outside the top level of a mod's `init.lua`, a second mod's call
(naming both), an unknown key, a `start` with both `quest` and `scene`, a party of none or more
than five or with a character twice, a value of the wrong kind, a `keep` number outside 1 to
301, or a `name` `rq.ui.set_window_name` refuses. What the start names is looked up at the new game: a character, an item or a quest no mod
defines, or a scene file RQ MOD refuses, is left out with a line in `rqmod.log`.

```lua
--- init.lua
rq.chara.define({ id = "edo:hana", name = "Hana", class = 1 })
rq.quests.define({ id = "edo:arrival", name = "Arrival", run = function()
  return rq.scene.play(rq.scene.file("scenes/arrival.json"))
end })
rq.game.own({
  name = "Edo Quest",
  start = { party = { "edo:hana" }, gold = 500, quest = "edo:arrival" },
})
```

| Parameter | Type | Description |
| --- | --- | --- |
| `spec` | [`rq.OwnGame`](../types/rq.OwnGame.md) | The switch. |

See also: [`rq.game.on_new_game`](rq.game.md#rqgameon_new_game)

### rq.game.owner

```lua
rq.game.owner() -> string|nil
```

`since 2.79.0`

Returns the mod that made the game its own (`rq.game.own`).

| Returns | Type | Description |
| --- | --- | --- |
| `mod` | `string\|nil` | The mod's id, or nil when no mod did. |

### rq.game.texts

```lua
rq.game.texts(find) -> rq.GameText[]
```

`since 2.79.0`

Lists the game's texts that hold a text: the lines of its scenes and the texts of its code.

What `rq.game.replace_text` would change, before changing it: each row says whether it is shown
and, when not, why. The first call of this or `replace_text` reads the game's code once (about
20 to 60 ms); later calls only search.

Raises an error for a value that is not a text, an empty text, or a character the game's text
cannot hold: its characters are Shift JIS's (English, Japanese and the usual signs) and, since
2.90.0, the accented letters RQ MOD adds (Latin-1 and Latin Extended-A, such as á, ç, ñ, ü, ł,
and the dashes – and —).

```lua
for _, t in ipairs(rq.game.texts("Rance Quest")) do
  rq.log(t.kind, t.shown, t.where, t.text, t.why or "")
end
```

| Parameter | Type | Description |
| --- | --- | --- |
| `find` | `string` | The text to find, in UTF-8; letters' case counts. |

| Returns | Type | Description |
| --- | --- | --- |
| `texts` | [`rq.GameText`](../types/rq.GameText.md) `[]` | The lines first, then the code's texts, in the game's order. |

See also: [`rq.game.replace_text`](rq.game.md#rqgamereplace_text)

### rq.game.replace_text

```lua
rq.game.replace_text(from, to) -> integer
```

`since 2.79.0`

Replaces a text in what the game shows: every line of its scenes, and every text of its code that
the code shows, that holds `from`.

For a game of a mod's own, the game's name in its lines ("Last time on Rance Quest Magnum:").
A text of the code is changed only where RQ MOD sees the code show it and never use it as a name:
a file's, a picture's, a save's or a key's name stays the game's, so the saves and the game's
files are found as before. Where the code compares a text with another, both change or neither.
A text the game builds from parts changes only where `from` lies whole in one of them; the
game's pictures (a CG with words on it) are not texts. `rq.game.texts` lists what would change.

It changes the game's code while the game runs, never its files: what the game shows next takes
it, a text on the screen stays until the game draws it again, and it lasts until the game
closes, so call it from `init.lua`. Calls add up, each over the texts as the last left them. The
first call reads the game's code once (about 20 to 60 ms); each call then takes a few
milliseconds, logged with its counts.

Raises an error for a value that is not a text, an empty `from`, or a character the game's text
cannot hold (its characters are Shift JIS's and, since 2.90.0, the accented letters RQ MOD adds:
Latin-1 and Latin Extended-A, and the dashes – and —).

```lua
rq.game.replace_text("Rance Quest Magnum", "Edo Quest")
rq.game.replace_text("Rance Quest", "Edo Quest")
```

| Parameter | Type | Description |
| --- | --- | --- |
| `from` | `string` | The text to replace, in UTF-8; letters' case counts. |
| `to` | `string` | What to put in its place; may be empty. |

| Returns | Type | Description |
| --- | --- | --- |
| `count` | `integer` | How many lines and texts changed. |

See also: [`rq.game.texts`](rq.game.md#rqgametexts)

## Events

| Name | Summary |
| --- | --- |
| [`rq.game.on_new_game`](#rqgameon_new_game) | Runs a function when the player starts a new game. |

### rq.game.on_new_game

```lua
rq.game.on_new_game(fn) -> fun()
```

`since 2.79.0`

Runs a function when the player starts a new game.

A new game is the title's START with no autosave. The callback runs once, after the game made the
new game's state (its party, quests and gold) and before its first quest, the prologue; under
`rq.game.own`, after the owner's party, gold and items. A game loaded from a save is not a new
game. Callbacks run in the order they were added; one that raises an error is logged, and the next
still runs.

Raises an error for a value that is not a function.

```lua
rq.game.on_new_game(function(ctx)
  rq.item.give("mymod:starter-ring")
end)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fn` | `fun(ctx:` [`rq.NewGameCtx`](../types/rq.NewGameCtx.md) `)` | The callback. |

| Returns | Type | Description |
| --- | --- | --- |
| `remove` | `fun()` | Removes the callback. |

See also: [`rq.game.own`](rq.game.md#rqgameown)
