# HD mode

Rance Quest draws its picture at 1024 by 768. On a larger window, in full screen or on a monitor that
Windows scales above 100%, that picture used to be enlarged as a whole, the text with it. Since
loader 2.72.0, **HD mode** draws the whole frame a second time at the window's own size. It is the
setting **Drawn at the Window's Size** at **Everything**, on Config's **Other 2** and in the title
bar's menu, and it is on by default. See [A larger window](./install#a-larger-window) for the
setting's three values.

## What is sharp

- **The text.** Every letter the game draws (names, descriptions, the message window, choices, a
  fight's names and log, the menus) comes from the game's font at twice its size, placed where the
  game puts it at 1x. A mod's HUD text, `rq.sprite`'s text and the kit's pages in the game's font
  are drawn so too. The numbers the game draws from pictures of digits stay 1x art. On a
  2048 by 1536 window (twice the game's size) each letter is the font's own, one pixel to one.
- **The 3D:** a fight's field and a quest's map, at the window's pixels, as **3D Only** draws them.
- **The game's fades and the screen's shake** are drawn at the window's size too.
- **A mod's picture made at twice the size**, with `scale = 2`: see
  [Pictures at twice the size](./hd-pictures).

## What stays 1x art

The game's own pictures were made at 1024 by 768. HD mode enlarges each one at its own place with a
bicubic filter, which looks about as sharp as the Lanczos filter on the whole picture, without the
light ring Lanczos leaves around dark lines. No filter can add detail a picture never had, and RQ MOD
does not ship enlarged copies of the game's art. Text the game has inside a picture (a few labels
drawn into its CGs) is part of that picture and stays as soft as it.

## When the window shows the 1024 by 768 picture

The Magnification filter on Other 2 is used only where the window shows the game's 1024 by 768
picture: with **3D Only** or **Disabled**, at the window's own size (nothing to draw twice), and for
a frame or two right after the window's size changes, while the next HD frame is drawn.

## What it costs

At the game's own size nothing is drawn twice: HD mode costs one test a frame. On a larger window the
frame is drawn twice; the second drawing takes the CPU 0.06 to 0.16 ms a frame. The time a frame
took on a Radeon RX 9060 XT with VSync off (with VSync on, every place held the monitor's 300 frames
a second with each value):

| Place | Window | Disabled | 3D Only | Everything |
| --- | --- | --- | --- | --- |
| A quest's map | 1920×1080 (full screen at 1080p) | 0.92 ms | 1.14 ms | 1.05 ms |
| A quest's map | 2048×1536 | 1.00 ms | 1.83 ms | 1.34 ms |
| A fight | 2048×1536 | | | 1.36 ms (0.95 ms at 1024×768) |

Everything costs less than 3D Only, which draws the scene twice into two layers to put the 3D at the
window's size.

The text at twice its size takes at most 64 MB of the GPU's memory (a few MB on most screens; past the
cap a new picture's text stays at 1x) and its glyphs at most 16 MB; a mod's pictures at twice the size
at most 128 MB. The game's speed is the same: a still screen draws no frame of its own, and the frames
a moving screen draws take a little more of the GPU.

## For a mod

Nothing changes in the calls: every position and size stays in the game's 1024 by 768 pixels,
`rq.ui.shot` without `window` saves the game's picture, and `rq.hud` and `rq.sprite` place things as
before. What a mod can read:

- `rq.ui.window()`: `hd` (the setting is at Everything), `hd_shown` (the last frame showed the HD
  frame) and `hd_w`, `hd_h` (its size, the window's view).
- `rq.debug.stats()`: `hd_ms` (the second drawing's CPU time), `hd_frames`, `hd_fallbacks` (frames
  that showed the 1x picture while HD mode was wanted), `hd_texts` and `hd_text_mb` (the game's
  pictures holding their text at 2x), `hd_pictures` and `hd_picture_mb` (a mod's pictures at 2x). F3's
  Rendering Stats shows the time and the text.
- `rq.ui.shot(path, { window = true, game = path2 })` saves the window as shown and the game's
  picture of the same frame.

A picture of text a mod draws itself (a PNG with words in it) stays at its own size; text drawn with
`rq.hud`, `rq.sprite`'s `text` or the kit is sharp. To give a picture HD detail, ship it at twice the
size with `scale = 2`.
