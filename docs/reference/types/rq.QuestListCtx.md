# rq.QuestListCtx

`since 2.81.0`

What a filter of `rq.quests.list_filter` or `rq.quests.show_list` gets for a quest.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `quest` | `integer` | The quest number. |
| `id` *(optional)* | `string` | The id of a quest a mod defined; nil for the game's quests. |
| `place` | `string` | The quest's place as a mod gave it (a place's id, or a text) in `rq.quests.define` or `rq.quests.edit`, else the game's text (`rq.QuestData.place`). |
| `kind` | `"all"\|"favourites"\|"open"\|"cleared"\|"main"\|"magnum"` | The list's tab: every quest, the favourites, those not cleared, those cleared, the main quests, those with a Magnum item not yet taken. |

## Used by

[`rq.QuestListOpts`](rq.QuestListOpts.md), [`rq.quests.list_filter`](../api/rq.quests.md#rqquestslist_filter)
