*TL;DR*: Save before your entry and go for a Lv. 15 Butterfree / Beedrill / Venomoth, a Lv. 14 Scyther / Pinsir, or a no-damage-caught Lv. 16 Venonat to win first place. Quit as soon as you catch one and see if you’re the winner. Soft-reset if you're not. 


## Polished mechanics

- [First-place prizes](../blob/master/engine/events/specials.asm#L140-L145) are now relevant to times of day.
  - Rewards are based on the current time of day.
  - Morning - Dawn Stone
  - Day - Sun Stone
  - Evening - Dusk Stone
  - Night - Moon Stone
- [Encounters](../blob/master/data/wild/bug_contest_mons.asm) can also give Venomoth and Yanma.
- [The scoring system](../blob/master/engine/events/bug_contest/contest.asm#L355) has been slightly updated (described below) with the IV bonus more intuitive than [bitwise calculations in vanilla](https://bulbapedia.bulbagarden.net/wiki/Bug-Catching_Contest#Scoring).


## Scoring

Score = BasePoints + Bonuses, where:

- BasePoints = 4 * MaxHP + Atk + Def + SpAtk + SpDef + Spe (actual stats; make sure to count the Polished base-stats buffs!)
- IV Bonus: +6 for each 8+ IV
- Remaining HP Bonus: + floor ( RemainingHP / 8 )
- Item Bonus: +1 for a held item