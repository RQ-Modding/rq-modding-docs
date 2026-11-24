# rq.OrbMember

`deprecated 2.70.0`

> **Deprecated since 2.70.0.** Use `rq.PartyMember`, the rows of `rq.party.roster`, with `hp_max` in the place of `max_hp`, and `status`. It keeps working in every 2.x.

A roster member, from `rq.orb.roster`.

## Fields

| Name | Type | Description |
| --- | --- | --- |
| `iic` | `integer` | The roster slot. |
| `state` | `integer` | Where the character is (`登録状態`, `rq.ids.party_state`): 1 in the party, 2 the first army, 3 used in this quest, 4 the second army. |
| `hp` | `integer` | HP. |
| `max_hp` | `integer` | Most HP. |

## Used by

[`rq.orb.roster`](../api/rq.orb.md#rqorbroster)
