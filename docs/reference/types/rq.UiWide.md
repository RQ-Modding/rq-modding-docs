# rq.UiWide

`since 2.87.0`

What `rq.ui.wide` returns.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `shown` | `boolean` | The frame this update draws is the wide frame. |
| `left` | `number` | The left band's width in game units (game pixels at the view's scale): the band is from x `-left` to 0. 0 when not shown. |
| `right` | `number` | The right band's width in game units: from x 1024 to `1024 + right`. 0 when not shown. |
| `why` *(optional)* | `string` | Why it is not shown: "not asked", "HD mode is off" (the setting at Disabled), "3D Only", "HD mode failed", "a transition" or "the window is not wider than 4:3". nil when shown. |

## Used by

[`rq.ui.wide`](../api/rq.ui.md#rquiwide)
