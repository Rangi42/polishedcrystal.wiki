Polished Crystal has an offline [Wonder Trade](../blob/master/engine/events/wonder_trade.asm), a Gen. VI–VII online feature.


## Procedure

1. You trade a Pokémon through a machine at the PokéCom Center in Goldenrod
1. The game loads its level
1. The game instantly returns a random Pokémon of the same level.
    - The returned Pokémon is in a valid [level range](../blob/master/data/pokemon/valid_levels.asm) and [form](../blob/master/data/pokemon/valid_variants.asm)


## Egg-to-Egg trade

Unlike the main series games, the machine can accept an Egg and return a random Egg.


## Unobtainable species

Wonder Trade cannot send you:
- The Legendaries
- Unown
- Eggs for non-Egg deposits