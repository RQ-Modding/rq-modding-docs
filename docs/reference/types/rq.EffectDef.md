# rq.EffectDef

What `rq.battle.effect` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The effect's id, 1 to 64 bytes, such as "mymod:sparks": what `rq.battle.play_effect` plays. |
| `file` | `string` | An effect file of the mod's own: a JSON file inside the mod's folder, such as "effects/sparks.json", at most 256 KB, as the docs' `effect.schema.json` describes it. The pictures (PNG) and models (glTF 2.0) it names lie beside it, their paths from its folder. |

## Used by

[`rq.battle.effect`](../api/rq.battle.md#rqbattleeffect)
