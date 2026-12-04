# rq.CharaLines

`since 2.80.0`

A character's lines by kind, for `rq.chara.lines`, `rq.CharaDef.lines` and `rq.CharaEdit.lines`.

Each kind is a text or a list of 1 to 20 texts: a pool the game draws one line from each time it
asks for that kind, as it draws from its own characters' pools. In a line `$` or a line break
starts a new line of the balloon, and a line that starts with `(` is shown as a thought, as the
game's are.

The places 1 to 5 of the list are the five fight lines as `rq.chara.define` has always taken them,
one text each: written when a defined character is made, and each a pool of one line for
`rq.chara.lines` and `rq.chara.edit`. A place and its kind are not given together.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `[integer]` | `string` | The five fight lines by place, 1 to 5: `own_turn`, `other_turn`, `attack`, `special`, `support`. |
| `own_turn` *(optional)* | `string\|string[]` | Said on the character's own turn in a fight, while the player picks its skill. |
| `other_turn` *(optional)* | `string\|string[]` | Said in a fight while another acts. |
| `attack` *(optional)* | `string\|string[]` | Said with a basic attack. |
| `special` *(optional)* | `string\|string[]` | Said with a special attack. |
| `support` *(optional)* | `string\|string[]` | Said with support: a heal, a buff. |
| `win` *(optional)* | `string\|string[]` | Said after a won fight, over its last screen, by a party member the game picks. |
| `draw` *(optional)* | `string\|string[]` | Said after a fight that ended with no win, the game's draw, as `win`. |
| `map` *(optional)* | `string\|string[]` | Said on a quest's map now and then (every 3 seconds or more) by a party member the game picks. |
| `map_tense` *(optional)* | `string\|string[]` | Said on a quest's map in the place of `map` while the quest is tense (the game's `FA[267]` is 1; the game sets it in some of its story's quests, and clears it when a quest starts). |
| `poison` *(optional)* | `string\|string[]` | Said in a fight in the place of the turn lines (`own_turn`, `other_turn`) while the character is poisoned. The game gives one only to Rance. |
| `low_hp` *(optional)* | `string\|string[]` | Said in a fight in the place of the turn lines while the character has less than a third of its most HP, over `poison`. The game gives one only to Sachiko. |

## Used by

[`rq.CharaDef`](rq.CharaDef.md), [`rq.CharaEdit`](rq.CharaEdit.md), [`rq.chara.lines`](../api/rq.chara.md#rqcharalines)
