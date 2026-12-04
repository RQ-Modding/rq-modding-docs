# rq.FamiliarDef

`since 2.80.0`

A familiar, for `rq.ItemDef.familiar`: the item its owner holds to call a monster into a fight.

At a fight's start the game calls one familiar: the first party member in rank order who holds one
in the item slot and has Familiar Knowledge (321), by a chance its class and the knowledge's rank
give. It fights on the party's side as its monster, stronger as it grows, with a picture by its
owner's card and a cut-in when it acts: two Flash files the game picks by the item's icon. A game
familiar's icon shows that familiar's files; an item of a mod's own with `icon` and `cutin` shows
those, by an icon of its own.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `monster` | `integer\|string` | The monster it calls: a monster number (`rq.ids.monster`), or the id of a monster a mod defined (`rq.monster.define`). |
| `class` *(optional)* | `integer` | How surely it comes, 1 to 4: 1 always; 2, 3 and 4 less and less often, more often at a higher rank of Familiar Knowledge (4: never at rank 1, 60% at rank 4). Default 1. |
| `growth` *(optional)* | `integer` | Its growth, 0 to 5000: its attack and magic are 100% and a tenth of this in percent, at most 600%. The game adds to it after each fight it is called to. Default 0. |
| `icon` *(optional)* | `string` | The Flash file shown by its owner's card in a fight, by its name in `Data/Flash/System`: a file of the mod's own added with `rq.image.add_flash` under a bare key ("mymod_fox_icon" for `Data/Flash/System/mymod_fox_icon.swf`), or a game file. With `cutin`; the item then needs an icon of its own. |
| `cutin` *(optional)* | `string` | The Flash file played over its owner's card when it acts, named as `icon`. With `icon`. |

## Used by

[`rq.ItemDef`](rq.ItemDef.md)
