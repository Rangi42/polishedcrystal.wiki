The [`wild` directory](../tree/master/data/wild) contains the full dataset of wild encounters:

| Set            | Grass          | Surf           |
|----------------|----------------|----------------|
| Johto          | `johto_grass`  | `johto_water`  |
| Kanto          | `kanto_grass`  | `kanto_water`  |
| Orange Islands | `orange_grass` | `orange_water` |
| Swarm 	 | `swarm_grass`  | ---\* |

where `probabilities` defines the probability distribution of the encounter slots.

\* `swarm_water` is currently empty.

For the other encounter types:

- `bug_contest_mons` for [[Bug-Catching Contest]]
- `fish` for fishing
- `roammon_maps` for [[Roamers|Roaming Pokemon]] 
- `treemons` for [[Headbutt Trees]] with area specifications defined in `treemon_maps`; encounters may refer to `treemons_asleep` for Asleep ones
- `unlocked_unowns` for Unown at the Ruins of Alph

## See also
- [[Hidden Grottoes]]

## External Link
- [A simplified wild-encounter table list by Wawa](https://wawaboopboop.github.io/Polished-Crystal-Wild-Pokemon-Browser/) (WIP)