# rq.SkillSpec

A new skill for `rq.skill.define`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `integer\|string` | A number 1 to 1000, or a text id. |
| `kind` | `"physical"\|"magic"\|"special"\|"support"\|"ability"\|"knowledge"` | The game's kind, written as the game registers its own skills of that kind (all six since 2.71.0; before, "physical" and "knowledge"). "physical": an attack (type 10, action 1, panel 100; target 1, bairitsu 100, basic 1 when left out). "magic": a spell (10, 2, 100; target 2, bairitsu 100). "special": a special action (10, 3, 100; target 2). "support": a support action (10, 4, 101; target 11). "ability": a passive of the ability kind (20, 0, 102). "knowledge": a passive (30, 0, 105). The three numbers are `rq.skill.get`'s `type`, `action` and `panel`. |
| `name` *(optional)* | `string` | The name. |
| `flavor` *(optional)* | `string` | The battle-log verb (`Ｓ表示文`). |
| `desc` *(optional)* | `string` | The hover text; `$` is a line break. |
| `target` *(optional)* | `integer` | 1 melee (front row), 2 ranged, 3 all enemies, 4 needs two or more front-row enemies, 10 the user, 11 an ally, 12 all allies, 20 a random target (`rq.ids.target`). Default: the kind's, as `kind` says. |
| `bairitsu` *(optional)* | `integer` | The multiplier (`倍率`). |
| `flat` *(optional)* | `integer` | Added damage (`付与ダメージ`). |
| `kinou` *(optional)* | `integer` | The function code (`機能`). |
| `kouka` *(optional)* | `integer` | The effect code (`効果`). |
| `kouka2` *(optional)* | `integer` | The second effect code. |
| `kouka3` *(optional)* | `integer` | The third effect code. |
| `kouka4` *(optional)* | `integer` | The fourth effect code. |
| `cap` *(optional)* | `integer` | The damage cap (`ダメージ上限`); 0 for none. |
| `basic` *(optional)* | `integer` | The basic-skill flag (`基本技`). |
| `weapon` *(optional)* | `integer` | The weapon it needs (`発動条件／武器`). |
| `ef` *(optional)* | `string` | The game's effect text (`ＳＥＦ`): the name of the Flash file a fight plays for the skill, `Data/Flash/Battle/<ef>.swf`. A mod's own effect is a file it adds under that name with `rq.image.add_flash`. |
| `element` *(optional)* | `integer` | The element (`属性`, `rq.ids.element`); a magic skill's damage takes it as the game's spells do. Since 2.71.0. |
| `big` *(optional)* | `integer\|boolean` | `大技`: a big move. Since 2.71.0. |
| `locked` *(optional)* | `integer\|boolean` | `削除不可`: cannot be erased. Since 2.71.0. |
| `no_first_turn` *(optional)* | `integer\|boolean` | `初ターン使用禁止技`: not on the first turn. Since 2.71.0. |
| `once_per_battle` *(optional)* | `integer\|boolean` | `同一戦闘一度のみ技`: once per fight. Since 2.71.0. |
| `needs_charge` *(optional)* | `integer\|boolean` | `要溜め`: needs a turn of charge. Since 2.71.0. |
| `efa` *(optional)* | `integer` | `ＥＦＡ`. Since 2.71.0. |
| `efb` *(optional)* | `integer` | `ＥＦＢ`. Since 2.71.0. |
| `on_use` *(optional)* | `fun(ctx:` [`rq.SkillUseCtx`](rq.SkillUseCtx.md) `)` | A special or support skill's own effect, run in a fight once for each target, after the game's own steps for the skill (see `rq.SkillUseCtx`). Since 2.71.0. |

## Used by

[`rq.skill.define`](../api/rq.skill.md#rqskilldefine)
