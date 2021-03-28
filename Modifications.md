{{stub page}}

See also [the list of "Faithful" conditionals in the code](../search?q=DEF+FAITHFUL) (via GitHub's search).


## Pokémon stats

{{stub section}}


## Move attributes

### Later-Gen. moves

{{stub section}}


### Move buffs and nerfs

{{stub section}}


### Move mergers and renames

*Main article: [FAQ § I don't recognize this move, what is it?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#i-dont-recognize-this-move-what-is-it)*

Some moves gave way by getting *merged* into another, and some of the mergers come with *renaming*. The game lets [the move animation engine](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm) handle theirs appropriately.

| Move           | Renamed from | Merged with          | Animation |
|----------------|--------------|----------------------|-----------|
| Defense Curl   | ---          | Harden, Withdraw     | Harden's / Withdraw's for [those users](../blob/master/data/pokemon/withdraw_harden_users.asm) |
| *Fury Strikes* | Fury Swipes  | Fury Attack          | Fury Attack's for [those users](../blob/master/data/pokemon/fury_attack_users.asm) |
| *Fresh Snack*  | Soft-Boiled  | Milk Drink           | Milk Drink's for Miltank |
| [*HealingLight*](../blob/master/engine/battle/move_effects/healinglight.asm) | Morning Sun  | Synthesis, Moonlight | Synthesis's for Grass type; <br> Moonlight at night; <br> Morning Sun's otherwise |

*HealingLight* now gets its healing amount independent from times of day.
