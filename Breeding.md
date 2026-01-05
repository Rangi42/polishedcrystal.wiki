Happy breeding!


## Notable Mechanics

*Main database: [`breeding.asm`](../blob/master/engine/pokemon/breeding.asm), [`daycare.asm`](../blob/master/engine/events/daycare.asm), [`egg_moves.asm`](../blob/master/data/pokemon/egg_moves.asm)*

*See also: [[Modifications]], [[Pokémon Learnsets|Pokemon Learnsets]]*

- Egg Groups and Egg Moves
  - See per-species pages under [[Pokémon Learnsets|Pokemon Learnsets]] for details.
  - The male parent passes Egg Moves to the offspring first, then the female.
- Mr. PKMN will now exchange your Red Scale with a perfect-IV (6IV) Shiny Ditto.
- Forms are now inheritable:
  - If the parents are the same species with different forms, either of the two will pass its form to their offspring (50% chance each).
  - Otherwise the female (or non-Ditto) parent will pass its form.
  - The Everstone no longer affects forms.
- The caught Poké Ball is also inheritable in the same way.
- The Everstone for passing Nature, the Power items for the corresponding IVs, and the Destiny Knot for five IVs instead of three are all available.
- [The Masuda method](https://bulbapedia.bulbagarden.net/wiki/Masuda_method) is also available for Shiny breeding. It's now triggered by a couple of different OTIDs, instead of different languages.\*
  - Since Shininess is [[independent from IVs|IVs and EVs]] as in Gen. III+, parents' Shininess has no impact on their offspring.
- The [Mirror Herb for Egg Move transfers](https://bulbapedia.bulbagarden.net/wiki/Mirror_Herb#Outside_of_battle) between the parents is applicable, but a transfer now occurs with a 1/256 chance for each step by the player while the parents are left in the Day Care. To transfer egg moves to a Pokémon:
    1. Ensure you have empty move slots (the move deleter is in Blackthorn City).
    2. Give the inheritor a Mirror Herb (able to be purchased from Goldenrod Harbor).
    3. Choose another Pokémon that has the egg move you want to pass. They do not need to be able to breed offspring with the inheritor, so this Pokémon can have any gender or egg group.
    4. Put both Pokémon in the daycare.
    5. Each time you take a step there is a 1/256 chance for the move transfer to occur.
- The Ability Capsule and the Ability Patch are now effective when held by parents, giving a 25% chance of producing Hidden Ability offspring for each parent holding one.
- After the held-item check above, the female (or non-Ditto) parent now has a 60% chance of passing its Ability, no matter which Ability it is.
- The Oval Charm now doubles the speed of hatching an Egg as do Flame Body and Magma Armor. While the Abilities don't stack with each other, they do with the Oval Charm.
- Nidoran-F has an equal chance of having Nidoran-F or Nidoran-M as her offspring.
- Nidorina and Nidoqueen can now breed as part of the Monster/Field Group.\**

\* Online features for Polished have been suggested, which may lead to further modification on the in-game Masuda Method.

\** Ever since the debut of breeding feature in the canon, Nidoran-F has been able to give birth to both Nidorans while Nidorina and Nidoqueen has belonged to the No Eggs Discovered Group. Nidorina's loss of its breeding capacity was even designed in Gen. I days (or before breeding was a thing), as described in the lore chapter of the Japanese semi-official book [*Pocket Monster Zukan*](https://bulbapedia.bulbagarden.net/wiki/Pocket_Monsters_Encyclopedia) (1996, Aspect Corp.) — one of the oldest Pokémon guidebooks supervised by Ishihara, co-written by the then Game Freak publication department chief Tomisawa with GF's direct-feed data, and published five weeks after the Japanese Red/Green release.


## Efficient Breeding

Spend Ability Capsules/Patches, Bottle Caps, and Mint Leaves wisely.

If you (have to) decide on manual breeding, here's the traditional method, though the Mirror Herb will free you from the Egg Move part:

0. Groundwork:
    1. Get a Pokémon with Synchronize for each of the good Natures
        - Abra comes in handy at Goldenrod Game Corner
        - You'll at least want Jolly, Timid, Adamant, Modest, Bold, Impish, Calm, and Careful
    1. Get a Pokémon with Flame Body or Magma Armor
    1. Get a parent of the desired Nature with the help of the corresponding Synchronizer
        - If you can't for a reason (e.g. your Starter), consider catching a Ditto of the desired Nature instead
    1. Find out Egg Moves you want and get a male parent who learns the desired moves
1. Begin breeding while making the most of inheritances, preferably in the following order with the parent(s) to be replaced as needed:
    1. Nature with an Everstone + Egg Moves
    1. Ability
    1. and IVs with a Destiny Knot and a 6IV Ditto (Mr. PKMN's Ditto will also turn on the modded Masuda method for Shiny breeding!)
1. Hatch Eggs while speeding it up with Flame Body or Magma Armor
1. Keep breeding with a 4IV parent and the 6IV Ditto

Props to vanilla breeders for the knowledge