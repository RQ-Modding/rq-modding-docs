# rq.Credits

`since 2.79.0`

What `rq.scene.credits` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `sections` *(optional)* | [`rq.CreditsSection`](rq.CreditsSection.md) `[]` | The sections, in order, up to 500. A page holds up to four, centred on the screen, as the game's do; a section of more than 14 lines goes on over the next pages under its title. |
| `cast` *(optional)* | [`rq.CreditsCast`](rq.CreditsCast.md) `[]` | The characters, up to 500: the first beside the first page, the second beside the second, and so on; with more characters than pages, the rest have pages of their own. At least one section or one character. |
| `background` *(optional)* | `integer\|false` | The background, a CG number (the game's or one from `rq.image.add`) of 1024 by 768, or false for black. Default 10600, the game's roll's. |
| `music` *(optional)* | `integer\|string\|false` | The music, played once from its start: a game track, a sound file in the calling mod's folder (played as track 104), or false to leave the music as it is. Default 104, the game's roll's. |
| `logo` *(optional)* | `string` | The text that ends the roll, as the game's "ALICE SOFT": a second after the last page it comes in on the right side at the screen's middle height, in green at 40 px, and stays 10 s. Default: none, and the roll ends a second after its last page. |
| `speed` *(optional)* | `number` | How fast the roll goes, 0.25 to 10 times the game's. Default 1. |
| `skip` *(optional)* | `boolean` | false lets no click stop the roll. Default true: a left click asks the game's "Abridge staff roll?". |

## Used by

[`rq.scene.credits`](../api/rq.scene.md#rqscenecredits)
