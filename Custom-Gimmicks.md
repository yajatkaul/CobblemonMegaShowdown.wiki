# Mega
To make your custom mega Pokémon you start of with registering your custom mega stone 
`data/namespace/mega_showdown/mega/abomasite.json`
```json
{
  "showdown_id": "abomasite",
  "pokemons": ["Abomasnow"],
  "aspect_conditions": {
    "apply": {
      "aspects": ["mega_evolution=mega"]
    },
    "revert": {
      "aspects": ["mega_evolution=none"]
    }
  }
}
```
## Fields
- `showdown_id*`: This is supposed to be the exact same as the showdown item name you can refer to [Custom Held Item](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#held-items) to check how to make custom showdown held items, as for how to make a mega stone in general you can refer 
`namespace/mega_showdown/held_items/slowbronite.js`
```js
({
    name: "Slowbronite",
    spritenum: 620,
    megaStone: { "Slowbro": "Slowbro-Mega" },
    itemUser: ["Slowbro"],
    onTakeItem(item, source) {
        return !item.megaStone?.[source.baseSpecies.baseSpecies];
    },
    num: 760,
    gen: 6,
    isNonstandard: "Past",
}) 
```
- `pokemons*`: This will have the species name of all the Pokémons which can be evolved using this stone.
- `aspect_conditions*`: This is a universal(mostly) field which tells what aspects to apply and under only which conditions they can be applied you can refer [Aspect Conditions](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Miscellaneous#aspect-conditions).
## Assets
For the Mega to work you would need a few things
### 1. Mega Form declaration
To make a mega form you can refer how [Cobblemon](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/species/generation1/charizard.json#L421) makes forms, so you can either put it in species file if its your Fakemon or you could use Species Additions if it's an existing mon. You can refer to [Species Additions](https://wiki.cobblemon.com/index.php/Species_Additions) from Cobblemon wiki.

### 2. Feature Assignment
To assign the mega feature to the Pokémon you have 2 ways

Put `feature_name: "Mega Evolution"` in species_additions/species
```json
{
 "target": "cobblemon:eevee",
 "features": ["mega_evolution"],
 "forms": [
   {
     "name": "Mega",
     "primaryType": "fire",
     "abilities": [
       "flamebody",
       "h:drought"
     ],
     "aspects": ["mega"],
   }
 ]
}
```
Or

Put your Pokémon in [Species Feature Assignment](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/species_feature_assignments/mega_evolution.json)
So make a file in `data/namespace/species_feature_assignments/mega_evolution.json` and add it
```json
{
  "pokemon": [
    "eevee"
  ],
  "features": [
    "mega_evolution"
  ]
}
```

# Tera
To add a custom tera you would first require to make a custom type, you can refer [Custom Types](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Types), after that you would need to define a color shader for your tera

`assets/namespace/mega_showdown/tera_map/unique_name.json`
```json
{
  "aspectShaderMap": {
    "msd:tera_yourtype": "red",
    "msd:tera_yourtype2": "red"
  }
}
```
Currently the supported colors are red, blue, green, yellow, brown, light_blue, purple, pink, black, gray, light_grey, orange, lime, teal, indigo, magenta, tan, navy, white.
## Assets Loading
Similar to how you add Pokémon's, you can add/replace custom Tera Hats as well.
You would need 3 thing -
- Animations (Optional)

`assets/namespace/bedrock/generic/animations/custom_hat.json`
- Model File

`assets/namespace/bedrock/generic/models/custom_hat.geo.json`
- Variations File (basically just a resolver)

`assets/namespace/bedrock/generic/variations/2_custom_hat.json`
```json
{
  "name": "cobblemon:tera_hat",
  "order": 2,
  "variations": [
    {
      "aspects": [],
      "poser": "cobblemon:tera_hat",
      "model": "namespace:custom_hat.geo",
      "texture": "namespace:textures/tera_hat/tera_hat.png"
    }
   ]
}
```
You can apply layers and stuff same as in Pokémon and you must call the animation `idle` (if you want one that is, since its optional) since that's the only state it can have. Incase you want to replace MSD Hats you may look [here](https://github.com/yajatkaul/CobblemonMegaShowdown/tree/main/common/src/main/resources/assets/cobblemon/bedrock/generic).

# Dynamax
`data/namespace/mega_showdown/gmax/squartle.json`
```json
{
  "pokemon_showdown_id": "squartle",
  "gmax_move": "gmaxbefuddle"
}
```
## Fields
- `pokemon_showdown_id*`: Showdown Pokémon Id of the Pokémon you want the ability to Gmax
- `gmax_move*`: Showdown move id you want to use as the gmax move you can refer [Custom Showdown Moves](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#moves) to checkout how to make custom moves, and refer this [Showdown Example](https://gitlab.com/cable-mc/cobblemon-showdown/-/blob/master/data/moves.ts?ref_type=heads#L6940) on how to make a gmax move.

Additionally you would need to add a form called GMAX in the species file as well like [here](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/species/generation1/butterfree.json#L223).

## Z Crystal
`data/namespace/mega_showdown/z_crystal_item/waterium_z.json`
```json
{
  "showdown_item_id": "aloraichiumz",
  "color": "yellow"
}
```
- `showdown_item_id*`: This is supposed to be the exact same as the showdown item name you can refer to [Custom Held Item](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#held-items) to check how to make custom showdown held items, as for how to make a z crystal in general you can refer [Showdown Z Crystal](https://gitlab.com/cable-mc/cobblemon-showdown/-/blob/master/data/items.ts?ref_type=heads#L225).
- `color*`: This is the glow color the Pokémon receives during the z move, these are the possible colors as of now red, blue, green, yellow, brown, light_blue, purple, magenta, black, gray, lime, indigo, tan, white.