Polished [imitates](../blob/master/engine/events/wonder_trade.asm) the Wonder Trade, a Gen. VI–VII online feature, in an *offline* gameplay.


## Procedures

1. You trade a Pokémon through a machine at the PokéCom Center in Goldenrod
1. The game loads its level
1. The game instantly returns a random Pokémon of the same level that meets conditions of [the level range](../blob/master/data/pokemon/valid_levels.asm) and [the form](../blob/master/data/pokemon/valid_variants.asm)


## Egg-to-Egg trade

Unlike the MSG namesake, the machine also accepts an Egg. It then returns another Egg.


## Unobtainable species

As defined in the level range table, the WT doesn't send you:
- The Legendaries
- Unown
- Eggs for non-Egg deposits