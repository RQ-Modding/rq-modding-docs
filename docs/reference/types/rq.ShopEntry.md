# rq.ShopEntry

`since 2.81.0`

One thing a shop of `rq.uikit.shop` sells.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `item` | `integer\|string` | An item number the game has, or the id of an item a mod defined (`rq.item.define`). |
| `price` *(optional)* | `integer` | Its price in gold, 0 or more. Default: the item's own price (`rq.item.info`). |
| `count` *(optional)* | `integer` | How many are left, 0 or more: shown on its icon, one less after each purchase (the shop writes it into this table), greyed at 0. Default: no end. |

## Used by

[`rq.ShopSpec`](rq.ShopSpec.md)
