# rq.SkillInfo

What `rq.skill.get` returns.

It also holds every field `rq.SkillPatch` lists.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `integer` | The skill number. |
| `name` | `string` | The name. |
| `kinou` | `integer` | The function code (`機能`). |
| `bairitsu` | `integer` | The multiplier (`倍率`). |
| `target` | `integer` | The target code (`対象`); names in `rq.ids.target`. |
| `koudou` | `integer` | The action kind (`行動種類`): 1 physical, 2 magic, 3 special, 4 support, 0 ability. |
| `kouka` | `integer` | The effect code (`効果`). |
| `desc1` | `string` | The raw description (`説明文１`); it may still hold `$`. |
| `type` | `integer` | The type (`タイプ`): 10 a skill with uses, 20 a yellow ability, 30 a white one (knowledge). |
| `action` | `integer` | As `koudou`, by the name `rq.skill.patch` takes. |
| `panel` | `integer` | The panel's color code (`パネル色`). |
| `kouka2` | `integer` | The second effect code (`効果２`). |
| `kouka3` | `integer` | The third (`効果３`). |
| `kouka4` | `integer` | The fourth (`効果４`). |
| `cap` | `integer` | The damage cap (`ダメージ上限`); 0 for none. |
| `flat` | `integer` | The flat damage added (`付与ダメージ`). |
| `element` | `integer` | The element (`属性`, `rq.ids.element`). |
| `basic` | `integer` | 1 for a basic attack (`基本技`). |
| `big` | `integer` | 1 for a big attack (`大技`). |
| `locked` | `integer` | 1 when the player cannot erase it (`削除不可`). |
| `no_first_turn` | `integer` | 1 when it cannot be used on the first turn (`初ターン使用禁止技`). |
| `once_per_battle` | `integer` | 1 when a character can use it once a battle (`同一戦闘一度のみ技`). |
| `needs_charge` | `integer` | 1 when it charges for a turn first (`要溜め`). |
| `weapon` | `integer` | The weapon it needs (`発動条件／武器`); 0 for any. |
| `efa` | `integer` | `ＥＦＡ`. |
| `efb` | `integer` | `ＥＦＢ`. |
| `missing` *(optional)* | `string` | The id of the mod the skill is from, when that mod is missing and RQ MOD stands in for the skill (see `rq.skill`); nil for every other. Since 2.92.0. |

## Used by

[`rq.skill.get`](../api/rq.skill.md#rqskillget)
