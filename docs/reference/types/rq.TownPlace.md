# rq.TownPlace

`since 2.81.0`

One place of a town: a tab on the town's top.

Give one of `go`, `shop`, `page` and `on_click`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `label` | `string` | The tab's text, 1 to 40 characters, with no line break. It is fitted into the tab as the game fits its own: smaller, then closer. |
| `id` *(optional)* | `string` | The place's id in its town, 1 to 32 letters, digits, `-` or `_`. Default: its place in the list ("1", "2", ...). Agents see its tab as `tab-<town id>-<id>`, made as the kit makes its ids (lower case, `-` for any other character, 28 characters at most). |
| `tip` *(optional)* | `string` | The tab's tip, under the mouse. |
| `go` *(optional)* | `"party"\|"quests"\|"frostbuy"\|"castle"\|"vault"\|"trivia"` | One of the game's screens: the Party screen, the quest list, Frostbuy and Rance Castle are left for and come back to the town, the Vault and Trivia open over it as from the system bar. `"castle"` is greyed until Rance Castle opens, `"trivia"` until the game has some. |
| `place` *(optional)* | `string` | With `go = "quests"`: the list shows only the quests at that place, a place's id (`rq.world.place`) or a quest's place text, as `rq.quests.show_list` shows it. |
| `shop` *(optional)* | [`rq.ShopSpec`](rq.ShopSpec.md) | A shop of the mod's own, opened under the tabs as `rq.uikit.shop` draws it, its tab current while it shows. Its `count`s go down in this table as they do in `rq.uikit.shop`. |
| `page` *(optional)* | `fun()` | A page of the mod's own, opened under the tabs: `rq.uikit.page`'s, titled with `title` or the label, and `page` drawing inside it at each update as a page's function does. Its tab is current while it shows; it closes by its close button, the right button or Esc. |
| `title` *(optional)* | `string` | With `page`: the page's title, 1 to 40 characters. Default: the label. |
| `on_click` *(optional)* | `fun(town: string, place: string)` | Runs when the tab is clicked, with the town's id and the place's id, in a job (`rq.spawn`), so it may wait, ask with `rq.ui.confirm`, open `rq.uikit.travel_map` or call `rq.town.go`. |
| `shown` *(optional)* | `boolean\|fun(): boolean` | Whether the tab shows. A function is asked every 200 ms while the town shows. Default true. |
| `enabled` *(optional)* | `boolean\|fun(): boolean` | Whether the tab can be picked; greyed otherwise. A function is asked every 200 ms while the town shows. Default true. |

## Used by

[`rq.TownDef`](rq.TownDef.md)
