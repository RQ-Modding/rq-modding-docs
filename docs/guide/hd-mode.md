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
- **The small portraits:** a fight's turn order cards, the faces in Rance Castle's list, the character
  cards and the other pictures the game makes smaller. Since loader 2.91.7 each is made from the full
  portrait at twice the size it has on the screen, so it shows more of the face than the original
  game can.
- **The 3D:** a fight's field and a quest's map, at the window's pixels, as **3D Only** draws them.
- **The game's fades and the screen's shake** are drawn at the window's size too.
- **A mod's picture made at twice the size**, with `scale = 2`: see
  [Pictures at twice the size](./hd-pictures).

The setting can be turned off and on again at any time, to compare. The text is sharp again at once
(since loader 2.91.6; before, it stayed soft until the game was started again). Only a screen that was
opened while the setting was off keeps its soft text, until the game draws that screen again. In
the same way, a portrait made while it was off stays as the original game draws it until the game
makes its card again.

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

The text and the small portraits at twice their size take at most 64 MB of the GPU's memory
(a few MB on most screens; past the cap a new picture's text stays at 1x) and the text's glyphs at
most 16 MB; a mod's pictures at twice the size at most 128 MB. The game's speed is the same: a still
screen draws no frame of its own, and the frames a moving screen draws take a little more of the GPU.

## For a mod

Nothing changes in the calls: every position and size stays in the game's 1024 by 768 pixels,
`rq.ui.shot` without `window` saves the game's picture, and `rq.hud` and `rq.sprite` place things as
before. What a mod can read:

- `rq.ui.window()`: `hd` (the setting is at Everything), `hd_shown` (the last frame showed the HD
  frame) and `hd_w`, `hd_h` (its size, the window's view).
- `rq.debug.stats()`: `hd_ms` (the second drawing's CPU time), `hd_frames`, `hd_fallbacks` (frames
  that showed the 1x picture while HD mode was wanted), `hd_texts` and `hd_text_mb` (the game's
  pictures holding their text at 2x, and its small portraits), `hd_pictures` and `hd_picture_mb` (a
  mod's pictures at 2x). F3's Rendering Stats shows the time and the text.
- `rq.ui.shot(path, { window = true, game = path2 })` saves the window as shown and the game's
  picture of the same frame.

A picture of text a mod draws itself (a PNG with words in it) stays at its own size; text drawn with
`rq.hud`, `rq.sprite`'s `text` or the kit is sharp. To give a picture HD detail, ship it at twice the
size with `scale = 2`.

## The wide frame

On a window wider than 4 by 3 (16:9, 21:9) the game's picture stands between black bars. Since loader
2.87.0 a mod can ask for the **wide frame** with `rq.ui.set_wide(true)`: while HD mode shows, the
frame is drawn across the window's whole width, up to 2.4 times as wide as it is high by default,
with the game's 1024 by 768 picture in its middle as before. The bars become bands of the frame, and
these draw in them:

- a 3D view across the game's whole width (a quest's map drawn over the whole screen, a fight's
  field), drawn wider: it sees past the sides of the game's view, and its middle is the same pixels;
- the mod's own sprites (`rq.sprite`) and the HUD (`rq.hud`), placed at x below 0 and past 1024: the
  left band runs from x `-left` to 0 and the right one from 1024 to `1024 + right`, as
  `rq.ui.wide()` gives them in game units;
- a game sprite the ask names in `stretch`, widened across the frame when it lies across the
  game's whole width, such as a colour laid over the 3D.

The game's other sprites are cut at the picture's edges, so a screen the mod does not draw for shows
black bands. Since 2.88.0 the ask's `free` names game sprites, by number, drawn through the whole
frame where they are, as a mod's own sprites are. A mod that moves one of the game's pieces past the
picture's edge (with `rq.ain`) names it there, so it shows in the band instead of being cut. Up to 64
an ask. Every coordinate of the game stays in its 1024 by 768 pixels: the mouse reads x below 0
and past 1024 over the bands, and a click on a quest map's floor in a band walks there.

The frame stops while a transition between screens is drawn, and when the mod lets go: its bands fade
to black over `fade` ms. Ask only where the mod draws for the bands, and let go elsewhere:

```lua
local asked = false
rq.on_frame(function()
  local want = rq.dungeon.exploring()
  if want ~= asked then
    rq.ui.set_wide(want, { fade = 250 })
    asked = want
  end
end)
```

It costs nothing while no mod asks. While it shows, the second drawing is as wide as the frame: on a
quest's map with VSync off, 1.49 ms a frame without it and 1.72 ms with it at 1920 by 1080, 1.48 and
2.03 ms at 2560 by 1080; a fight at 1920 by 1080, 1.08 and 1.21 ms. A still screen draws no frame
either way.
