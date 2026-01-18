# Mega
To make your custom mega Pokémon you start of with registering your custom mega stone 
`data/namespace/mega_showdown/mega/abomasite.json`
```json
{
  "showdown_id": "abomasite",
  "pokemons": [
    "Abomasnow"
  ],
  "aspect": {
    "apply_aspects": [
      "mega_evolution=mega"
    ],
    "revert_aspects": [
      "mega_evolution=none"
    ]
  }
}
```
## Fields
- `showdown_id`: This is supposed to be the exact same as the showdown item name you can refer to [Custom Held Item](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#held-items) to check how to make custom showdown held items, as for how to make a mega stone in general you can refer [Showdown Mega Stone](https://gitlab.com/cable-mc/cobblemon-showdown/-/blob/master/data/items.ts?ref_type=heads#L766) 
- `pokemons`: This will have the species name of all the Pokémons which can be evolved using this stone
- `aspect`: This is a universal(mostly) field which tells what aspects to apply and under only which conditions they can be applied you can refer TODO

# Tera

# Dynamax
`data/namespace/mega_showdown/gmax/squartle.json`
```json
  "pokemon_showdown_id": "squartle",
  "gmax_move": "gmaxbefuddle"
```
## Fields
- `pokemon_showdown_id`: Showdown Pokémon Id of the Pokémon you want the ability to Gmax
- `gmax_move`: Showdown move id you want to use as the gmax move you can refer [Custom Showdown Moves](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#moves) to checkout how to make custom moves, and refer this [Showdown Example](https://gitlab.com/cable-mc/cobblemon-showdown/-/blob/master/data/moves.ts?ref_type=heads#L6940) on how to make a gmax move.
