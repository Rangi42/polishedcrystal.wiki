- Move and Pokémon types are updated to match Gen. VI, VII and VIII with a few more changes on top of that in the Modified version.
- Pokémon species and moves are both limited to one byte (or "8 bits") each: 254 species and 255 moves (due to Eggs and Struggle respectively).
  - The "9-bit species" project is [planned](../blob/master/FAQ.md#i-want-the-missing-pok%C3%A9mon-back), and a "10-bit move" project has been suggested; these will take time.

See also [the list of "Faithful" conditionals in the code](../search?q=DEF+FAITHFUL) (via GitHub's search).


## Pokémon stats

In the Modified version, Pokémon base stat totals have been updated to match later Gens. There are additional stat increases to make Pokémon such as Farfetch'd more viable.

Full list at [the `base_stats` directory](../tree/master/data/pokemon/base_stats)


## Moves

- Full list at [`moves.asm`](../blob/master/data/moves/moves.asm)
- A [picture](https://cdn.discordapp.com/attachments/332698009060114434/754778965410971729/moves.png) of the move list table by attributes is also available.


### Move mergers and renames

*Main article: [FAQ § I don't recognize this move, what is it?](https://github.com/Rangi42/polishedcrystal/blob/master/FAQ.md#i-dont-recognize-this-move-what-is-it)*

Some moves have been *merged* together, so some of the move names are renamed. The game's [move animation engine](https://github.com/Rangi42/polishedcrystal/blob/master/engine/battle/effect_commands.asm) is able to play different animations for the same move depending on the Pokémon.

| Move           | Renamed from | Merged               | Animation |
|----------------|--------------|----------------------|-----------|
| Defense Curl   | ---          | Harden, Withdraw     | [Harden / Withdraw](../blob/master/data/pokemon/withdraw_harden_users.asm) |
| Fury Strikes | Fury Swipes  | Fury Attack          | [Fury Attack](../blob/master/data/pokemon/fury_attack_users.asm) |
| Fresh Snack  | Soft-Boiled  | Milk Drink           | Milk Drink for Miltank |
| [Healing Light](../blob/master/engine/battle/move_effects/healinglight.asm) | Morning Sun  | Synthesis, Moonlight | Synthesis for Grass types; <br> Moonlight at night; <br> Morning Sun otherwise |

Healing Light's healing amount is now independent from the time of day.

Some Pokémon have minor [learnset](#learnsets) changes because similar moves have been removed:

- Mean Look << Spider Web
- Protect << Detect
- Reversal << Flail
- Leer << Tail Whip
- Wrap << Bind, Constrict
- Tackle << Pound


### Later Gen. moves

Polished has implemented newer moves by replacing older ones.

|   # | New             | Old           |
|----:|-----------------|---------------|
|   1 | Acrobatics      | Pound         |
|   4 | Aereal Ace      | Comet Punch   |
|   5 | Dragon Claw     | Mega Punch    |
|  11 | X-Scissor       | Vicegrip      |
|  12 | Night Slash     | Guillotine    |
|  13 | Air Slash       | Razor Wind    |
|  18 | Sucker Punch    | Whirlwind     |
|  20 | Dazzling Gleam  | Bind          |
|  21 | Volt Switch     | Slam          |
|  25 | Flare Blitz     | Mega Kick     |
|  26 | Stone Edge      | Jump Kick     |
|  27 | Focus Blast     | Rolling Kick  |
|  28 | Toxic Spikes    | Sand Attack   |
|  31 | Trick           | (Fury Attack) |
|  32 | Hex             | Horn Drill    |
|  39 | Hail            | Tail Whip     |
|  41 | U-Turn          | Twineedle     |
|  54 | Calm Mind       | Mist          |
|  66 | Close Combat    | Submission    |
|  90 | Avalanche       | Fissure       |
|  96 | Hone Claws      | Meditate      |
| 102 | Dragon Pulse    | Mimic         |
| 106 | Rock Blast      | (Harden)      |
| 110 | Aqua Tail       | (Withdraw)    |
| 117 | Flash Cannon    | Bide          |
| 119 | Scald           | Mirror Move   |
| 120 | Trick Room      | Selfdestruct  |
| 121 | Skill Swap      | Egg Bomb      |
| 123 | Gunk Shot       | Smog          |
| 124 | Venoshock       | Sludge        |
| 125 | Earth Power     | Bone Club     |
| 128 | Icicle Crash    | Clamp         |
| 130 | Iron Head       | Skull Bash    |
| 131 | Icicle Spear    | Spike Cannon  |
| 132 | Bulldoze        | Constrict     |
| 134 | Roost           | Kinesis       |
| 139 | Poison Jab      | Poison Gas    |
| 140 | Bullet Punch    | Barrage       |
| 142 | Draining Kiss   | Lovely Kiss   |
| 143 | Brave Bird      | Sky Attack    |
| 145 | Water Pulse     | Bubble        |
| 149 | Extrasensory    | Psywave       |
| 151 | Dragon Dance    | Acid Armor    |
| 159 | Bulk Up         | Sharpen       |
| 165 | Giga Impact     | (Struggle)    |
| 167 | Drain Punch     | Triple Kick   |
| 169 | Will-o-Wisp     | Spider Web    |
| 170 | Zen Headbutt    | Mind Reader   |
| 171 | Façade          | Nightmare     |
| 172 | Flame Charge    | Flame Wheel   |
| 173 | Hyper Voice     | Snore         |
| 175 | Gyro Ball       | Flail         |
| 176 | Energy Ball     | Conversion2   |
| 178 | Seed Bomb       | Cotton Spore  |
| 180 | Astonish        | Spite         |
| 181 | Ice Shard       | Powder Snow   |
| 197 | Power Gem       | Detect        |
| 198 | Wild Charge     | Bone Rush     |
| 199 | Power Whip      | Lock-On       |
| 208 | Shell Smash     | (Milk Drink)  |
| 210 | Bug Bite        | Fury Cutter   |
| 217 | Psystrike       | Present       |
| 218 | Bug Buzz        | Frustration   |
| 230 | Shadow Claw     | Sweet Scent   |
| 233 | Aura Sphere     | Vital Throw   |
| 235 | Hurricane       | (Synthesis)   |
| 236 | Knock Off       | (Moonlight)   |
| 239 | Aqua Jet        | Twister       |
| 249 | Brick Break\*   | Rock Smash    |
| 251 | Dark Pulse      | Beat Up       |
| 252 | Moonblast       | ---           |
| 253 | Play Rough      | ---           |
| 254 | Disarming Voice | ---           |
| 255 | (Struggle)      | ---           |

\* Only on Modified

Several moves have their [name](../blob/master/data/moves/names.asm) shortened a bit; e.g. Dazzling Gleam >> `DazzlinGleam`.


### Move changes on Modified

Canon updates from newer Gens. are excluded here.

|   # | Move           | Mods                                                              |
|----:|----------------|-------------------------------------------------------------------|
|  15 | Cut            | BP: 60 << 50 <br> Type: Steel << Normal <br> Acc.: 100% << 95%    |
|  19 | Fly            | Acc. : 100% << 95%                                                |
|  36 | Take Down      | Acc.: 100% << 85% <br> PP: 15 << 20                               |
|  47 | Sing           | Acc.: 75% << 55%                                                  |
|  48 | Supersonic     | Acc.: 65% << 55%                                                  |
|  70 | Strength       | Type: Fighting << Normal                                          |
|  83 | Fire Spin      | BP: 40 << 35 <br> Acc.: 90% << 85%                                |
|  91 | Dig            | BP: 90 << 80                                                      |
| 118 | Metronome      | Type: ??? << Normal <br> PP: 20 << 10                             |
| 152 | Crabhammer     | Acc.: 95% << 90%                                                  |
| 154 | *Fury Strikes* | BP: 20 << 18 <br> Acc.: 85% << 80%                                |
| 190 | Octazooka      | BP: 75 << 65 <br> Acc.: 95% << 85% <br> Effect chance: 30% << 50% |
| 220 | Pain Split     | Type: Ghost << Normal                                             |
| 229 | Rapid Spin     | PP: 20 << 40                                                      |
| 237 | Hidden Power   | Type: ??? << Normal <br> BP: 70 << 60                             |
| 250 | Whirlpool      | BP: 40 << 35 <br> Acc.: 90% << 85%                                |
| 255 | Struggle       | Type: ??? << Normal                                               |


## Learnsets

Pokémon have updated Gen. VII learnsets with some limitations due to Polished Crystal's 255 move limit resulting in many changes. Look up all the [replacements](../blob/master/data/pokemon/evos_attacks.asm).


### Notable replacements

- Mud-Slap << Sand Attack
- Close Combat << Superpower, Hammer Arm
- Recover and similar << *some* of Heal Pulse, Aqua Ring, etc
