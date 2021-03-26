`v3.0.0-beta` gets frequent updates (hence beta!); with some steps, you can keep your save `.sav` compatible with the latest build `.gbc`. You don't have to do it for every update, barring consecutive bug fixes; you'll want to maybe every quarter of the year.

Caution: `.sav` is a save file that comes from the in-game save, not a savestate.


## Contents

- [Save patcher](#save-patcher)
- [Upgrading steps](#upgrading-steps)
- [Trivia](#trivia)


## Save patcher

Some updates of `v3.0.0-beta` are major enough to come with restructuring; Polished gives a *save patcher* `.bsp`, listed among [the latest build release](../releases). The patcher can upgrade `v3.0.0-beta` save files since around Nov. 2019. (Early/Mid 2019 is not officially supported but might as well work.) BSP patchers require a patcher tool, e.g. [Prism's](http://pokemonprism.com/patcher.html).

Note that `.bsp` for Polished works only with `.sav`.

The repo also has a [BSP directory](../tree/master/tools/bsp), which is self-explanatory and contains a stand-alone toolkit of `.htm` and `.js` available when cloned. The directory links [a patcher-tool webpage provided by the dev(s) of BSP](https://aaaaaa123456789.github.io/bsp/) as well.


## Upgrading steps

It's much the same as for other works:

1. Save in-game in a Poké Center or Goldenrod PCC (but NOT at the upper floor), which is a "safe" zone for upgrading
    - Preferably near the exit, to go out immediately
1. As a fail-safe, keep a copy of your `.gbc`, `.sav`, and `.rtc` somewhere else
1. Grab the latest `.gbc` and `.bsp`
1. Open a BSP patcher tool (explained above) and patch your `.sav` with the `.bsp`
    - If the `.sav` is already compatible, the patcher tool will show as such
1. Make sure that the latest `.gbc` and the patched `.sav` have replaced the old counterparts and that your `.gbc`, `.sav`, and `.rtc` are all named the same
1. Play the game and get out of Poké Center immediately to let it re-calc everything right
1. Make sure that your Pokémon in your party and box back in Poké Center are safe and sound
    - An update concerning Pokémon data would force you to deposit and draw each of your Pokémon in your party to get them right
1. Save in-game


## Trivia

- `.bsp` for Polished debuted along with [the "New Box" major update](../commit/6303b29258b72c19faa72e23d3380220d1d12daa), on 2021-03-20.
