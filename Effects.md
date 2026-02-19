
Effects are a way to affect directly the player gameplay by giving or taking something from them.

The following effects are supported by Koko.

**player/attribute**
> Affects the specified vanilla or mod attributes.<br>
This is the only effect that support more than a filter due to attribute begin a number.

**player/item_use**
> Affects which items can be used by the player.

**player/item_attack**
> Affects which items can be used as weapons by the player.

**player/item_consume**
> Affects which items can be consumed by the player, like foods.

**player/craft**
> Affects which items can be crafted by the player.

**player/forge**
> Affects which items can be forged/repaired by the player.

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


