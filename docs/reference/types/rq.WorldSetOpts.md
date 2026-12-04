# rq.WorldSetOpts

`since 2.79.0`

Options of `rq.world.set`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `reset` *(optional)* | `boolean` | true runs the game's own world transfer after the world is set, as Alice's "Go to World 2/3" does: the reset described under `rq.world`, with `rq.world.on_transfer` and `on_transfer_after` around it. Default false: only the number, as the game's "Return to World 1/2". |

## Used by

[`rq.world.set`](../api/rq.world.md#rqworldset)
