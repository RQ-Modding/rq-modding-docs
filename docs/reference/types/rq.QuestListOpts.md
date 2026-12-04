# rq.QuestListOpts

`since 2.81.0`

Options of `rq.quests.show_list`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `place` *(optional)* | `string` | Only the quests whose place is this: a place's id, or a text as `rq.QuestListCtx.place` gives it. |
| `filter` *(optional)* | `fun(ctx:` [`rq.QuestListCtx`](rq.QuestListCtx.md) `): boolean\|nil` | Only the quests it does not answer false for. |

## Used by

[`rq.quests.show_list`](../api/rq.quests.md#rqquestsshow_list)
