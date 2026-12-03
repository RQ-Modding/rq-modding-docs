# rq.OwnGame

`since 2.79.0`

What `rq.game.own` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `start` *(optional)* | [`rq.OwnGameStart`](rq.OwnGameStart.md) | The new game. Default: the game's party and gold, and the hub at once. |
| `keep` *(optional)* | `integer[]` | The game's quests (1 to 301) the game may still open, as its story does. Default: none. |
| `castle` *(optional)* | `boolean` | true opens Rance Castle from the new game on, with the rooms the game makes for a new game and the mods' `rq.castle.room`s; false (the default) leaves it shut, as the game's story opens it. |

## Used by

[`rq.game.own`](../api/rq.game.md#rqgameown)
