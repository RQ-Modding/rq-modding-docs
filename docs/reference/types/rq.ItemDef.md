# rq.ItemDef

An item template for `rq.item.define`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `id` | `string` | The text id, such as "mymod:binoculars". It becomes a stable number from 1000 up: `no`, else the id's hash. |
| `no` *(optional)* | `integer` | The item number, 1000 to 9999, picked by the mod. Default: 1000 + an FNV-1a hash of `id` modulo 9000. Since 2.71.0. |
| `name` | `string` | The name. |
| `type` *(optional)* | `"weapon"\|"armor"\|"item"\|"special"\|"quest"\|"none"` | The slot: weapon (1), armor (11), item (17), special (21), quest (22), none (23, cannot be equipped). Default "item". |
| `subtype` *(optional)* | `integer` | The detailed kind (`種類詳細`, `rq.ids.item_kind`); a familiar is 20. |
| `rank` *(optional)* | `integer` | The kind rank (`種類ランク`). Default 10. |
| `icon` *(optional)* | `integer\|string\|` [`rq.ImageFile`](rq.ImageFile.md) | A game CG number or a file in the mod's folder (shown at 100×100, proportions kept), or an `rq.ImageFile` with `scale = 2` for a file at 200×200 (2.72.0). Default: a grey question mark (since 0.15.0). |
| `price` *(optional)* | `integer` | The price. |
| `level` *(optional)* | `integer` | The level needed to equip it (`装備ＬＶ`). |
| `rarity` *(optional)* | `integer` | The rarity (`レアランク`). |
| `classes` *(optional)* | `integer[]` | The classes that may equip it, 1 to 8. Default: all. |
| `characters` *(optional)* | `integer[]` | The characters that may equip it (`装備キャラ`). |
| `effects` *(optional)* | [`rq.ItemEffect`](rq.ItemEffect.md) `[]` | Up to five effects. |
| `info` *(optional)* | `string` | The description; `$` is a line break. It stays when the game builds an item's description again from its kind and effects (its appraisal after a quest, gear that grows, the move to the third world); since 2.65.1, an appraised item of a mod had " \|C\| : " instead. |
| `locked` *(optional)* | `boolean` | Cannot be taken off (`外せません`). |
| `vanishes` *(optional)* | `boolean` | Vanishes (`消滅します`). |
| `keep` *(optional)* | `boolean` | The player cannot get rid of it: the vault's DISCARD, SELL and DONATE refuse it, as the game does for Chaos the Darksword (`アイテム_破棄可能` says false). `rq.item.remove` still removes it. Default false. Since 2.50.0. |
| `on_create` *(optional)* | `fun(ii: integer)` | Runs when an instance is created. |
| `familiar` *(optional)* | [`rq.FamiliarDef`](rq.FamiliarDef.md) | The item as a familiar, written as the game reads one: the item slot, `subtype` 20 and the monster, class and growth as effects 1 to 3 (no `effects`, and no other `type` or `subtype`), with Flash files of its own shown by its own icon, or a game familiar's look by that familiar's icon (6500 to 6516, 6632). Since 2.80.0. |

## Used by

[`rq.item.define`](../api/rq.item.md#rqitemdefine)
