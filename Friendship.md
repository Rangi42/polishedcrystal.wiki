From LGPE and Gen. VIII onwards, **Friendship** (commonly referred to as **Happiness**, as used in Polished Crystal's code) has merged **Affection**. Polished Crystal reflects the latest mechanics while also retaining the Gen. II flavour, resulting in a hybrid style. The Affection bonuses can be turned on/off in the [gameplay preferences](../blob/master/FAQ.md#what-are-the-options-at-the-start-of-a-new-game).


## General Mechanics

*See also: [`pokemon_data_constants.asm`](../blob/master/constants/pokemon_data_constants.asm), [`effect_commands.asm`](../blob/master/engine/battle/effect_commands.asm), [`happiness_changes.asm`](../blob/master/data/events/happiness_changes.asm), [`happiness_probabilities.asm`](../blob/master/data/events/happiness_probabilities.asm)*

- As in Gen. II, all Pokémon have the base 70 Friendship, and all hatched Pokémon 120.
- Those caught in a Friend Ball come with 150 Friendship as in Gen. VIII+.
- The Friendship evolution requires 160 Friendship as in Gen. VIII+.
- Return's base power now maxes out (102) at 160 Friendship.
- The Affection bonuses have three stages as in Gen. VIII+: 180+, 220+, and 255 (max).
- Friendship gains have been overhauled, mainly based on Gen. IX. Common methods stops boosting Friendship after 160.
- The TM/HM method is still available. Thanks to the infinite TMs, most Pokémon can easily reach 160 Friendship.
- Groomers' services are now fair, unlike the vanilla Gen. II.


## List of Friendship Increase and Decrease


| Category | Event                                           | 0–99  | 100–159 | 160–  | (ID) |
| -------- | ----------------------------------------------- | :---: | :-----: | :---: | ---- |
| Battle   | Level-up                                        |  +3   |   +2    |  +0   | #1   |
| Battle   | Level-up at met location                        |  +6   |   +4    |  +0   | #20  |
| Battle   | Battle against Gym Leader etc.                  |  +5   |   +3    |  +0   | #5   |
| Battle   | Faint                                           |  -1   |   -1    |  -1   | #7   |
| Battle   | Faint against a opponent<br>30+ levels stronger |  -5   |   -5    |  -10  | #9   |
| Field    | Poison survival with 1 HP                       |  -5   |   -5    |  -10  | #8   |
| Field    | 256 steps                                       |  +2   |   +1    |  +0   | #23  |
| Item     | Vitamin                                         |  +3   |   +1    |  +0   | #2   |
| Item     | X Item                                          |  +1   |   +1    |  +0   | #3   |
| Item     | EV-lowering Berry                               |  +10  |   +5    |  +0   | #4   |
| Item     | TM/HM                                           |  +1   |   +1    |  +0   | #6   |
| Item     | Herbal: Heal/Energy Powder                      |  -5   |   -5    |  -10  | #16  |
| Item     | Herbal: Energy Root                             |  -10  |   -10   |  -15  | #17  |
| Item     | Herbal: Revival Herb                            |  -15  |   -15   |  -20  | #18  |
| NPC      | Haircut: the younger, 60%                       |  +4   |   +4    |  +4   | #10  |
| NPC      | Haircut: the younger, 10%                       |  +8   |   +8    |  +8   | #11  |
| NPC      | Haircut: the younger, 30%                       |  +16  |   +16   |  +16  | #12  |
| NPC      | Haircut: the elder, 30%                         |  +8   |   +8    |  +8   | #13  |
| NPC      | Haircut: the elder, 20%                         |  +16  |   +16   |  +16  | #14  |
| NPC      | Haircut: the elder, 50%                         |  +32  |   +32   |  +32  | #15  |
| NPC      | Daisy's Grooming                                |  +3   |   +3    |  +1   | #19  |
| NPC      | Photograph                                      |  +5   |   +3    |  +2   | #21  |
| NPC      | Shrine Blessing                                 |  +5   |   +3    |  +2   | #22  |


## List of Affection Bonuses

* Affection threshold 1 (180-219): 10% to endure attacks
* Affection threshold 2 (220-254): 15% to endure attacks, 20% to heal a status problem at the end of the turn
* Affection threshold 3 (255): 20% to endure attacks, 20% to heal a status problem at the end of the turn, 10% to evade attacks, doubled critical hit ratio