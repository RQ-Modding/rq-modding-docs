# rq.MusicInfo

`since 2.4.0`

What `rq.music.info` tells about a track.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `no` | `integer` | The track number. |
| `name` | `string` | The game's name for it (`音楽の名前`), or the mod's `name`; "" when it has none. |
| `exists` | `boolean` | Whether the game has this track, or a mod added it (`rq.music.add`). |
| `added` | `boolean` | Whether it is a mod's own track (`rq.music.add`); `file` and `mod` are then the mod's. Since 2.82.0. |
| `file` *(optional)* | `string` | The mod's file, as the mod gave it; nil when the game's plays. |
| `mod` *(optional)* | `string` | The id of the mod whose file it is. |
| `volume` *(optional)* | `integer` | The file's volume, 0 to 200. |
| `off` *(optional)* | `boolean` | `replace` only: true when the player switched this track off on the mod's page, so the file is kept but does not play. Since 2.27.0. |
| `loop_start` *(optional)* | `number` | The file's loop start, in seconds. |
| `loop_end` *(optional)* | `number` | The file's loop end, in seconds. |
| `seconds` *(optional)* | `number` | The length, in seconds: the file's, else the game track's. |

## Used by

[`rq.music.info`](../api/rq.music.md#rqmusicinfo), [`rq.music.replace`](../api/rq.music.md#rqmusicreplace)
