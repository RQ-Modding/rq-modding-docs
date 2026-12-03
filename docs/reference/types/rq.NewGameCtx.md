# rq.NewGameCtx

`since 2.79.0`

What an `rq.game.on_new_game` callback gets.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `owner` *(optional)* | `string` | The mod that made the game its own (`rq.game.own`), or nil. |
| `quest` *(optional)* | `integer` | The quest about to run as the first: 25, the game's prologue, or the owner's `start.quest`; nil when the owner's start has none. |

## Used by

[`rq.game.on_new_game`](../api/rq.game.md#rqgameon_new_game)
