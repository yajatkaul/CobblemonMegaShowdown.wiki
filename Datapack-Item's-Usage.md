# Crafting recipes
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "s s",
    "sms",
    "sns"
  ],
  "key": {
    "s": {
      "item": "mega_showdown:steel_tera_shard"
    },
    "n": {
      "item": "minecraft:netherite_ingot"
    },
    "m": {
      "item": "cobblemon:metal_coat"
    }
  },
  "result": {
    "id": "atmxmsd:binding_armor",
    "count": 1,
    "components": {
      "mega_showdown:registry_type_component": "form_change_interact",
      "mega_showdown:registry_location_component": "atmxmsd:binding_armor"
    }
  }
}
```
## Main things to note here
The main thing that gives your custom MSD item life is the `components` section

There are 2 components that you need -
- `mega_showdown:registry_type_component`: This should have the registry name there are 5 regsitries 
  - [du_fusion](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Form-Changes#du-fusion)
  - [solo_fusion](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Form-Changes#solo-fusion)
  - [form_change_toggle_interact](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Form-Changes#form-change-toggle-interact)
  - [form_change_interact](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Form-Changes#form-change-interact)
  - [held_form_change](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Form-Changes#held-item-form-change)
  - [mega](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Gimmicks#mega)
  - [showdown_item](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Item)
  - [z_crystal_item](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Gimmicks#z-crystal)
- `mega_showdown:registry_location_component`:This should be the Resourcelocation of your file so `namespace:filename`

Rest of it follows simple [Recipe Datapacking](https://minecraft.wiki/w/Recipe), a generator can be found [here](https://misode.github.io/recipe/?share=dKkFmsSsCJ).

# MSD Command 
You can use MSD commands to directly apply the required components on any item which is currently held in your hand while executing the command. Do note you need `OP level 4` to get access to that command.
`/msd apply registry namespace`
<img width="536" height="261" alt="image" src="https://github.com/user-attachments/assets/27725f32-257e-4aff-9bf2-40ab4a950a8d" />
