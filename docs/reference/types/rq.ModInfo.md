# rq.ModInfo

`since 2.85.0`

What `rq.mod.info` gives about a mod found in the mods folder, and each entry of
`rq.Updates.mods`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The `id` in its `mod.json`, or its folder's name when its `mod.json` could not be read. |
| `name` | `string` | Its `name`; its `id` when it has none. |
| `version` *(optional)* | `string` | Its `version`. |
| `author` *(optional)* | `string` | Its `author`. |
| `description` *(optional)* | `string` | Its `description`. |
| `loader` *(optional)* | `string` | The RQ MOD version its `mod.json` asks for (`loader`). |
| `loaded` | `boolean` | Its `init.lua` ran to its end. False while it loads, for a mod after yours during your `init.lua`, and for one that did not load. |
| `why` *(optional)* | `string` | Why it did not load, in a line: `"it needs RQ MOD 9.0.0"`, `"it needs the mod ui-lib"`, `"it conflicts with other-mod"`, `"another folder has its id"`, `"its mod.json could not be read"`, `"it has no init.lua"`, `"RQ MOD loads at most 256 mods"` (since 2.91.8), or its error's first line without the game's folder. Nil while it loads or once it loaded. |
| `latest` *(optional)* | `string` | Its newer version, when RQ Manager's list has one newer than `version`. |
| `latest_loader` *(optional)* | `string` | The RQ MOD version that newer version needs, with `latest`. |
| `published` *(optional)* | `string` | The day that newer version came out (`"2026-12-20"`), with `latest`. |
| `notes` *(optional)* | `string` | The address of that newer version's notes, with `latest`. |

## Used by

[`rq.Updates`](rq.Updates.md), [`rq.mod.info`](../api/rq.mod.md#rqmodinfo)
