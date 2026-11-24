# rq.Quest

A quest, from `rq.quests()`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `no` | `integer` | The quest number (its index in the game's `Ｑ` array). Since 2.70.0. |
| ~~`id`~~ | `integer` | The quest number, as `no`. **Deprecated since 2.70.0.** Use `no`: elsewhere a quest's `id` is the id of a quest a mod defined. It keeps working in every 2.x. |
| `name` | `string` | The name. |
| `description` | `string` | The quest's text. |
| `map` | `string` | Where it takes place (`発生場所`). |

## Used by

[`rq.quests`](../api/rq.quests.md)
