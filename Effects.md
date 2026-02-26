
Effects are a way to affect directly the player gameplay by giving or taking something from them.

The following effects are supported by Koko.

**player/attribute**
> Affects the specified vanilla or mod attributes.<br>
This is the only effect that support more than a filter due to attribute begin a number.

```json
{
  "type": "player/attribute",
  "attribute": "somerandom.attribute",
  "filters": [{ "type": "above", "level": 3, "value": 0, "operation": "add_value"}]
}
```

**player/item_use**
> Affects which items can be used by the player.
```json
{
  "type": "player/item_use",
  "item": "minecraft:experience_bottle",
  "filter": { "type": "blocked", "until": 3 }
}
```

**player/item_attack**
> Affects which items can be used as weapons by the player.
```json
{
  "type": "player/item_attack",
  "item": "minecraft:experience_bottle",
  "filter": { "type": "blocked", "until": 3 }
}
```

**player/item_consume**
> Affects which items can be consumed by the player, like foods.
```json
{
  "type": "player/item_consume",
  "item": "minecraft:apple",
  "filter": { "type": "blocked", "until": 3 }
}
```

**player/craft**
> Affects which items can be crafted by the player.
```json
{
  "type": "player/craft",
  "item": "minecraft:iron_axe",
  "filter": { "type": "blocked", "until": 3 }
}
```

**player/forge**
> Affects which items can be forged/repaired by the player.
```json
{
  "type": "player/forge",
  "item": "minecraft:iron_pickaxe",
  "filter": { "type": "blocked", "until": 3 }
}
```
***
## Compactibilities Effects
### Iron's Spells n Spellbooks
**player/ispell_precast**
> Affects which spells can be casted by the player.
```json
{
  "type": "player/ispell_precast",
  "spell": "irons_spellbooks:random_spell",
  "filters": [{ "type": "filter/ispell_precast_filter", "spell_level": 3, "level": 2 }]
}
```

**player/ispell_inscribe**
> Affects which spells can be inscribed to book via Inscription Table.
```json
{
  "type": "player/ispell_inscribe",
  "spell": "irons_spellbooks:random_spell",
  "filters": [{ "type": "filter/ispell_inscribe_filter", "spell_level": 3, "level": 2 }]
}
```

**Note!!!**
Both **filter/ispell_precast_filter** and **filter/ispell_inscribe_filter** will block any spell above the current spell until level X and allow them when `level` is enough. For example, if I block a spell level 3 until skill level 2, any spell level 4,5,6,7 and 8 will be blocked until level 2, after that will be unblocked.

If you want multiples spell levels to multiples levels, you need to use more than a filter, in this case both the effects types **player/ispell_precast** and **ispell_inscribe** supports multiples filters.

### Curios

**player/curios_use**
> Affects which items can be forged/repaired by the player.
```json
{
  "type": "player/curios_use",
  "curio": "relics:roller_skates",
  "filter": { "type": "blocked", "until": 3 }
}
```

***

## Effects Filters
There is 4 types of filters.

**filter/above**
> Applies when the level is equals or above the specified number.<br>
> Supported by: **player/attribute**

**filter/range**
> Applies when the level is above X number and bellow Y number.<br>
> Supported by: **player/attribute**

**filter/above**
> Applies when the level is equals or bellow the specified number.<br>
> Supported by: **player/attribute**

**filter/blocked**
> Applies while the level is bellow the specified number.<br>
> Supported by: **player/item_use**, **player/item_attack**, **player/item_consume**, **player/craft** and **player/forge**.


