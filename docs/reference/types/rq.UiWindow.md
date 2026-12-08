# rq.UiWindow

`since 2.67.0`

What `rq.ui.window` returns.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `w` | `integer` | The window's inside width, in points (pixels on a monitor at 100%). |
| `h` | `integer` | The window's inside height, in points. |
| `pixels_w` | `integer` | Its width in pixels: `w` times the monitor's scale. |
| `pixels_h` | `integer` | Its height in pixels. |
| `view` | `{x: integer, y: integer, w: integer, h: integer}` | Where the game's picture is drawn, in the window's pixels: all of it, or between bars when the window's shape is not 4 by 3. |
| `scale` | `number` | The picture's enlargement: `view.w` over 1024. |
| `fullscreen` | `boolean` | The window fills the screen. |
| `sharp_3d` | `boolean` | The setting "Drawn at the Window's Size" is at 3D Only or Everything (and works on this computer). |
| `sharp_3d_shown` | `boolean` | The last frame showed the 3D at the window's size (in HD mode, in the HD frame). |
| `sharp_3d_w` *(optional)* | `integer` | The 3D's picture's width then, in pixels; nil when not shown. |
| `sharp_3d_h` *(optional)* | `integer` | Its height. |
| `hd` | `boolean` | The setting is at Everything: HD mode (and it works on this computer). Since 2.72.0. |
| `hd_shown` | `boolean` | The last frame showed the HD frame, the whole frame drawn at the window's size. Since 2.72.0. |
| `hd_w` *(optional)* | `integer` | The HD frame's width then, in pixels (`view.w`, or the wide frame's whole width); nil when not shown. Since 2.72.0. |
| `hd_h` *(optional)* | `integer` | Its height (`view.h`). Since 2.72.0. |
| `name` | `string` | The name the window's title shows before RQ MOD's version: a mod's (`rq.ui.set_window_name`), or the game's. Since 2.79.0. |
| `wide` | `boolean` | The last frame showed the wide frame (`rq.ui.set_wide`). Since 2.87.0. |
| `wide_asked` | `boolean` | A mod asks for the wide frame. Since 2.87.0. |
| `wide_why` *(optional)* | `string` | Why the last frame did not show the wide frame, as `rq.ui.wide`'s `why` says it; nil when it showed. Since 2.87.0. |
| `left` | `number` | The wide frame's left band in the last frame, in game units (game pixels at the view's scale); 0 when it did not show. Since 2.87.0. |
| `right` | `number` | Its right band, in game units; 0 when it did not show. Since 2.87.0. |
| `frame` | `{x: number, y: number, w: number, h: number}` | The whole frame in game units: `x` is `-left`, `w` is 1024 plus both bands, `y` 0 and `h` 768; the game's picture alone when the wide frame did not show. Since 2.87.0. |

## Used by

[`rq.ui.window`](../api/rq.ui.md#rquiwindow)
