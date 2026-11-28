# rq.MapObject

An object on the current map, from `rq.dungeon.objects()`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `x` | `integer` | The cell, east, as in `rq.dungeon.grid`. |
| `z` | `integer` | The cell, north. |
| `kind` | `"chest"\|"red-chest"\|"warp"\|"achievement"\|"trap"\|"event"\|"spring"\|"escape"\|"enemy"\|"gold"\|"exp"\|"custom"\|"stairs"\|"other"` | What it is. `"stairs"` since 2.74.0. |
| `code` | `integer` | The game's object code (`maptt`). |
| `number` | `integer` | The game's number on it (`maptz`): a chest's fixed item (with `rq.loot.install` in place, as Loot Preview puts it, 10000 + the item instance rolled for the chest when it was placed), a map event's number, a warp's direction. |
| `rank` *(optional)* | `integer` | The game's third number (`maptv`): a chest's rank. nil on a `custom` object. |
| `id` *(optional)* | `string` | A `custom` object's id; nil when no loaded mod placed it or registered its id. |
| `look` *(optional)* | `string` | A `custom` object's or stairs' look: a game look's name or a mod's look's id; "event" for a mod's look whose mod is not loaded, which is drawn so. |
| `keep` *(optional)* | `boolean` | A `custom` object comes back after each step. |
| `to` *(optional)* | [`rq.QuestStairsTo`](rq.QuestStairsTo.md) | Stairs' way, for kind `"stairs"` (a quest map's `rq.QuestObject`): the area (on a map of floors, `floor` too when the stairs lead to another floor) and where the party arrives there. A copy. Since 2.74.0. |

## Used by

[`rq.dungeon.objects`](../api/rq.dungeon.md#rqdungeonobjects)
