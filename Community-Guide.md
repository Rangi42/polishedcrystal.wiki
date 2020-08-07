This page lists various things from studies by Polished Crystal *players*.


## Disclaimers

Since this is a community-driven guide, *it does NOT guarantee up-to-date, 100%-accurate information*. The official documents and source code have always been your friends, particularly [**README**](https://github.com/Rangi42/polishedcrystal/blob/master/README.md) and [**FAQ**](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md). The game assumes that you're familiar with the main series games (MSGs), so you might also want to learn about the game mechanics of the MSGs somewhere else.


## General notice

- *Be sure to play [the latest build](https://github.com/Rangi42/polishedcrystal/releases), namely* `v3.0.0-beta` *(as of 2020), and NOT the debug build* unless you're going to work for the devs.
- An upgrade from `v2.2.0` to `v3.0.0-beta` is NOT available.


## Contents

- [Updating](#updating)
- [Searching on GitHub](#searching-on-github)
- [Move mergers and renames in PC](#move-mergers-and-renames-in-pc)
- [EVs in PC](#evs-in-pc)


## Updating
If you're playing a `v3.0.0-beta` build and it isn't too old, you can update your `.gbc` to the latest.

1. Save in-game at a "safe" zone: preferably in a Poké Center, and near the exit to go out immediately (NOT at the upper floor)
1. As a fail-safe, keep a copy of your `.gbc`, `.sav`, and `.rtc` somewhere else
1. Replace `.gbc` with the latest build you've grabbed
1. Rename your `.sav` and `.rtc` to match the new `.gbc`
1. Play the game and get out of Poké Center immediately to let it re-calc everything right
1. Make sure that your Pokémon in your party (and box back in Poké Center) are safe and sound
    1. An update concerning crucial Pokémon data would force you to deposit and draw each of your Pokémon in your party to get them right
1. Save in-game

Too old a build may have a "save break," where only the devs can currently handle the update. Tell your story in Discord, and a dev will help you.


## Searching on GitHub

To search for something in the source code with…

- Code strings: Go to the search field, which performs a case-insensitive search. You might also want to add `extension:asm` qualifier to narrow the results.
- File names: Press the "Go to file" button to go to the file finder. You can also use `filename:` qualifier in the search field.

See also [pokecrystal's style guide for the code](https://github.com/pret/pokecrystal/blob/master/STYLE.md) and [GitHub's help page on searching](https://docs.github.com/github/searching-for-information-on-github).


## Move mergers and renames in PC

Polished Crystal has replaced some moves with the ones from later Generations to implement them. Some of the replaced moves gave way by getting *merged* into another, e.g. Withdraw and Harden into Defense Curl. Some of the mergers come with *renaming*:

- Fury Swipes turns into "Fury Strikes" to merge Fury Attack.
- Soft-Boiled turns into "Fresh Snack" to merge Milk Drink.
- Morning Sun turns into "HealingLight" to merge Synthesis and Moonlight and gets independent from the time of the day.


## EVs in PC
Polished Crystal uses EVs with a maximum of 252 pts. for each of the six stats. It has no limits to the total points, so you can max out all the EVs of a Pokémon. (It's a hybrid of the vanilla Stat Exp. and the modern EVs; it also serves to save some space code-wise.) As in the modern system, each species has its EV-yield data defined.


### EV grinding
Polished Crystal has the Power items and lets their EV boost apply to the Exp. Share holders as well. One of the Power items and five Exp. Shares can drive you the fastest. EV grinding won't become a thing until PC's Battle Tower gets updated, though.