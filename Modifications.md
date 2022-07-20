A number of modifications have been made to [Pokémon stats](#Pokémon-stats), [moves](#moves), and [species availability](#species-availability) due to storage space. Some changes are exclusive to the Modified version of Polished Crystal while the others apply to both the Faithful and Modified versions.

- Moves and Pokémon types are updated to match Gen. VI, VII and VIII with a few more changes on top of that in the Modified version.
- Pokémon species and moves are both limited to one byte (or 8 bits) each: 254 species and 255 moves.
  - #0 (`$00`) and #255 (`$ff`) are special cases and normally unavailable, but the game has enabled the latter to serve as the Egg and Struggle, respectively.
  - The "9-bit species" project is [planned](../blob/master/FAQ.md#i-want-the-missing-pok%C3%A9mon-back), and a "10-bit move" project has been suggested; these will take time.
    - The [`9bit` branch](../tree/9bit) has begun for the former with adding back the replaced species.
- See also [the list of "Faithful" conditionals in the code](../search?q=DEF+FAITHFUL) (via GitHub's search).


## Contents

- [Pokémon Stats](#Pokémon-stats)
- [Moves](#moves)
- [Battle Mechanics](#battle-mechanics)
- [Species Availability](#species-availability)
- [Overworld Effects](#overworld-effects)
- [Other Game Mechanics](#other-game-mechanics)
- [Trivia](#trivia)


## Pokémon Stats

The base stats have been updated to match later Gens. The Modified version has additional stat increases to make Pokémon such as Farfetch'd more viable.

- Full table of each Pokemon's [[types, stats and Abilities|Pokemon Types, Stats, and Abilities]]
- Full list in the code at the [`base_stats` directory](../tree/master/data/pokemon/base_stats)


### Hidden Abilities

An individual Pokémon can have a Hidden Ability as in Gen. V+, and the game has some additional features.

- General encounters have a 5% chance of Hidden Ability. ([`move_mon.asm`](../blob/master/engine/pokemon/move_mon.asm))
  - The general ratio comes with `A1 : A2 : HA = 47.5% : 47.5% : 5%`.
  - The stat screen now displays the number of Ability with its name: `1`, `2`, `H`.
- Those spawning in a Hidden Grotto and hatching from an Odd Egg are guaranteed to have their Hidden Ability. ([`move_mon.asm`](../blob/master/engine/pokemon/move_mon.asm), [`odd_eggs.asm`](../blob/master/data/events/odd_eggs.asm))
- Those from [[Wonder Trade]] have a 1/3 chance of Hidden Ability. ([`wonder_trade.asm`](../blob/master/engine/events/wonder_trade.asm))
- The Ability Capsule (`Ability Cap`) held by parents on [[breeding]] now gives a 25% chance of their Hidden-Ability offspring for each parent holding it. ([`daycare.asm`](../blob/master/engine/events/daycare.asm))
  - The female (or non-Ditto) parent now has a 60% chance of passing its Ability down to its offspring after the Ability-Capsule check, no matter which Ability that is.
  - These mods max out the total chance of Hidden-Ability offspring at 81%. (`= 25% * 2 + 50% * (60% + 40% * 5%)`)  
- The Ability Patch is available as a [[Battle Tower|Battle Facilities#Battle Tower]] reward.

*Note: The mods onto general encounters and breeding are subject to change due to the Ability Patch's debut.*


### Custom Shiny Coloration

*Not to be confused with the `IVs vary color` option for the [[IVs|IVs and EVs#IVs]]*

The game has given some Shiny Pokémon new color: blue Pikachu, sky-blue Dragonite, and more.

The Red Gyarados in the Lake of Rage is now a [[special form|Regional Forms]] instead of Shiny Pokémon. Shiny Gyarados is now gold as is its pre-evolution, while "Shiny Red Gyarados" remains red.


### Caught Ball

The Poké Balls now have `Use` option in the item menu to change the ball of a Pokémon in your party. The old ball will be discarded. Enjoy your fashion any time!


## Moves

Due to the storage limits, about 30% of the moves have been replaced and a few merged together.

- Full list at [`moves.asm`](../blob/master/data/moves/moves.asm)
- Full list of the [[learnsets|Pokemon Learnsets]]
- A [picture](https://cdn.discordapp.com/attachments/332698009060114434/754778965410971729/moves.png) of the move list table by attributes is also available.

Some of the new moves have their [name](../blob/master/data/moves/names.asm) shortened a bit due to the character limits; e.g. Dazzling Gleam >> `DazzlinGleam`.


### Explicit Mergers and Renames

*Main article: [FAQ § I don't recognize this move, what is it?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#i-dont-recognize-this-move-what-is-it)*

Four moves below have merged others explicitly, and three of them have been renamed for more accurate descriptions. The game's [move animation engine](../blob/master/engine/battle/effect_commands.asm) can now play different animations for the same move depending on the conditions to preserve the original moves' appearance. For example, Chansey's Fresh Snack looks like Soft-Boiled, while Miltank's looks like Milk Drink; Defense Curl has the animation of Withdraw for Squirtle, and of Harden for Geodude.

|   # | Original     | Renamed to      | Merging              | Animation alts |
|----:|--------------|-----------------|----------------------|----------------|
| 111 | Defense Curl | ---             | Harden, Withdraw     | [Harden / Withdraw for the original users](../blob/master/data/pokemon/withdraw_harden_users.asm) |
| 135 | Soft-Boiled  | *Fresh Snack*   | Milk Drink           | Milk Drink for Miltank |
| 154 | Fury Swipes  | *Fury Strikes*  | Fury Attack          | [Fury Attack for the original users](../blob/master/data/pokemon/fury_attack_users.asm) |
| 234 | Morning Sun  | *Healing Light* | Synthesis, Moonlight | [Synthesis for Grass types; <br> Moonlight at night; <br> Morning Sun otherwise](../blob/master/engine/battle/move_effects/healinglight.asm) |

In addition, Healing Light's healing amount is now independent from the time of day.


### Common Learnset Consolidations

The 255-move limits result in many changes on the learnsets, which are based on Gen. VII. There are some implicit mergers on top of the explicit four. Below are common replacements, though they aren't universal due to the balancing:

- Pound &#8594; Tackle
- Tail Whip &#8594; Leer
- Bind, Constrict &#8594; Wrap
- Sand Attack &#8594; Mud-Slap
- Detect &#8594; Protect
- Spider Web &#8594; Mean Look
- Flail &#8594; Reversal
- Heal Pulse, Aqua Ring, etc &#8594; Recover and similar
- Superpower, Hammer Arm &#8594; Close Combat
- Jump Kick &#8594; High Jump Kick


### Later Gen. Moves

Newer moves have replaced older ones. These apply to both the Modified and Faithful version, barring Brick Break.

|   # | Old           | New             |
|----:|---------------|-----------------|
|   1 | Pound         | Acrobatics      |
|   4 | Comet Punch   | Aereal Ace      |
|   5 | Mega Punch    | Dragon Claw     |
|  11 | Vicegrip      | X-Scissor       |
|  12 | Guillotine    | Night Slash     |
|  13 | Razor Wind    | Air Slash       |
|  18 | Whirlwind     | Sucker Punch    |
|  20 | Bind          | Dazzling Gleam  |
|  21 | Slam          | Volt Switch     |
|  25 | Mega Kick     | Flare Blitz     |
|  26 | Jump Kick     | Stone Edge      |
|  27 | Rolling Kick  | Focus Blast     |
|  28 | Sand Attack   | Toxic Spikes    |
|  31 | (Fury Attack) | Trick           |
|  32 | Horn Drill    | Hex             |
|  39 | Tail Whip     | Hail            |
|  41 | Twineedle     | U-Turn          |
|  54 | Mist          | Calm Mind       |
|  66 | Submission    | Close Combat    |
|  90 | Fissure       | Avalanche       |
|  96 | Meditate      | Hone Claws      |
| 102 | Mimic         | Dragon Pulse    |
| 106 | (Harden)      | Rock Blast      |
| 110 | (Withdraw)    | Aqua Tail       |
| 117 | Bide          | Flash Cannon    |
| 119 | Mirror Move   | Scald           |
| 120 | Selfdestruct  | Trick Room      |
| 121 | Egg Bomb      | Skill Swap      |
| 123 | Smog          | Gunk Shot       |
| 124 | Sludge        | Venoshock       |
| 125 | Bone Club     | Earth Power     |
| 128 | Clamp         | Icicle Crash    |
| 130 | Skull Bash    | Iron Head       |
| 131 | Spike Cannon  | Icicle Spear    |
| 132 | Constrict     | Bulldoze        |
| 134 | Kinesis       | Roost           |
| 139 | Poison Gas    | Poison Jab      |
| 140 | Barrage       | Bullet Punch    |
| 142 | Lovely Kiss   | Draining Kiss   |
| 143 | Sky Attack    | Brave Bird      |
| 145 | Bubble        | Water Pulse     |
| 149 | Psywave       | Extrasensory    |
| 151 | Acid Armor    | Dragon Dance    |
| 159 | Sharpen       | Bulk Up         |
| 165 | (Struggle)    | Giga Impact     |
| 167 | Triple Kick   | Drain Punch     |
| 169 | Spider Web    | Will-O-Wisp     |
| 170 | Mind Reader   | Zen Headbutt    |
| 171 | Nightmare     | Façade          |
| 172 | Flame Wheel   | Flame Charge    |
| 173 | Snore         | Hyper Voice     |
| 175 | Flail         | Gyro Ball       |
| 176 | Conversion2   | Energy Ball     |
| 178 | Cotton Spore  | Seed Bomb       |
| 180 | Spite         | Astonish        |
| 181 | Powder Snow   | Ice Shard       |
| 197 | Detect        | Power Gem       |
| 198 | Bone Rush     | Wild Charge     |
| 199 | Lock-On       | Power Whip      |
| 208 | (Milk Drink)  | Shell Smash     |
| 210 | Fury Cutter   | Bug Bite        |
| 217 | Present       | Psystrike       |
| 218 | Frustration   | Bug Buzz        |
| 230 | Sweet Scent   | Shadow Claw     |
| 233 | Vital Throw   | Aura Sphere     |
| 235 | (Synthesis)   | Hurricane       |
| 236 | (Moonlight)   | Knock Off       |
| 239 | Twister       | Aqua Jet        |
| 244 | Psych Up      | Nasty Plot      |
| 249 | Rock Smash    | Brick Break\*   |
| 251 | Beat Up       | Dark Pulse      |
| 252 | ---           | Moonblast       |
| 253 | ---           | Play Rough      |
| 254 | ---           | Disarming Voice |
| 255 | ---           | (Struggle)      |

\* Only on Modified


### Move Changes on Modified

Canon updates from newer Gens. are excluded here.

|   # | Move           | Mods                                                                             |
|----:|----------------|----------------------------------------------------------------------------------|
|  15 | Cut            | BP: 50 &#8594; 60 <br> Type: Normal &#8594; Steel <br> Acc.: 95% &#8594; 100%    |
|  19 | Fly            | Acc. : 95% &#8594; 100%                                                          |
|  36 | Take Down      | Acc.: 85% &#8594; 100% <br> PP: 20 &#8594; 15                                    |
|  47 | Sing           | Acc.: 55% &#8594; 75%                                                            |
|  48 | Supersonic     | Acc.: 55% &#8594; 65%                                                            |
|  70 | Strength       | Type: Normal &#8594; Fighting                                                    |
|  83 | Fire Spin      | BP: 35 &#8594; 40 <br> Acc.: 85% &#8594; 90%                                     |
|  91 | Dig            | BP: 80 &#8594; 90                                                                |
| 118 | Metronome      | Type: Normal &#8594; ??? <br> PP: 10 &#8594; 20                                  |
| 152 | Crabhammer     | Acc.: 90% &#8594; 95%                                                            |
| 154 | *Fury Strikes* | BP: 18 &#8594; 20 <br> Acc.: 80% &#8594; 85%                                     |
| 190 | Octazooka      | BP: 65 &#8594; 75 <br> Acc.: 85% &#8594; 95% <br> Effect chance: 50% &#8594; 30% |
| 220 | Pain Split     | Type: Normal &#8594; Ghost                                                       |
| 229 | Rapid Spin     | PP: 40 &#8594; 20                                                                |
| 237 | Hidden Power   | Type: Normal &#8594; ??? <br> Can become Fairy type <br> BP: 60 &#8594; 70       |
| 250 | Whirlpool      | BP: 35 &#8594; 40 <br> Acc.: 85% &#8594; 90%                                     |
| 255 | Struggle       | Type: Normal &#8594; ???                                                         |


## Battle Mechanics

- Only on Modified, the Hail weather now boosts Ice-type Pokémon's Defense.


## Species Availability

The entire Pokédex of 254 Pokémon can be caught in one game. Some Pokémon, like Houndour, Murkrow, and Misdreavus, are available at sensible locations in Johto without having to wait for Kanto. A few Pokémon have been removed due to storage limits, but the planned [9-bit species project](../blob/master/FAQ.md#i-want-the-missing-pok%C3%A9mon-back) will make room for all the original Pokémon.


### Wild Encounters

- Full list of wild encounters in the code at [`wild` directory](../tree/master/data/wild)
- [Evening](#other-game-mechanics) has a 60% chance of giving Day wild encounters and 40% of Night. ([`wildmons.asm`](../blob/master/engine/overworld/wildmons.asm))


### Pokédex Changes

- Added: Leafeon, Glaceon, Sylveon, Togekiss, Weavile, Honchkrow, Mismagius, Electivire, Magmortar, Magnezone, Tangrowth, Rhyperior, Porygon-Z, Yanmega, Gliscor, Mamoswine, and Munchlax.
- Removed: Spearow, Fearow, Lickitung, Goldeen, Seaking, Hoppip, Skiploom, Jumpluff, Aipom, Stantler, Cleffa, Igglybuff, Smoochum, and Delibird.

These changes have also shifted some species:

```diff
  ⋮
  Raticate ; #20
- Spearow
- Fearow
+ Marill
+ Azumarill
  Ekans ; #23
  ⋮
  Hitmonchan ; #107
- Lickitung
  Koffing
  ⋮
  Seadra
- Goldeen
- Seaking
+ Togepi
+ Togetic
+ Togekiss
  Staryu ; #120
  ⋮
  Pichu ; #172
- Cleffa
- Igglybuff
- Togepi
- Togetic
+ Munchlax
+ Magnezone
+ Rhyperior
+ Tangrowth
  Natu ; #177
  ⋮
  Bellosom ; #182
- Marill
- Azumarill
  Sudowoodo
  Politoed
- Hoppip
- Skiploom
- Jumpluff
- Aipom
  Sunkern
  Sunflora
  Yanma
+ Yanmega
  Wooper
  ⋮
  Murkrow
+ Honchkrow
  Slowking
  Misdreavus
+ Mismagius
  Unown
  ⋮
  Gligar
+ Gliscor
  Steelix
  ⋮
  Sneasel
+ Weavile
  Teddiursa
  ⋮
  Swinub
  Piloswine
+ Mamoswine
  Corsola ; #222
  Remoraid
  Octillery ; #224
- Delibird
  Mantine
  ⋮
  Porygon2
+ Porygon-Z
- Stantler
  Smeargle
  Tyrogue
  Hitmontop
- Smoochum 
  Elekid
+ Electivire
  Magby
+ Magmortar
  Miltank ; #241
  ⋮
  Celebi ; #251
- (blank)
+ Leafeon
+ Glaceon
+ Sylveon
  (Egg)
```

### Forms

Alolan and Galarian forms exist in the game. Some are currently in the process of being added, so they cannot be obtained yet.

↪️ [[Regional Forms]]


### Evolutions

- New evolution methods work, like Eevee evolving into Glaceon near Ice Rock, or Yanma evolving into Yanmega when knowing AncientPower.
- Item-trade evolutions (like Seadra holding a Dragon Scale) now evolve by leveling up while holding the item.
- Machoke, Graveler (both Forms), Haunter, and Kadabra now evolve by [having 50 EVs](../blob/master/constants/pokemon_data_constants.asm#L258) in Attack, Defense, Speed, and Special Attack, respectively.
- Magneton evolves into Magnezone near the Lodestone in Rock Tunnel.
- Only on Modified, Flaaffy evolves into Ampharos at Lv. 36 instead of 30.

↪️ [`evos_attacks.asm`](../blob/master/data/pokemon/evos_attacks.asm)


### Roamers

Entei and Raikou roam and, as in later Generations, if they faint uncaught they'll reappear when you beat the Champion. Polished Crystal also allows you to release the caught ones to make them reappear in that way, which serves as a re-roll.


## Overworld Effects

- The Oval Charm now doubles the speed of hatching an Egg as do Flame Body and Magma Armor. While the Abilities don't stack with each other, they do with the Oval Charm.
- Only on Modified, an Amulet Coin held by your lead now boosts the chance of encountering a wild Pokémon holding an item as does Compound Eyes. The two don't stack with each other.


## Other Game Mechanics

- [[IVs and EVs]]
- [[Utilities]], e.g. Bill's grandpa now living in Goldenrod instead of Route 25 for earlier access to Evolution stones
- Time of day now has Evening for the third section, between Day and Night: 5 am - 9 am - 5 pm - 9 pm - 5 am ([`misc_constants.asm`](../blob/master/constants/misc_constants.asm))
- The Shiny icon is now a star as it was from FR/LG to LGP/E. It'll be yellow as in FR/LG when its color is available.
- The Masuda method of Shiny breeding is now triggered by a pair of Pokémon of different OTIDs. ([`daycare.asm`](../blob/master/engine/events/daycare.asm))


## Trivia

- The additional effect of the Amulet Coin on Modified was implemented ahead of the Abilities and remains effective.
- Among the learnset mods, [[Eevee]] has taken a Tutor move that its evolutions can't be taught, namely Earth Power; it was a "Prism Tutor move" for Eevee.
