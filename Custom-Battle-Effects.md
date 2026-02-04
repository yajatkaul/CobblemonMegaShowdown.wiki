# Different types of battle effects
There are many types of battle effects such as `Weather`, `Hazard`, `Room`, `Screen`, `Tailwind`, `Terrain`.
Currently there are only 2 which you can datapack right now

## Weather
`data/namespace/mega_showdown/battle_effect/boiling.json`
```json
{
  "type": "weather",
  "name": "effect_id",
  "id": "namespace:particle"
}
```
### Fields
- `type*`: This is the battle type.
- `name*`: This should be the effect id from showdown.
- `id*`: This is the particles you make in [Snowstorm Particles](https://snowstorm.net/), Click here for [implementation](https://github.com/yajatkaul/CobblemonMegaShowdown/tree/main/common/src/main/resources/assets/cobblemon/bedrock/particles)..

## Hazard
`data/namespace/mega_showdown/battle_effect/india_delhi_aqi.json`
```json
{
  "type": "hazard",
  "tickInterval": 20,
  "name": "effectName",
  "id": "namespace:particle"
}
```
### Fields
- `type*`: This is the battle type.
- `name*`: This should be the effect id from showdown.
- `id*`: This is the particles you make in [Snowstorm Particles](https://snowstorm.net/), Click here for [implementation](https://github.com/yajatkaul/CobblemonMegaShowdown/tree/main/common/src/main/resources/assets/cobblemon/bedrock/particles).
- `tickInterval*`: This is after how many ticks should the particle be respawned.