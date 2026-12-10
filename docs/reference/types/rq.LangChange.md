# rq.LangChange

`since 2.90.0`

What an `rq.lang.on_change` callback gets.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `code` | `string` | The language now in use. |
| `from` | `string` | The language before; the same as `code` when its packs were read again. |

## Used by

[`rq.lang.on_change`](../api/rq.lang.md#rqlangon_change)
