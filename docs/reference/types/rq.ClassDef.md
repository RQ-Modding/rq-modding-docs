# rq.ClassDef

`since 2.80.0`

A class's name and pictures, for `rq.chara.class`; each field left out stays the game's.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `name` *(optional)* | `string` | The class's name, 1 to 40 bytes: on the status page, in the character creator's list, and in `rq.units`, `rq.ui.get`'s rows and `rq.items`' class names. |
| `short` *(optional)* | `string` | Its short name, 1 to 8 bytes: in an item card's list of the classes that may equip it. |
| `icon` *(optional)* | `integer\|string\|` [`rq.ImageFile`](rq.ImageFile.md) | Its icon on the status page, the party's cards, the item card and the vault's lists: a game CG, or a picture of the mod's folder fitted to the game's icon (an `rq.ImageFile` with `scale = 2` for one at twice that size). The game's CG 10086, also RQ MOD's key icon, is never changed. |
| `filter` *(optional)* | `string\|` [`rq.ImageFile`](rq.ImageFile.md) | The vault's button that shows only the class's gear: a picture of the mod's folder in the place of the game's (CGs 11072 to 11079, class 1 to 8). |

## Used by

[`rq.chara.class`](../api/rq.chara.md#rqcharaclass)
