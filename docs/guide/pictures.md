# Pictures

`rq.image` shows pictures from your mod where the game shows its own: a new face or standing picture
for a character, a background for a scene, an icon. Since loader 2.25.0 a GIF or an animated WebP
moves wherever the game shows it, and a picture can go inside one of the game's Flash files, such as
a skill cut-in.

## How the game finds a picture

The game shows pictures by **CG number**. A character has a face number and a standing-picture
number, a scene asks for a background by number, an item has an icon number. RQ MOD looks at the
mod's pictures before the game's archive, so a mod has two ways in:

- **`rq.image.replace(no, path)`** puts a file behind one of the game's numbers. Everything that shows
  that number shows the file. The file is scaled to the game's picture size unless `opts` says
  otherwise.
- **`rq.image.add(key, path)`** gives a file a new number of its own, the same every time the game
  starts, so a save can keep it. Use it for a mod's own character, item or scene.

```lua
local SEA = rq.image.add("mymod:sea", "bg/sea.png", { w = 1024, h = 768, fit = "cover" })
rq.image.replace(2000, "faces/rance.png", { fit = "contain" })  -- Rance's face
```

A character's `face` and `portrait` in `rq.chara.define`, `edit` and `set` take a path too.
Faces are 196×232 and standing pictures 1024×768; the file keeps its proportions inside that size.

```lua
rq.chara.edit(52, { face = "faces/kaoru.png" })  -- 52 is Kaoru (rq.ids.chara)
```

A file at twice the picture's size, with `scale = 2`, is drawn from its own pixels in HD mode on a
larger window: see [Pictures at twice the size](./hd-pictures).

`rq.image.info(no)` gives a number's size and whether a mod's picture is on it. Read the size of a
game picture there before you draw one for it. To find a picture's number, look through them all
in [Rance Browser](./file-browser) (`rance-browser.exe` in the game's `xsystem4` folder): it shows each
CG with its number, size and what uses it, gives the `rq.image.replace` line and saves PNGs. With
the game running, `rqmod-ctl cgdump FROM TO DIR` saves a range of them too.

## Moving pictures

A **GIF** or an **animated WebP** is a moving picture. Give it to `add`, `replace`, `face` or
`portrait` as you would a PNG:

```lua
rq.chara.edit(52, { face = "faces/kaoru_blink.webp" })
local SEA = rq.image.add("mymod:sea", "bg/sea.gif", { w = 1024, h = 768, fit = "cover", fps = 12 })
```

Its first frame is the picture the game reads; the frames play wherever the game shows the picture
whole:

- in scenes: the background, the standing picture, the face beside a line, and event CGs;
- on character cards: the town's party bar, the Party screen, the status page and fights.

Animated WebP has full color and soft edges; GIF has 256 colors and on-or-off transparency. Both play
at the file's own speed, or at `fps` frames a second. `clock = "real"` keeps that speed when the
game runs faster with `rq.speed`.

`rq.image.info(no)` gives `frames`, `ms` (one loop) and `drawn`, which says the frame on the screen
holds the moving picture (until 2.69.0: the game drew it in the last quarter second). Use `drawn` to
check where your picture moves. The game draws a frame only when something on the screen changed,
so a moving picture asks for one at each of its frames while it is on the screen.

```lua
local i = rq.image.info(SEA)
rq.log(i.frames, i.ms, i.drawn)
```

## Pictures inside the game's Flash files

Skill cut-ins, battle effects and the marks on fight cards are **Flash files**, with their pictures
inside them. `rq.image.flash_bitmap(file, id, path)` puts your picture in place of one of those
pictures. It is fitted to the same size, so the file moves, fades and blends it as it did the old
one: a new face in a cut-in slides in as the old one did.

**1. Find the pictures.** [Rance Browser](./file-browser)'s Flash tab shows every Flash file's pictures
with their ids and sizes, and saves them. With the game running, `rqmod-ctl` saves a file's pictures
with their ids too:

```
rqmod-ctl flashdump カットイン・チハ C:\temp\chiha
```

That writes `<id>_<w>x<h>.png` for each picture (`28_300x170.png` and so on). A bare name is a file in
`Data/Flash/System`; give the full name for others, such as
`Data/Flash/Battle/全体・毒ガスブレス.swf`. In a mod, `rq.image.flash_bitmaps(file)` lists the same ids
and sizes.

**2. Draw yours at the same size**, and put it in place:

```lua
rq.image.flash_bitmap("カットイン・チハ", 28, "cutin/chiha.png")
rq.image.flash_bitmap("カットイン・チハ", 19, "cutin/chiha_white.png")
```

A Flash file is often the same picture several times, once per frame of its motion (the poison mark
has five). Replace each of them.

The game loads a Flash file when it plays it, so the next time the cut-in or mark plays it shows
yours. `rq.image.flash_bitmap(file, id, nil)` gives the game's picture back.

To change the motion itself, or to make an animation of your own from frames, see
[Animations](./animations): since loader 2.63.0 a mod can put a whole Flash file of its own in place
of the game's, or play one anywhere.

## In CG mode

The game's CG mode (SYSTEM, CG MODE) shows the pictures of its scenes, each a tile that stays dark
until a scene has shown its picture, some with a REPLAY that plays the scene again. Since loader
2.82.0 `rq.cgmode.add` puts entries of your own there, beside the game's 219:

```lua
local NIGHT = rq.image.add("mymod:harbour-night", "pictures/harbour-night.png")

rq.cgmode.add({
  id = "harbour-night",
  cg = NIGHT,                                  -- its picture
  extra = { "pictures/harbour-night-2.png" },  -- more pictures, shown after it
  scene = "scenes/harbour-night.json",         -- what its REPLAY plays
})
```

`cg` and each `extra` are a CG number or a picture file's path in your mod's folder. Draw them at
1024×768, as the game's scene pictures are: the viewer shows a picture at its own size from the top
left, on black. The tile is `thumb`, 192×144, or the picture shrunk when you give none.

**Where it shows.** The mods' entries come after the game's, at 220 to 300, in the order they were
made; `at` asks for a number (`at = 250`), which another entry may not have. CG mode's count, pages
and scroll bar follow, and the small map of every entry along the top draws its columns closer, so
300 entries fit. In [a game of your own](./own-game) the game's entries are left out and yours start
at 1.

![CG mode's last page with 300 entries: the count 149／300 at the top right, the small map's 75 columns with its frame over the last five, the game's dark tiles 281 to 299 and a mod's tile, No. 81, at 300 marked NEW](/cgmode/page.png)

**Unlocking.** An entry unlocks as the game's do, when a scene shows its picture: `s.cg(NIGHT)` in a
scene of yours, or a scene file's `cg` step on that number. Or unlock it from your code, once the
game runs (in a scene, a callback or a job; not while `init.lua` loads):

```lua
rq.cgmode.unlock("harbour-night")   -- with its extra pictures
```

An unlocked entry stays unlocked in CG mode's own file, for every save of that copy of the game, as
the game's pictures do. An extra picture shows in the viewer once a scene has shown it or `unlock`
unlocked the entry. `rq.cgmode.lock(id)` locks it again; an entry on a game CG that the game has
shown stays unlocked, as that mark is the game's.

**The recollection.** REPLAY plays the entry's `scene`: a function `function(s, ctx)`, as
`rq.scene.play` plays one, or a scene file, which gets the value `{replay}` true. A recollection only
shows a scene again, so it should not change the save: while it plays, `rq.cgmode.replaying()` is
true, `rq.scene.seen` only reads, `rq.scene.once` and a scene file's `once` play without asking or
marking, and a scene file's steps `fight` and `item` are passed by (since 2.82.0, nothing fought or
given). Anything else your scene gives (money, items, a fight from Lua, a quest opened) it gives
again; keep that out of a recollection, or skip it:

```lua
scene = function(s, ctx)
  s.cg(NIGHT)
  s.say(2000, "The harbour, at night.")
  if not rq.cgmode.replaying() then rq.item.give("mymod:lantern") end
end,
```

The music that played before it comes back after it.

**What a mod can read.** `rq.cgmode.entries()` lists the mods' entries with their numbers now,
whether each is unlocked, whether the player has seen it (its tile no longer marked NEW) and how many
times it was viewed. The seen marks and views are kept by RQ MOD in the profile, not in a save.
Nothing of the entries goes into a save: CG mode's lists are written as it opens and put back as it
closes, so a save loads the same without your mod.

![CG mode in a game of a mod's own: the count 004／258, the mod's entries from 1, four of them unlocked (a picture of the mod's at 002 and three plain tiles marked No. 2, No. 3 and No. 4)](/cgmode/own.png)

## Things to know

- **A moving picture is still** where the game copies part of the picture or draws on it, such as
  the small faces in a fight's turn order, and in `rq.image.compose`, `rq.hud` and `rq.sprite`'s `cg`.
  `rq.sprite`'s `gif` plays a file on a mod's own sprite.
- **Fight cards** take a face per fight with `rq.battle.set_face`, which wins over the character's
  moving face while it is set.
- **Flash pictures are still pictures.** A whole Flash file of your own goes through
  `rq.image.add_flash` ([Animations](./animations)), a GIF in its place through `rq.image.add_gif`,
  and a mark with `rq.battle.set_mark`; then the game's file, and the pictures you put in it, are not
  played.
- **Enemies and fight backgrounds** are 3D models, not pictures by number: their pictures are
  textures, which `rq.image.texture` changes ([A monster in new colours](./model-textures), since
  loader 2.64.0).
- **Every kind of PNG** works since loader 2.64.0: 8 or 16 bits, grey, a palette, interlaced, a
  transparent colour. A broken or cut-off file is refused with the reason, and a picture over 16384
  pixels a side is refused before it is read.
- **Many pictures:** since loader 2.71.0 the only limit is the 90,000 numbers from 900000. A still
  picture and a `compose` are read when first drawn and kept, all of them within 128 MB of pixels (a
  1024 by 768 picture is 3 MB); past it, the one drawn longest ago is let go and read again the next
  time it is drawn. `rq.debug.stats()`' `picture_mb` shows how much is kept.
- **Limits:** 64 moving pictures, with 1024 frames each and 64 million pixels in
  all; a GIF up to 1024 pixels a side and a WebP up to 4096; 256 Flash pictures and 32 million pixels.
  Past a limit the call raises an error, as it does for a file it cannot read, so you see it when the
  mod loads.
- **A path is looked up in the folder of the mod whose code calls `rq.image`**, as for
  [music](music.md#things-to-know).
