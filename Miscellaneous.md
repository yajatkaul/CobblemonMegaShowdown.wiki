# Aspect Conditions 
This is something applied universally to a lot of things, this dictates how and only under what conditions the form changes and what form is supposed to be changed, it contains the data for applying as well as reverting in one.
`Note`: For logic handled on the Showdown side meaning if this is used is some feature which has to do with battles such as `Battle Form Change` then this wont be of any use rather you would have to write that logic on the Showdown side only using `Showdown Scripting`, you could refer [Custom Showdown Datapacking](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking).
```json
{
  //Whatever you are making
  "aspect_conditions": {
     "apply": {
        "aspect": {
          "required_aspects": [],
          "blacklist_aspects": []
        },
        "form": {
          "required_forms": [],
          "blacklist_forms": []          
        },
        "ability": {
          "required_abilities": [],
          "blacklist_abilities": []
        },
        "move": {
          "required_moves": [],
          "blacklist_moves": []
        },
        "aspects": []
     },
     "revert": {
        "aspect": {
          "required_aspects": [],
          "blacklist_aspects": []
        },
        "form": {
          "required_forms": [],
          "blacklist_forms": []
        },
        "ability": {
          "required_abilities": [],
          "blacklist_abilities": []
        },
        "move": {
          "required_moves": [],
          "blacklist_moves": []
        },
        "aspects": []
     }
   }
}
```

# Particle Effects
This is file which contains all the data for the particles/animations that have to be applied when aspects are applied/reverted during certain events. The particles can be of two different types Minecraft which is used to play vanilla particle effects in a boom effect and you can normally apply sounds and Pokémon animations on apply/revert and Snowstorm which is used to play [Snowstorm Particles](https://snowstorm.net/).

`data/namespace/mega_showdown/effect/effect_name.json`
```json
{
  "minecraft": {
    "particle_apply": "minecraft:end_rod",
    "particle_revert": "minecraft:end_rod",
    "sound_apply": {
      "sound_id": "minecraft:block.amethyst_block.chime",
      "pitch": 1.2,
      "vol": 1
    },
    "sound_revert": {
      "sound_id": "minecraft:block.amethyst_block.chime",
      "pitch": 1.2,
      "vol": 1
    },
    "animations": {
      "animations_apply": ["cry"],
      "expressions_apply": [],
      "animations_revert": ["cry"],
      "expressions_revert": [],
      "apply_delay": 1.2,
      "revert_delay": 1.2
    }
  },
  "snowstorm": {
    "source_apply": ["target"],
    "source_revert": ["target"],
    "particle_apply": "cobblemon:arceus_dragon",
    "particle_revert": "cobblemon:arceus_dragon",
    "apply_after": 3,
    "revert_after": 3,
    "sound_apply": {
      "sound_id": "mega_showdown:arceus_multitype",
      "pitch": 1.2,
      "vol": 1
    },
    "sound_revert": {
      "sound_id": "minecraft:block.amethyst_block.chime",
      "pitch": 1.2,
      "vol": 1
    },
    "animations": {
      "animations_apply": ["cry"],
      "expressions_apply": [],
      "animations_revert": ["cry"],
      "expressions_revert": [],
      "apply_delay": 1.2,
      "revert_delay": 1.2
    }
  },
  "battle_pause_apply": 3.5,
  "battle_pause_revert": 3.5
}
```

##  Fields
- `Minecraft`: Minecraft particle settings
  - `particle_apply`: Resourcelocation of the vanilla particle you want to be played during apply.
  - `particle_revert`: Resourcelocation of the vanilla particle you want to be played during revert. 
- `Snowstorm`: Snowstorm particle settings
  -
- `battle_pause_apply`: When an effect is being applied during a battle and you require a pause in the battle for your particles to be played you can add a x second delay to the battle using this.
- `battle_pause_revert`: When an effect is being reverted during a battle and you require a pause in the battle for your particles to be played you can add a x second delay to the battle using this.
