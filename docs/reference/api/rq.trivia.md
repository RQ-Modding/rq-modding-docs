# rq.trivia

`since 2.82.0`

Trivia's entries of a mod's own: pages the player unlocks and reads, beside the game's.

The game's Trivia (TRIVIA on the system bar) lists the entries the player has unlocked, 24 a page,
the unread first, marked NEW, then by their order. A click shows an entry's page on the left: its
picture (700 by 700, from the page's top left) with its text over it, and a lower part under the
picture's band. Its filters show the Important, Profiles or Information entries alone.
`rq.trivia.add` puts an entry of the mod's own there, at the numbers 94 to 1000 that the game's
arrays hold past its own 93.

An entry is locked until the mod unlocks it (`rq.trivia.unlock`, which can tell the player and ask
whether to read it now, as the game does), and read once its page has shown. Both are in the save,
as the game's are. Each save keeps the number it gave each entry, by the mod's id and the entry's
id, so an entry keeps its place and its state. When the mod that made an entry is not installed,
the entry is hidden at the save's load, and its state kept beside the save until the mod is back.

In the text, `$` is a line break, as in the game's entries. A new game of a mod's own
(`rq.game.own`) leaves the game's first two entries locked, which a new game unlocks.

```lua
rq.trivia.add({ id = "harbour", title = "The Harbour", kind = "information",
  text = "Ships from JAPAN dock here.$The fish market opens at dawn.",
  below = "Seen from the castle, the lights look like a second sky." })
-- In the quest's scene, as the game does:
rq.trivia.unlock("harbour", { show = true })
```

## Functions

| Name | Summary |
| --- | --- |
| [`rq.trivia.add`](#rqtriviaadd) | Makes an entry of the mod's own in the game's Trivia, or changes one it made. |
| [`rq.trivia.unlock`](#rqtriviaunlock) | Unlocks one of the mod's entries in the loaded game. |
| [`rq.trivia.lock`](#rqtrivialock) | Locks one of the mod's entries again in the loaded game, unread, as before it was unlocked. |
| [`rq.trivia.entries`](#rqtriviaentries) | Returns the mods' entries, in the order they were first made, with their numbers and state in the loaded game. |

### rq.trivia.add

```lua
rq.trivia.add(def)
```

`since 2.82.0`

Makes an entry of the mod's own in the game's Trivia, or changes one it made.

See `rq.trivia` for where it shows, its number and what the save keeps. It can be called at the
top level of `init.lua`; entries last while the game runs. A changed entry shows its new title,
picture and order at once. Up to 907 entries in all.

Raises an error for a field it does not know or of the wrong type, an id that is not 1 to 64
letters, digits, `_`, `-` or `.`, a title that is not 1 to 40 characters, a text or lower part
over 8000 bytes, a title, text or lower part holding the game's mark of the lower part
(`@@@@@@@@@`), a `cg` that is not a CG number above 0 or a picture file it can read, a `kind` it
does not know, a `sort` that is not a whole number from 0 to 9999, or a 908th entry. An error in a text function is logged once, and the page shows no text.

```lua
rq.trivia.add({ id = "mira", title = "Profile: Mira", kind = "profile", sort = 50,
  cg = "trivia/mira.png",
  text = function(ctx) return "Mira has sailed " .. (rq.store.get("voyages") or 0) .. " times." end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `def` | [`rq.TriviaEntry`](../types/rq.TriviaEntry.md) | The entry. |

See also: [`rq.trivia.unlock`](rq.trivia.md#rqtriviaunlock), [`rq.trivia.entries`](rq.trivia.md#rqtriviaentries)

### rq.trivia.unlock

```lua
rq.trivia.unlock(id, opts) -> boolean
```

`since 2.82.0`

Unlocks one of the mod's entries in the loaded game.

With `show`, it does what the game does when a scene teaches the player something: it says the
entry was added and asks whether to read it now, and on Yes shows its page, which reads it. That
needs what `rq.scene.play` needs: call it from a scene, a job or a callback the game runs (out of
a scene it plays one of its own for the question), and not from a hook inside one of the game's
own scenes, which a scene of RQ MOD's would end. It returns at once, asking nothing, when the
entry is unlocked already.

Raises an error for an id the mod has no entry for, an option it does not know, or before the
game has made its Trivia (at the top level of `init.lua`).

```lua
rq.quests.define({ id = "dock", name = "The Dock", run = function()
  rq.scene.play(dock_scene)
  rq.trivia.unlock("harbour", { show = true })
end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id. |
| `opts` *(optional)* | `{show?: boolean}` | `show`: tell the player and ask whether to read it now. |

| Returns | Type | Description |
| --- | --- | --- |
| `unlocked` | `boolean` | false when it was unlocked already. |

### rq.trivia.lock

```lua
rq.trivia.lock(id) -> boolean
```

`since 2.82.0`

Locks one of the mod's entries again in the loaded game, unread, as before it was unlocked.

Raises an error as `rq.trivia.unlock` does.

```lua
rq.trivia.lock("harbour")
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | `string` | The entry's id. |

| Returns | Type | Description |
| --- | --- | --- |
| `was` | `boolean` | true when it was unlocked. |

### rq.trivia.entries

```lua
rq.trivia.entries() -> rq.TriviaInfo[]
```

`since 2.82.0`

Returns the mods' entries, in the order they were first made, with their numbers and state in the
loaded game.

```lua
for _, e in ipairs(rq.trivia.entries()) do
  rq.log(("%s %s at %s: %s"):format(e.mod, e.id, tostring(e.no), e.unlocked and "open" or "locked"))
end
```

| Returns | Type | Description |
| --- | --- | --- |
| `entries` | [`rq.TriviaInfo`](../types/rq.TriviaInfo.md) `[]` | A copy of each. |
