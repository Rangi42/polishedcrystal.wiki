Polished has been implementing Regional Forms (RFs), and [that's WIP as of Jun. 2021](../issues/453).


## Form Data

The form table ([`variant_forms.asm`](../blob/master/data/pokemon/variant_forms.asm), *major spoilers there!*) has two sections: `CosmeticSpeciesAndFormTable` and `VariantSpeciesAndFormTable`.

Polished has some exclusive tweaks: e.g. [the Red Gyarados](../blob/master/FAQ.md#why-is-shiny-gyarados-gold-is-the-red-gyarados-shiny) is now a new form of Gyarados rather than the Shiny variant. (This leads to no Shiny animations or icons for that and to a possible "Shiny Red Gyarados", who is also red.)

Note also:
- Some of the RFs have their animations undefined, i.e. their `anim0` and `anim1` in the GFX directory being empty. See the directory for details. ([`gfx/pokemon`](../tree/master/gfx/pokemon))
- The signature moves and Abilities don't necessarily come along due to technical limitations.


## Availability

### Wild Encounters

- Alolan [[Rattata|RattataAlolan]] & [[Raticate|RaticateAlolan]]
- Alolan [[Sandshrew|SandshrewAlolan]] & [[Sandslash|SandslashAlolan]]
- Alolan [[Vulpix|VulpixAlolan]] & [[Ninetales|NinetalesAlolan]]
- Alolan [[Graveler|GravelerAlolan]] (therefore [[Geodude|GeodudeAlolan]] via breeding, [[Golem|GolemAlolan]] via evolution)
- Alolan [[Diglett|DiglettAlolan]] & [[Dugtrio|DugtrioAlolan]]

The wild encounter tables define which form to appear. ([`data/wild`](../tree/master/data/wild)) An area may give more than one forms of the same species in this way, e.g. both [[Kantonian|GravelerPlain]] and [[Alolan|GravelerAlolan]] Graveler in Rock Tunnel.

The Ice Stone is available for those icy species.


### Evolutions

- Alolan [[Raichu|RaichuAlolan]]
- Alolan [[Exeggutor|ExeggutorAlolan]]
- Alolan [[Marowak|MarowakAlolan]]

Polished has added an evolution item named "Odd Souvenir" for those branched evolutions, which comes in the post-game. The item looks much like the Strange Souvenir from Alola.

*Note: The game currently gives only one copy of Odd Souvenirs.*


### Data-wise

- Alolan [[Meowth|MeowthAlolan]] & [[Persian|PersianAlolan]]
- Galarian [[Ponyta|PonytaGalarian]] & [[Rapidash|RapidashGalarian]]
- Galarian [[Slowpoke|SlowpokeGalarian]], [[Slowbro|SlowbroGalarian]] & [[Slowking|SlowkingGalarian]]
- Alolan [[Grimer|GrimerAlolan]] & [[Muk|MukAlolan]]
- Galarian [[Weezing|WeezingGalarian]]
- Galarian [[Articuno|ArticunoGalarian]], [[Zapdos|ZapdosGalarian]] & [[Moltres|MoltresGalarian]]

These species have been implemented but haven't got their encounters/gifts defined yet. This means that your opponents may have them and that you can grind [[Wonder Trades|Wonder Trade]] for getting the non-Legendaries of them. ~~or cheat for them :P~~


### No Data

- Galarian Meowth
- Galarian Farfetch'd
- Galarian Mr. Mime
- Galarian Corsola

They're absent at the moment as the game has [no rooms for their evolutions](../blob/master/FAQ.md#i-want-the-missing-pok%C3%A9mon-back). It'll need another major update.


## Trivia

- Before the wild encounter mechanics sets forms individually, the `core` engine used to set area-specific forms. (the `diff`: [`e1336d94`](../commit/e1336d94abce6a2206146f7d8bd994c8e2103cd0#diff-8f38534eee3d418694a7c1e975ea0f91d93a20eb233c981138422c6abc6f9b06)).
