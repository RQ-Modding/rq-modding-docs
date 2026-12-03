# rq.OwnGameStart

`since 2.79.0`

A mod's new game, from `rq.game.own`'s `start`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `party` *(optional)* | `(string\|integer)[]` | 1 to 5 characters in rank order, each a defined character's id or a game character's number: they are recruited and made the party, and the game's starting characters (1 Rance, 19 and 22) not listed leave the roster. Default: the game's party. |
| `gold` *(optional)* | `integer` | The money, 0 to 999,999,999. Default: the game's 200. |
| `items` *(optional)* | `(string\|integer)[]` | Items given into the vault, each an item's id or number; one each, so list an item twice for two. |
| `quest` *(optional)* | `string\|integer` | The first quest, opened and run in the place of the game's prologue (quest 25), as the game opens and runs that one: a quest's id from `rq.quests.define`, or a number. Its clear counts as the game's, and the hub and the first autosave follow its end, as they follow the prologue's. |
| `scene` *(optional)* | `string` | A scene file in the mod's folder (`rq.scene.file`'s path), played in the place of the prologue; then the hub, and the first autosave there. With neither `quest` nor `scene`, the hub at once, and the first autosave there. |

## Used by

[`rq.OwnGame`](rq.OwnGame.md)
