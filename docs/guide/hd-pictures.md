# Pictures at twice the size

The game draws at 1024×768. In **HD mode** (since loader 2.72.0) RQ MOD draws the whole frame again
at the window's size on a larger window: the text comes from the font at twice its size, and a
picture is enlarged at its own place. The game's art was made at 1024×768, so enlarged it stays as
soft as it is. A mod's picture can do better: give the file at twice the size and HD mode draws its
own pixels.

## The file and `scale = 2`

Draw the picture at twice the size it has in the game, and add `scale = 2`:

```lua
local CARD = rq.image.add("mymod:card", "cards/card@2x.png", { scale = 2 })
rq.image.replace(2000, "faces/rance@2x.png", { scale = 2 })  -- Rance's face card
```

`w`, `h` and the size of a replaced game picture stay the picture's own, in the game's pixels: the
file is fitted to twice them. Without `w` and `h` the picture is half the file. A character's `face`
and `portrait` and an item's `icon` take a table where they take a path:

```lua
rq.chara.define({
  id = "mymod:bea", name = "Bea", class = 4,
  face = { path = "faces/bea@2x.png", scale = 2 },
  portrait = { path = "stand/bea@2x.png", scale = 2 },
})
rq.item.define({ id = "mymod:lens", name = "Lens", icon = { path = "icons/lens@2x.png", scale = 2 } })
```

| The picture | In the game | The file at `scale = 2` |
| --- | --- | --- |
| A face card | 196×232 | 392×464 |
| A standing picture, a background, an event CG | 1024×768 | 2048×1536 |
| An item's icon | 100×100 | 200×200 |

The `@2x` in the names above is only a habit; any name works.

## What the player sees

- **At the game's size** (a 1024×768 window, or HD mode off): the file's half. RQ MOD makes it when
  it reads the file, each pixel the average of the 2 by 2 under it, the colour weighted by its alpha
  so a soft edge gets no dark fringe. The player sees what a 1x file would show.
- **In HD mode** (Config's Other 2, "Drawn at the Window's Size" at Everything, the default, on a
  window larger than 1024×768): the file's own pixels, wherever the game draws the picture, whole or
  a part of it: a scene, a character card, the status page, a sprite of the game's or `rq.sprite`.
  A copy the game makes of it into another picture keeps them; what the game draws on it (a name on
  a plate) is drawn at twice the size over it.

A window of 2048×1536 shows the file one pixel to one. A smaller one, such as 1440×1080 (full screen
on a 1080p monitor), shows it scaled down, still sharper than the 1x picture enlarged.

## A picture inside a Flash file

`rq.image.flash_bitmap` takes `scale = 2` too: the picture is fitted to twice the bitmap's size,
the file plays its half at the game's size and its own pixels in HD mode.

```lua
rq.image.flash_bitmap("カットイン・チハ", 28, "cutin/chiha@2x.png", { scale = 2 })
```

## Checking it

- `rq.image.info(cg).scale` is 2 for a picture given at twice its size, and `w` and `h` are the
  picture's size in the game.
- `rq.debug.stats()` counts the pictures on screen drawn at twice their size, `hd_pictures`, and
  their memory, `hd_picture_mb`.
- `rq.ui.set_window_size(2048, 1536)` makes the window large enough to see the file one to one on a
  monitor at 100% (the size is in points: `rq.ui.window()`'s `pixels_w` gives the pixels), and
  `rq.ui.shot(path, { window = true, game = path2 })` saves the window as shown with the game's own
  picture of the same frame beside it. Put the window back after.

## Things to know

- **Still pictures only.** A GIF or an animated WebP takes no `scale = 2`, and `rq.image.compose`
  has none: its layers are composed at 1x.
- **Odd sides.** A file with an odd width or height gets a see-through column or row first, so the
  picture is half of the larger size: 321×241 makes a picture of 161×121. Draw even sizes.
- **Memory.** A picture at twice the size keeps its file with its half: five times the half's
  pixels, counted within the 128 MB of kept pictures (see [Pictures](./pictures)). In HD mode the
  pictures at 2x on screen take up to 128 MB more on the GPU; past it a new one is drawn at 1x and
  the log says so once. A 1024×768 picture at 2x is 12 MB on the GPU, a face card 0.7 MB.
- **Turning HD mode on** while a picture is on screen shows it at 2x the next time the game loads
  it, on the next screen.
- **The game's own art** stays 1x art in HD mode, enlarged per picture with a bicubic filter. Only a
  file made at twice the size is sharper.
