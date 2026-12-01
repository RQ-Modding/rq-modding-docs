# rq.QuestFloor

A floor of a mod's quest's map, in `rq.QuestMap.floors`: 16 areas of its own on the grid, as a
map of areas has them. The settings from `tileset` to `groups` are the floor's, over the map's, and
an area may give its own over them. Since 2.74.0.

```lua
map = {
  tileset = rq.ids.map_kind.CAVE, groups = { 47 },
  floors = {
    { name = "Crypt", start = 13, areas = {
      [13] = { exits = "N", room = 201 },
      [9] = { exits = "S", room = 101, objects = { { kind = "stairs", spot = "wide", to = { floor = 2 } } } },
    } },
    { name = "Crypt B2", start = 6, groups = { 52 }, areas = {
      [6] = { room = 202, objects = { { kind = "stairs", to = { floor = 1, area = 9 } } } },
    } },
  },
}
```

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `areas` | `table<integer,` [`rq.QuestArea`](rq.QuestArea.md) `>` | The floor's areas by number, 1 to 16, as `rq.QuestMap.areas`. |
| `start` *(optional)* | `integer` | The floor's start: on the first floor where the quest starts, on each floor where a way that names the floor and no area arrives. Default: its lowest area. |
| `name` *(optional)* | `string` | The floor's name on the map panel, up to 40 characters, over the map's. Default: the map's. |
| `tileset` *(optional)* | `integer` | The floor's tileset, over the map's. |
| `gold` *(optional)* | `integer` | The floor's gold, over the map's. |
| `loot` *(optional)* | `"C"\|"B"\|"A"\|"C+"\|"B+"\|"A+"\|"A++"\|integer` | The floor's loot, over the map's. |
| `music` *(optional)* | `integer` | The floor's music, over the map's. |
| `background` *(optional)* | `integer\|string` | The floor's fight background, over the map's: a number or a mod's background's id. |
| `groups` *(optional)* | `(integer\|string)[]` | The floor's groups, over the map's. |

## Used by

[`rq.QuestMap`](rq.QuestMap.md)
