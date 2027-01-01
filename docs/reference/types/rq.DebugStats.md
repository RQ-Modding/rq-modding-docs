# rq.DebugStats

The game's frame and CPU times, and the GPU and monitor it draws for, as `rq.debug.stats` returns them.

The first group is smoothed or covers the last whole second, as F3's Rendering Stats shows it.
The counts (`frames`, `updates`, `time_ms`, `cpu_ms`, `swap_total_ms`) only grow: take them at the
start and end of a stretch to average it exactly.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `fps` | `number` | Frames shown in the last whole second. A still screen shows none: the game draws a frame only when something on the screen changed (F3's Rendering Stats asks for four a second to show its numbers). |
| `avg_fps` | `number` | Frames shown a second since the first frame. |
| `frame_ms` | `number` | Time between two shown frames in ms, smoothed over the frames shown. |
| `worst_ms` | `number` | The longest time between two shown frames in the last whole second, in ms. |
| `swap_ms` | `number` | Time the driver took to take a frame (`SDL_GL_SwapWindow`) in ms, smoothed. It grows when the GPU is busy, when the game waits for the monitor (VSync) or when each frame is copied to another GPU (`copied`). |
| `cpu` | `number` | The game's CPU time in the last whole second, in percent of one core: 100 is one core busy all the time. Every thread counts. |
| `updates_per_second` | `number` | The game's screen updates in the last whole second, drawn or not. On a still screen the game updates about as often as the monitor shows frames and draws none. |
| `memory_mb` | `number` | The game's working set in MB, read once a second. |
| `frames` | `integer` | Frames shown since the first. |
| `updates` | `integer` | The game's screen updates since it started, drawn or not. |
| `time_ms` | `number` | Time since the first frame was shown, in ms. |
| `cpu_ms` | `number` | The game's CPU time since it started, every thread, in ms. |
| `swap_total_ms` | `number` | Time spent in `SDL_GL_SwapWindow` since the first frame, in ms. |
| `gpu` | `string` | The GPU that draws the game, as OpenGL names it (`GL_RENDERER` up to its first "/"). |
| `gl_vendor` | `string` | OpenGL's vendor (`GL_VENDOR`). |
| `gl_version` | `string` | OpenGL's version string (`GL_VERSION`). |
| `monitor` | `string` | The monitor the window is on, as Windows names it. |
| `refresh` | `integer` | That monitor's refresh rate in Hz, 0 when unknown. |
| `shown_by` | `string` | The GPU that drives that monitor, "" when Windows does not say. |
| `copied` | `boolean` | The game is drawn by one GPU and shown by another, so every frame is copied between them, which costs time each frame (`swap_ms`). Windows draws an OpenGL game on one GPU wherever its window goes: the main display's when the game starts. With an external GPU, make the monitor you play on Windows' main display and start the game again: its GPU draws the game, with nothing copied. A laptop that shows its frames through its integrated GPU copies them on its own panel too. |
| `vsync` | `boolean` | The game asks the driver to wait for the monitor before it shows a frame (the game's Wait for VSync setting), which caps `fps` at the monitor's `refresh`. A driver's own setting can force it on or off. |
| `pictures` | `integer` | The mods' pictures (`rq.image.add`, `compose`, `replace` and the characters' faces and portraits). Since 2.71.0. |
| `picture_mb` | `number` | The pixels of the still and composed pictures read and kept, in MB: at most 128 once a picture is drawn (see `rq.image`). Since 2.71.0. |
| `picture_decodes` | `integer` | The pictures read since the game started, again after being let go too. Since 2.71.0. |
| `picture_drops` | `integer` | The pictures let go to keep within 128 MB since the game started. Since 2.71.0. |
| `models` | `integer` | The mods' models of their own files (`rq.monster.model`'s `file`, `rq.dungeon.look`, `figure` and `room`, and since 2.76.0 `rq.battle.background`). Since 2.73.0. |
| `model_mb` | `number` | Their files, kept in memory while the game runs, in MB. Since 2.73.0. |
| `hd` | `boolean` | The last frame showed HD mode's frame (`rq.ui.window`'s `hd_shown`). Since 2.72.0. |
| `hd_ms` | `number` | The time HD mode's second drawing of the frame takes the CPU, in ms, smoothed; 0 before the first. Since 2.72.0. |
| `hd_frames` | `integer` | Frames drawn at the window's size by HD mode since the game started. Since 2.72.0. |
| `hd_fallbacks` | `integer` | Frames shown as the game's picture enlarged while HD mode was wanted, since the game started: right after the window's size changed, or when the scene was drawn without the HD frame. Since 2.72.0. |
| `hd_texts` | `integer` | The game's pictures that hold their text at twice its size for HD mode, and since 2.91.7 the small portraits kept at twice theirs. Since 2.72.0. |
| `hd_text_mb` | `number` | Their pixels, in MB: at most 64 (past that a new picture's text, or a new small portrait, stays at 1x). Since 2.72.0. |
| `hd_pictures` | `integer` | The pictures on screen that HD mode draws from a mod's file at twice their size (`rq.image`'s `scale = 2`). Since 2.72.0. |
| `hd_picture_mb` | `number` | Their pixels at twice the size, in MB: at most 128 (past that a new one is drawn at 1x). Since 2.72.0. |
| `wide` | `boolean` | The last frame showed the wide frame (`rq.ui.set_wide`). Since 2.87.0. |
| `wide_frames` | `integer` | Frames drawn as the wide frame since the game started. Since 2.87.0. |
| `wide_fallbacks` | `integer` | Frames shown without the wide frame while a mod asked for it, since the game started: a transition, a window not wider than 4 by 3, the setting not at Everything, right after the window's size changed. Since 2.87.0. |
| `wide_why` *(optional)* | `string` | Why the last frame did not show the wide frame (`rq.ui.wide`'s `why`); nil when it showed. Since 2.87.0. |

## Used by

[`rq.debug.stats`](../api/rq.debug.md#rqdebugstats)
