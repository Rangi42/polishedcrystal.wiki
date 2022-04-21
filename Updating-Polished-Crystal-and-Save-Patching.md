Polished Crystal `v3.0.0-beta` gets frequent updates (hence beta!) that usually work with previous `.sav` files. However, updating the `.gbc` may rarely break previous saves. Make sure to always back up your save file before updating to the latest Polished Crystal. If an update breaks your save file, use the save patcher on your backup to make it compatible with the latest version.

***Caution**: `.sav` is a save file that comes from the in-game save, not a savestate.*


## Contents

- [Save Patcher](#save-patcher)
- [Upgrading Steps](#upgrading-steps)
- [Trivia](#trivia)


## Save Patcher

Some updates of `v3.0.0-beta` are major enough that they restructure the data. Polished Crystal provides a *save patcher*, the `.bsp` file listed among the latest [release](../releases), to upgrade a save file. The patcher can upgrade `v3.0.0-beta` save files since approximately Nov. 2019. (Early/Mid 2019 and earlier is not officially supported but might work at your own risk.)

BSP patchers require a patcher tool: visit the [tool webpage](https://aaaaaa123456789.github.io/bsp/) provided by the BSP developer. The tool is also available in the BSP directory ([`tools/bsp`](../tree/master/tools/bsp)) with `.js` and `.htm`. The same one is hosted on [Prism](http://pokemonprism.com/patcher.html).

*Note: The current `.bsp` for this game works only with `.sav`, unlike other patchers.*


### List of Major Updates Requiring Save Patcher

- "New Box," 2021-03-20 ([`6303b29`](../commit/6303b29258b72c19faa72e23d3380220d1d12daa))


## Upgrading Steps

1. Save in-game in a Poké Center or the Goldenrod PCC (but NOT at the upper floor) which is a "safe" zone for upgrading.
    - For example, save near the exit.
1. As a fail-safe, make a backup of your `.gbc`, `.sav`, and `.rtc` and copy them into a backup folder.
1. Grab the `.gbc` and `.bsp` from the latest [release](../releases).
1. Open a BSP patcher tool (explained [above](#save-patcher)) and patch your `.sav` with the `.bsp`.
    - If the `.sav` is already compatible, the patcher tool notifies you.
1. Replace the old `.gbc` and `.sav` with the latest `.gbc` and patched `.sav`.
1. Make sure that the `.gbc`, `.sav`, and `.rtc` have the same name.
1. Play the game and immediately leave the Poké Center to refresh the game data.
1. Make sure that the Pokémon in your party and boxes in the Poké Center are safe.
    - An update related to Pokémon data requires you to deposit and withdraw all the affected Pokémon to refresh them.
1. Save in-game.


## Trivia

- The "New Box" update marked the debut of `.bsp` for Polished.
