# rq.SkillUseCtx

`since 2.71.0`

What a skill's `on_use` gets (`rq.skill.define`): the skill's user and one target, and what the
skill does to them.

It runs once for each target the skill reaches, after the game's own steps for the skill: its log
line, its effect (`ef`), and what the game's code for its `kinou` does when `kinou` is not 0. With
`kinou` 0 (the default) the skill does only what `on_use` does. It does not run on the turn a
skill that needs a charge charges, nor in the game's forecast.

The HP `ctx:damage` takes and `ctx:heal` gives change at once; the numbers show on the target as
the game shows a hit's and a heal's, after the skill's effect. When the action ends, the game
checks for the end of the fight, as after an attack: a lethal `damage` on the last enemy wins it.
An error in `on_use` is logged, and the fight goes on.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `user` | `integer` | The user's roster slot. |
| `target` | `integer` | The target's roster slot; 0 for a skill without one. |
| `skill` | `integer` | The skill number. |
| `kind` | `"special"\|"support"` | The skill's kind. |
| `unit` | `integer` | The user's battle number: 1 to 5 allies, 11 to 15 enemies. |
| `target_unit` | `integer` | The target's battle number; 0 for none. |
| `side` | `"ally"\|"enemy"\|"summon"` | The user's side. |

## Functions

| Name | Summary |
| --- | --- |
| [`rq.SkillUseCtx:damage`](#rqskillusectxdamage) | Takes HP from the target, or from another character in the fight, shown as the game's damage number. |
| [`rq.SkillUseCtx:heal`](#rqskillusectxheal) | Gives HP to the target, or to another character in the fight, shown as the game's heal. |
| [`rq.SkillUseCtx:log`](#rqskillusectxlog) | Adds text to the battle log line of this action. |

### rq.SkillUseCtx:damage

```lua
rq.SkillUseCtx:damage(n, opts) -> integer
```

`since 2.71.0`

Takes HP from the target, or from another character in the fight, shown as the game's damage
number.

The HP may reach 0 unless `opts.lethal` is false (then it stops at 1). At 0 the character goes
down as from the user's hit: the game's own death handling (`死亡計算`) runs with the user as the
killer, so Kalar's curse, Hanny Zippo (back at full HP once a fight, its number shown) and Rich
Enemy (438) work, and `rq.battle.on_down` runs. Persevere meets a lethal damage as a hit does
(skill 481 always leaves 1 HP, skill 247 half the time, once a fight), unless `opts.persevere` is
false. A downed character takes nothing, and a familiar shows no number and never goes down: its
damage stops at 1 HP.

The battle log gets the game's line, " X took N damage.", with " (incapacitated)", " (Hanny
Zippo)" and " (Persevere activated)" as the game adds them, unless `opts.log` is false.

Raises an error for a number that is not whole or is below 0, an option of the wrong type, no
target (a skill without one, and no `opts.target`), or a character not in the fight.

```lua
rq.skill.define({ id = "mymod:drain", kind = "special", name = "Drain", target = 2, ef = "mymod_drain",
  desc = "Takes 10% of the target's HP.$The user gets it.",
  on_use = function(ctx)
    local got = ctx:damage(math.floor(rq.chara.get(ctx.target).hp_max / 10))
    ctx:heal(got, { target = ctx.user })
  end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `n` | `integer` | The HP to take, 0 or more. |
| `opts` *(optional)* | `{target?: integer, lethal?: boolean, persevere?: boolean, log?: boolean}` | `target`: a roster slot in the fight, default the skill's target. `lethal`: may bring the HP to 0, default true. `persevere`: Persevere may save from a lethal damage, default true. `log`: the game's log line, default true. |

| Returns | Type | Description |
| --- | --- | --- |
| `taken` | `integer` | The HP taken. |

### rq.SkillUseCtx:heal

```lua
rq.SkillUseCtx:heal(n, opts) -> integer
```

`since 2.71.0`

Gives HP to the target, or to another character in the fight, shown as the game's heal.

The HP stops at the most HP. A downed character gets nothing. A support skill's heal on its own
target shows as the game's heals do; any other shows as a regeneration's number. The battle log
gets the game's line, " X recovered N HP.", unless `opts.log` is false.

Raises an error as `ctx:damage` does.

```lua
rq.skill.define({ id = "mymod:mend", kind = "support", name = "Mend", target = 11,
  on_use = function(ctx) ctx:heal(300) end })
```

| Parameter | Type | Description |
| --- | --- | --- |
| `n` | `integer` | The HP to give, 0 or more. |
| `opts` *(optional)* | `{target?: integer, log?: boolean}` | `target`: a roster slot in the fight, default the skill's target. `log`: the game's log line, default true. |

| Returns | Type | Description |
| --- | --- | --- |
| `healed` | `integer` | The HP given, after the cap. |

### rq.SkillUseCtx:log

```lua
rq.SkillUseCtx:log(text)
```

`since 2.71.0`

Adds text to the battle log line of this action.

Write a whole sentence, starting with a space as the game's lines do.

Raises an error for a value that is not a string.

| Parameter | Type | Description |
| --- | --- | --- |
| `text` | `string` | The text to add. |

See also: [`rq.battle.on_log`](../api/rq.battle.md#rqbattleon_log)

## Used by

[`rq.SkillSpec`](rq.SkillSpec.md)
