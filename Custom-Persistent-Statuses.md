# Important 
For the conditions to work you need to make your condition on showdown side as well and vice versa you can refer [Showdown Conditions.](https://github.com/yajatkaul/CobblemonMegaShowdown/wiki/Custom-Showdown-Datapacking#conditions)
To create a custom status you have two different types
## After battle static
Like statuses such as freeze which remain after the battles but do not cause any damage
you can make these like
`data/namespace/mega_showdown/custom_status/slimed.json`
```json
{
   "name": "Slimed",
   "id": "slimed",
   "applyMsg": "msd.status.apply.slimed",
   "removeMsg": "msd.status.remove.slimed",
   "minDur": 180,
   "maxDur": 300
}
```
### Fields
- `name*`: This is ofc the name of your status
- `id*`: Showdown id of your status
- `applyMsg*`: This is the lang equivalent of the message that will be sent when the status is applied
- `removeMsg*`: This is the lang equivalent of the message that will be sent when the status is removed
- `minDur*`: This is the minimum duration the effect lasts
- `maxDur*`: This is the maximum duration the effect lasts

(180, 300) is the normal duration used by Cobblemon statuses like freeze, burn 

## After battle damage causing
Like statuses such as poison which remain after the battles and cause damage
you can make these like
`data/namespace/mega_showdown/custom_status/shadowed.json`
```json
{
   "name": "Shadowed",
   "id": "shadowed",
   "applyMsg": "msd.status.apply.shadowed",
   "removeMsg": "msd.status.remove.shadowed",
   "minDur": 180,
   "maxDur": 300,
   "damageStatusData": {
      "chance": 15,
      "damagePercent": 0.5,
      "healingAbility": "poisonheal"
   }
}
```
### Fields
- `name*`: This is ofc the name of your status
- `id*`: Showdown id of your status
- `applyMsg*`: This is the lang equivalent of the message that will be sent when the status is applied
- `removeMsg*`: This is the lang equivalent of the message that will be sent when the status is removed
- `minDur*`: This is the minimum duration the effect lasts
- `maxDur*`: This is the maximum duration the effect lasts

(180, 300) is the normal duration used by Cobblemon statuses like freeze, burn 

damageStatusData
- `chance*`: 1 in x chance to damage
- `damagePercent*`: % of their HP damage delt with a minimum of 1
- `healingAbility*`: showdown id of the ability which can be the counter meaning if the Pokémon has this ability instead of taking damage the Pokémon will heal

# Assets
To how the texture visual indication of your texture you would add your png

`assets/cobblemon/textures/gui/party/status_statusname.png` - [Example](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/assets/cobblemon/textures/gui/party/status_brn.png?ref_type=heads)
`assets/cobblemon/textures/gui/battle/battle_status_statusname.png` - [Example](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/assets/cobblemon/textures/gui/battle/battle_status_brn.png?ref_type=heads)

<img width="570" height="150" alt="image" src="https://github.com/user-attachments/assets/1d1c4c8f-199c-4654-a647-02ff49978717" />
