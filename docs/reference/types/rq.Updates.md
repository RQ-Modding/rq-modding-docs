# rq.Updates

`since 2.85.0`

What `rq.mod.updates` gives: what RQ Manager's list had that is newer for this game.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `checked` *(optional)* | `string` | When RQ Manager last read its list, in UTC (`"2026-12-05T21:16:02Z"`). |
| `catalog` *(optional)* | `string` | The day the list was made (`"2026-12-20"`). |
| `from_cache` | `boolean` | RQ Manager could not reach the site and wrote from the list it had saved. |
| `rqmod` *(optional)* | [`rq.UpdatesRqmod`](rq.UpdatesRqmod.md) | A newer RQ MOD; nil when the list has none newer than this one. |
| `mods` | [`rq.ModInfo`](rq.ModInfo.md) `[]` | The mods in the mods folder that have a newer version, in the order they were found; empty when none. |

## Used by

[`rq.mod.updates`](../api/rq.mod.md#rqmodupdates)
