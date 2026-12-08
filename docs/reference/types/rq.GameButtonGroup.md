# rq.GameButtonGroup

A group, from `rq.gamebutton.groups`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` | `string` | "system-menu", "skill-window", "status", "map" or "town". |
| `open` | `boolean` | The group is on the screen now. "map": the map panel exists (a quest's map, also while it hides for a dialog or a fight). "town": the hub exists (also under the SYSTEM menu or a dialog). |
| `castle` *(optional)* | `boolean` | "town": Rance Castle was open to the player when the hub was made, so its column is the game's; false: the first shown entry is the column. Since 2.81.0. |
| `row` *(optional)* | `boolean` | "system-menu": the loader's row is in it (some entry exists). |
| `entries` | [`rq.GameButtonInfo`](rq.GameButtonInfo.md) `[]` | The entries, in the order they were added. |
| `list` *(optional)* | [`rq.GameButtonList`](rq.GameButtonList.md) | "status": the MODS button and its list. Since 2.59.0. |
| `hidden` *(optional)* | `boolean` | "map": a mod hides the tabs (`rq.gamebutton.hide`): made, but not drawn. Since 2.88.0. |

## Used by

[`rq.gamebutton.groups`](../api/rq.gamebutton.md#rqgamebuttongroups)
