# rq.CreditsSection

`since 2.79.0`

A section of `rq.scene.credits`: a title and the names under it.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `title` | `string` | The title, in the game's large green letters with "≪title≫―――" behind them, as the game's roll writes a staff member's name. 1 to 200 bytes. |
| `names` *(optional)* | `string\|string[]` | The lines under the title, 48 px in: a text (a line break starts a new line) or a list of texts, up to 200 lines. 34 px high, 30 px when a line is longer than 25 of the game's bytes (a letter of Japanese counts two), and smaller still when one is wider than the screen leaves. The game's own roll starts each line with "・". |
| `page` *(optional)* | `boolean` | true starts a new page with this section. Default false: the section goes on the page before it while it fits. |

## Used by

[`rq.Credits`](rq.Credits.md)
