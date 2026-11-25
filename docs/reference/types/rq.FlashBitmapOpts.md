# rq.FlashBitmapOpts

Options for `rq.image.flash_bitmap`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `fit` *(optional)* | `"stretch"\|"contain"\|"cover"` | How the picture fits the bitmap's size. Default "stretch". |
| `scale` *(optional)* | `1\|2` | 2: the picture is fitted to twice the bitmap's size, the bitmap gets its half and HD mode draws its own pixels (see `rq.image`); it counts five times against the 32 million pixels. Default 1. Since 2.72.0. |

## Used by

[`rq.image.flash_bitmap`](../api/rq.image.md#rqimageflash_bitmap)
