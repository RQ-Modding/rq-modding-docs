# rq.ShopSpec

`since 2.81.0`

What `rq.uikit.shop` takes.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `stock` | [`rq.ShopEntry`](rq.ShopEntry.md) `[]` | What it sells, in this order. |
| `id` *(optional)* | `string\|integer` | The page's id, as `rq.uikit.page`'s, for its controls and its state. Default "shop". |
| `title` *(optional)* | `string` | The page's title. Default "Shop". |
| `keeper` *(optional)* | `integer` | A CG drawn on the page's left, standing on its foot: the shopkeeper. Shrunk to fit 580 × 467, never grown. |
| `say` *(optional)* | `string` | What the keeper says, in Frostbuy's balloon at the page's top left (`rq.uikit.balloon`). |
| `sell` *(optional)* | `boolean` | false: no SELL tab, the shop only sells. Default true. |
| `on_buy` *(optional)* | `fun(entry:` [`rq.ShopEntry`](rq.ShopEntry.md) `, ii: integer)` | After a purchase: the entry and the new item's instance, in the vault. |
| `on_sell` *(optional)* | `fun(ii: integer, price: integer)` | After a sale: the instance sold (gone now) and the gold it gave. |

## Used by

[`rq.TownPlace`](rq.TownPlace.md), [`rq.uikit.shop`](../api/rq.uikit.md#rquikitshop)
