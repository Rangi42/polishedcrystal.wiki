*Notice: This wiki itself has now become a community-driven guide! Page splitting and refactoring are under way.*

↪️ [Top page](Home)

---

This page lists various things from studies by Polished Crystal *players*.


## Disclaimers

- Since this is a community-driven guide, *it does NOT guarantee up-to-date or 100%-accurate information*.
- The master is always *the official source code in this repository* with commented-out documentations. You'll want to delve into it with [the searching functions](#searching-on-github) described below.
- The official documents such as [**README**](https://github.com/Rangi42/polishedcrystal/blob/master/README.md) and [**FAQ**](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md) help you a lot as well, which are [now being updated](https://github.com/Rangi42/polishedcrystal/issues/557).
  - That update campaign is also summing up the differences between Polished and "Faithful" Polished but hasn't finished it yet; see [the full list of conditionals for Faithful](https://github.com/Rangi42/polishedcrystal/search?q=DEF+FAITHFUL) (via GitHub's search function) instead, as shown in FAQ.
  - The changelog document needs more updates with summaries as well; see [the commit history](https://github.com/Rangi42/polishedcrystal/commits/master) instead.
- The game assumes that you're familiar with the main series games (MSGs), so you'll also want to learn about the game mechanics of the MSGs somewhere else.


## General notice

*Main article: [FAQ § Which file do I need to play?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#which-file-do-i-need-to-play)*

- *Be sure to play [**the latest build**](https://github.com/Rangi42/polishedcrystal/releases)*, namely **`v3.0.0-beta`** (as of Mar. 2021). You can run a full playthrough there, with [some WIP elements](#list-of-to-do-lists) for additional side quests and features.
- Do NOT play the debug build unless you're going to work for the devs.
- `v2.2.0` was fixed in Sept. 2016—it's obsolete and out of support.
- An upgrade of your save file from `v2.2.0` to `v3.0.0-beta` is NOT available.
- Cheating is NOT officially supported. See [the `.sym` file guide](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#what-are-the-sym-files-for) for details.


## Contents

- [List of to-do lists](#list-of-to-do-lists)
- [Updating](#updating)
- [Searching on GitHub](#searching-on-github)
- [Move mergers and renames](#move-mergers-and-renames)
- [EVs](#evs)
- [Hidden Ability](#hidden-ability)
- [Breeding](#breeding)
- [Color variations](#color-variations)
- [Regional Forms](#regional-forms)
- [Wonder Trade](#wonder-trade)
- [Headbutting](#headbutting)
- [Bug-Catching Contest](#bug-catching-contest)
- [Battle facilities](#battle-facilities)
- [Miscellaneous how-tos](#miscellaneous-how-tos)
- [Easter eggs and trivia](#easter-eggs-and-trivia)


## List of to-do lists

> `#general`
> 2020-10-06 13:25 UTC
>
> Rangi: \[…\] There are a lot of such things that anyone could contribute to: you could PM me, collaborate on a wiki page \[this wiki\] or Google Doc, whatever. I'll of course add you to the credits. =)

- [The issue page of the repo](https://github.com/Rangi42/polishedcrystal/issues), including to-dos and known issues coding-wise
- [TODO.md](https://github.com/Rangi42/polishedcrystal/blob/master/TODO.md): the devs' to-do list with their plans and suggestions
- [Commented-out "TODO"s in the source code](https://github.com/Rangi42/polishedcrystal/search?q=todo&type=code) (via GitHub's search function)


## Updating

`v3.0.0-beta` gets frequent updates (hence beta!); with some additional steps, you can keep your save `.sav` compatible with the latest build `.gbc`. You don't have to do it for every update, though; you'll want to maybe every quarter of the year.


### Save patcher

Some updates of `v3.0.0-beta` are major enough to come with restructuring; Polished has introduced a *save patcher* `.bsp`, listed among [the latest build release](https://github.com/Rangi42/polishedcrystal/releases), since [the "New Box" major update](https://github.com/Rangi42/polishedcrystal/commit/6303b29258b72c19faa72e23d3380220d1d12daa) went live on 2021-03-20. The patcher can upgrade `v3.0.0-beta` save files since around Nov. 2019. (Early/Mid 2019 is not officially supported but might as well work.) BSP patchers require a patcher tool, e.g. [Prism's](http://pokemonprism.com/patcher.html).

[The BSP directory of the repository](https://github.com/Rangi42/polishedcrystal/tree/master/tools/bsp) is self-explanatory and contains a stand-alone tool of `.htm` and `.js` available when cloned, and also links BSP-dev's patcher-tool webpage.


### Updating steps

1. Save in-game in a Poké Center or Goldenrod PCC (but NOT at the upper floor), which is a "safe" zone for save patching
    - Preferably near the exit, to go out immediately
1. As a fail-safe, keep a copy of your `.gbc`, `.sav`, and `.rtc` somewhere else
1. Grab the latest `.gbc` and `.bsp`
1. Open a BSP patcher tool and patch your `.sav` with the `.bsp`
    - If the `.sav` is already compatible, the patcher tool will show as such
1. Make sure that the latest `.gbc` and the patched `.sav` have replaced the old counterparts and that your `.gbc`, `.sav`, and `.rtc` are all named the same
1. Play the game and get out of Poké Center immediately to let it re-calc everything right
1. Make sure that your Pokémon in your party and box back in Poké Center are safe and sound
    - An update concerning crucial Pokémon data would force you to deposit and draw each of your Pokémon in your party to get them right
1. Save in-game


## Searching on GitHub

[FAQ lists](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#is-there-documentation-for-all-the-pok%C3%A9mon-items-moves-etc) most of the data you'll want to know, but you might as well want to look something up in the source code by yourself, e.g. items, trainers, flags, and procedures such as ifs and thens. GitHub's search functions come in handy for that purpose in your browser. Note that mobile browsers might put them in the toggle menu.

To search through the source code with…

- Code strings: Go to the search box, which performs a case-insensitive search. You might also want to add `extension:asm` qualifier to narrow the results.
- File names: Press the "Go to file" button to open the file finder. You can also use `filename:` qualifier in the search box.

The search-box results will only show you snippets. (See also [GitHub's help page on searching](https://docs.github.com/github/searching-for-information-on-github).) You might as well open the link to have the page display the code lines for you to read through.

Polished follows [pokecrystal's style guide for coding](https://github.com/pret/pokecrystal/blob/master/STYLE.md), e.g. constants in SCREAMING_SNAKE_CASE and labels in PascalCase. 

Command line users can `grep` (or `git grep`), of course.


### Search examples

- The search box: `ice_stone` (or `ice stone`, a space in-between) ➡️  maps with the item(s), etc.
- The file finder: `ice_stone` (or `icestone`, no other symbols in-between) ➡️ `ice_stone.png`, etc.


## Move mergers and renames

*Main article: [FAQ § I don't recognize this move, what is it?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#i-dont-recognize-this-move-what-is-it)*

Polished has replaced some moves with the ones from later Generations to implement them. Some of the replaced moves gave way by getting *merged* into another, and some of the mergers come with *renaming*. Those moves let [the move animation engine](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm) handle theirs appropriately.

- Fury Swipes turns into "[Fury Strikes](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm#L2196)" to merge Fury Attack.
- Soft-Boiled turns into "[Fresh Snack](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm#L5812)" to merge Milk Drink.
- Morning Sun turns into "[HealingLight](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/move_effects/healinglight.asm)" to merge Synthesis and Moonlight and gets its healing amount independent from the time of the day.
- [Defense Curl merges](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm#L2228) Withdraw and Harden.


## EVs

Polished uses EVs with a maximum of 252 points for each of the six stats *without* limits to the total points. (It's a hybrid of the vanilla Stat Exp. and the modern EVs; it also serves to save some space code-wise!) You can now max out all the EVs of a Pokémon in Polished. Each species has its EV-yield data defined as in the modern game mechanics.


### EV grinding

Polished has the Power items and, as an exclusive QoL update, lets their EV boost apply to the Exp. Share holders as well. One of the Power items and five Exp. Shares can drive you the fastest. EV grinding won't be mandatory in a regular playthrough but should be for [Polished Battle Tower](#battle-facilities) challenges.


### Best EV training spot for each stat

* **HP:** Swim in the water behind the counter in Cliff Edge Gate and you'll only find Wooper and Quagsire who give HP EVs.
* **Attack:** In Ruins of Alph the Unown give EVs in both attack and special attack.
* **Defense:** Swim in the small pond in Celadon City and you'll only find Grimer and Muk, who give defense EVs. Alternatively you can look for wild pokemon in Victory Road, as most pokemon there give defense EVs. If you pick the second option you might want to have a pokemon with multi-hit moves or the ability Mold Breaker, since many pokemon in Victory Road have the ability Sturdy.
* **Special Attack:** In Ruins of Alph the Unown give EVs in both attack and special attack.
* **Special Defense:** Swim in the water in either New Bark Town, Cherrygroove City or Olivine Port, and you'll only find Tentacool and Tentacruel who give special defense EVs.
* **Speed:** Swim in the water in Blackthorn City and you'll only find Magikarp who give speed EVs.
Alternatively you can fish using Old Rod or Good Rod inside most towns, you'll only find Magikarp and Poliwag who both give speed EVs.


## Hidden Ability

Note: [The Ability Patch](https://bulbapedia.bulbagarden.net/wiki/Ability_Patch) has been effective, implemented as a Battle Tower reward. The game mechanics described below may change in future.

With [the Abilities option](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#what-are-the-options-at-the-start-of-a-new-game) turned on, an individual Pokémon in Polished can have a Hidden Ability as well. The game exclusively handles the HA as follows:

- There's *always* a [5% chance](https://github.com/Rangi42/polishedcrystal/blob/master/engine/pokemon/move_mon.asm#L295) (as of Jan. 2021) of getting a Pokémon with a HA. The general ratio comes with `A1 : A2 : HA = 47.5% : 47.5% : 5%`.
- Pokémon [spawning in a Hidden Grotto](https://github.com/Rangi42/polishedcrystal/blob/master/engine/pokemon/move_mon.asm#L295) and [hatching from an Odd Egg](https://github.com/Rangi42/polishedcrystal/blob/master/data/events/odd_eggs.asm) are guaranteed to have a HA.
- In [breeding](https://github.com/Rangi42/polishedcrystal/blob/master/engine/events/daycare.asm), if either of the parents is holding an Ability Capsule ("Ability Cap" in Polished), the baby has a 25% chance of having a HA; if both are holding, 50%. An Egg checks this first.
    - If the Ability isn't determined, the baby has a 60% chance of inheriting the Ability of the female (or non-Ditto) parent. The rest follows the general ratio.
    - Example 1.) Both parents are holding an AC, and the female has an HA. The baby has a total chance of having an HA by `50% + 50% * (60% + 40% * 5%) = 81%`.


## Breeding

Breeding in Polished is based on the Gen. VII game mechanics, barring [PC's Hidden Ability features](#hidden-ability).

Here are some general tips as in the MSGs:

- Make the most of inheritances in this order: Egg Moves; Ability; Nature with an Everstone; and perfect IVs with a Destiny Knot and a 6IV Ditto. The perfect Ditto of Polished Mr. PKMN is waiting for you to enjoy breeding!
- Speed up the hatching process with Flame Body or Magma Armor. ~~or your emu's fast-forward :P~~
- [The Masuda method](https://bulbapedia.bulbagarden.net/wiki/Masuda_method) [works](https://github.com/Rangi42/polishedcrystal/blob/master/engine/events/daycare.asm#L977): Polished takes all the OTIDs different from yours as coming from different languages. (In other words, the Gen. II Shiny breeding of 1/64 chance is no longer effective with the Shininess now irrelevant to IVs.)


## Color variations

*Main article: [FAQ § My Pokémon is a different color, is it shiny?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#my-pok%C3%A9mon-is-a-different-color-is-it-shiny)*

Quite a few players forget about the `IVs vary color` option they've turned on among [the preferences at the start of a new game](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#what-are-the-options-at-the-start-of-a-new-game). With that, [the IVs\* make subtle color variations](https://github.com/Rangi42/polishedcrystal/blob/master/engine/gfx/vary_colors.asm) for both Shiny and non-Shiny Pokémon, while the highest IV spread causes no changes. It has a complicated calculation so that players can't predict IVs from the tints and shades.

\* Polished gives an "IV" of 0–15 for each of the six stats. (It's a hybrid of the vanilla DVs and the modern IVs.)

As for Shininess, a Shiny Pokémon in Polished comes with a colored star-shaped icon as in FRLG and later.


## Regional Forms

Polished has been implementing Regional Forms (RFs), and [that's WIP as of Mar. 2021](https://github.com/Rangi42/polishedcrystal/issues/453).

[The form table](https://github.com/Rangi42/polishedcrystal/blob/master/data/pokemon/variant_forms.asm) (major spoilers there!) has two sections: `CosmeticSpeciesAndFormTable` and `VariantSpeciesAndFormTable`. Polished has also turned [the Red Gyarados](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#why-is-shiny-gyarados-gold-is-the-red-gyarados-shiny) from the Shiny variant into an independent form; that's why it's red without Shiny animations or icons, while "Shiny" Red Gyarados is still red as well.

Note also:
- The signature moves and Abilities don't necessarily come along due to technical limitations.
- Some of the RFs have their animations undefined, i.e. their `anim0` and `anim1` in [the GFX directory](https://github.com/Rangi42/polishedcrystal/tree/master/gfx/pokemon) being empty. See the directory for details.


### Available from wild encounters

- Alolan Sandshrew & Sandslash
- Alolan Vulpix & Ninetales
- Alolan Graveler
- Alolan Diglett & Dugtrio

You can evolve and breed 'em all. The Ice Stone is available for those two icy species.

[The wild encounter tables](https://github.com/Rangi42/polishedcrystal/tree/master/data/wild) define which form to appear. An area may give more than one forms of the same species in this way, e.g. both Kantonian and Alolan Graveler in Rock Tunnel. (The forms in wild encounters [used to be area-specific as defined in the core engine](https://github.com/Rangi42/polishedcrystal/commit/e1336d94abce6a2206146f7d8bd994c8e2103cd0#diff-8f38534eee3d418694a7c1e975ea0f91d93a20eb233c981138422c6abc6f9b06) with some areas assigned as such.)


### Available via evolutions

- Alolan Raichu
- Alolan Exeggutor
- Alolan Marowak

Polished has added an evolution item named "Odd Souvenir" for those branched evolutions in post-game. It looks much like the Strange Souvenir from Alola.


### Data in

- Alolan Ratatta & Raticate
- Alolan Meowth & Persian
- Galarian Ponyta & Rapidash
- Galarian Slowpoke, Slowbro & Slowking
- Alolan Grimer & Muk
- Galarian Weezing
- Galarian Articuno, Zapdos & Moltres

These species have been implemented but haven't got their encounters/gifts defined yet. This means that your opponents may have them and that you can grind [Wonder Trades](#wonder-trade) for getting the non-Legendaries of them. ~~or cheat for them :P~~


### No data

- Galarian Meowth
- Galarian Farfetch'd
- Galarian Mr. Mime
- Galarian Corsola

Polished has [no rooms for their evolutions at the moment](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#i-want-the-missing-pok%C3%A9mon-back), and it'll need another major update.


## Wonder Trade

Polished [imitates](https://github.com/Rangi42/polishedcrystal/blob/master/engine/events/wonder_trade.asm) Wonder Trade, a Gen. VI–VII online feature, in an offline gameplay. You trade a Pokémon through a machine at the PokéCom Center in Goldenrod, and the game loads its level and returns a random Pokémon of the same level that meets conditions of [the level range](https://github.com/Rangi42/polishedcrystal/blob/master/data/pokemon/valid_levels.asm) and [the form](https://github.com/Rangi42/polishedcrystal/blob/master/data/pokemon/valid_variants.asm). Unlike the MSG counterparts, the machine also accepts an Egg and then sends you another Egg. The level range table tells that WT doesn't give the Legendaries or Unown, or Eggs for non-Egg deposits.


## Headbutting

The Headbutt trees in Polished can now give you Silver and Gold Leaves as well as wild encounters, the items you'll pay to the Move Tutors and Relearner or sell for cash.

Headbutt is itself a Tutor Move in Ilex Forest and, unlike that in HG/SS, costs a Silver Leaf as with the others—but whoa, the item happens to be hidden just near the Tutor. Some Pokémon learn the move via level-up as well, of course.

Headbutting encounters work in the same way as in vanilla: the rightmost digit of your Trainer ID determines which tree in an area gives rare encounters. See [the Headbutting encounter tables](https://github.com/Rangi42/polishedcrystal/blob/master/data/wild/treemons.asm) and [the Headbutt-tree map index](https://github.com/Rangi42/polishedcrystal/blob/master/data/wild/treemon_maps.asm) to get which area to go grinding, and refer to a Headbutt-tree calculator for vanilla (e.g. [reddit](https://www.reddit.com/r/pokemon/comments/72tbz7/a_tool_for_finding_the_right_headbutt_tree_when/)) to learn which tree to aim.  

Example 1.) Heracross appears in Azalea, but it *doesn't* for the digit of *7*—from the eastmost Headbutt tree to the westmost, {0, 1, 2, 3}, {2, 5, 9, 2}, {9, 1, 2, 4, 6, 8}, {2, 5, 9, 2, 6, 9}.


## Bug-Catching Contest

*TL;DR*: Save before your entry and go for a Lv. 15 Butterfree/Beedrill/Venomoth, a Lv. 14 Scyther/Pinsir, or a no-damage-caught Lv. 16 Venonat to win first place. Quit as soon as you catch one and see if you’re the winner. Soft-reset if you're not. 


### Polished Bug-catching mechanics

- [First-place prizes](https://github.com/Rangi42/polishedcrystal/blob/master/engine/events/specials.asm#L140-L145) are now relevant to times of day.
- [Encounters](https://github.com/Rangi42/polishedcrystal/blob/master/data/wild/bug_contest_mons.asm) can also give Venomoth and Yanma.
- [The scoring system](https://github.com/Rangi42/polishedcrystal/blob/master/engine/events/bug_contest/contest.asm#L355) has been slightly updated (described below) with the IV bonus more intuitive than [bitwise calculations in vanilla](https://bulbapedia.bulbagarden.net/wiki/Bug-Catching_Contest#Scoring).

### Bug-Catching Scoring

Score = BasePoints + Bonuses, where:

- BasePoints = 4 * MaxHP + Atk + Def + SpAtk + SpDef + Spe (actual values; make sure to count the base-stats buffs in Polished!)
- IV Bonus: +6 for each 8+ IV
- Remaining HP Bonus: + floor ( RemainingHP / 8 )
- Item Bonus: +1 for a held item


## Battle facilities

Polished has two end-game battle facilities located at each of the port cities.

### Battle Tower

Polished Battle Tower has replaced the vanilla counterpart west of Olivine. The game has a roster of [four tiers](https://github.com/Rangi42/polishedcrystal/blob/master/data/battle_tower/parties.asm), and your win streaks will make opponents stronger [in accordance with the tiers](https://github.com/Rangi42/polishedcrystal/blob/master/data/battle_tower/tiers.asm).

### Battle Factory

Polished Battle Factory has arrived at the then construction site at Vermilion. It's based on the HG/SS counterpart. (See [the update document](https://github.com/Rangi42/polishedcrystal/pull/611) for details mechanics-wise.) The game gives rental Pokémon from the BT roster (i.e. polished!) in line with the difficulty level. 


## Miscellaneous how-tos

- Reset the clock: Down + B at the title screen.
- Reset the initial options: Left + B at the title screen.


## Easter eggs and trivia

- Among the exclusive buffs on the learnsets, [Eevee](https://github.com/Rangi42/polishedcrystal/blob/master/data/pokemon/base_stats/eevee.asm) has taken a Tutor move that its evolutions can't be taught. It was a "Prism Tutor move" for Eevee.