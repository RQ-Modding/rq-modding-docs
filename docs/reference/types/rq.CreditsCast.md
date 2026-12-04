# rq.CreditsCast

`since 2.79.0`

A character beside a page of `rq.scene.credits`, as the game's roll shows the party.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `face` *(optional)* | `integer` | The face's CG number, a game face's or one from `rq.image.add`, in the game's frame (CG 50006). |
| `name` *(optional)* | `string` | The name on the plate under the face (CG 50007). Up to 200 bytes. |
| `text` *(optional)* | `string` | The text under the plate, fading in once the page has stopped, laid out as the game's box lays out a character's: its font 256 at 32 px in a box of 478 by 305, a line broken after the last word that fits with its letters spaced to fill it, the font made smaller, down to 12 px, while there are more lines than the box holds, and the lines centred in the box. A line break starts a new line, and an empty line counts. Up to 2000 bytes. |

## Used by

[`rq.Credits`](rq.Credits.md)
