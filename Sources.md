Sources are a way to give player experience by doing something, such as crafting, killing mobs, breaking blocks and more. Koko supports a great amount of experience sources.

### Sources Inputs
**block/interact**
> Applies when player interact with the specified block.

**block/place**
> Applies when player places the specified block.

**block/break**
> Applies when player breaks the specified block.

**entity/interact**
> Applies when player interact with the specified entity.

**entity/tame**
> Applies when player tame the specified entity.

**entity/kill**
> Applies when player kills the specified entity.

**player/run**
> Applies while the player is running.

**player/jump**
> Applies when the player jump.

**player/crafted**
> Applies when the player crafted the specified item.

**player/forge**
> Applies when the player forge/repair the specified item.

**player/attacked**
> Applies when the player attack the specified entity.

**player/item_use**
> Applies when player use the specified item. This isn't about consume items like foods! 

**player/consumed**
> Applies when player consumes the specified item, like foods and bottles.

**player/stack_drop**
> Applies when player drops the specified item.

**player/trade**
> Applies when player trades with a villager. For while there's no way to check the trade item.

**player/damaged**
> Applies  when player is damaged.

**player/died**
> Applies when player died.

### All sources fields
```json
{
    "filters": "Array<Filter>", // Filters. Which filters must be processed.
    "alwaysApply": "Boolean" // If the source must always applies, if true filters will not be considered.
}
```

### Sources Filters
Sources support two type of filters.

Whitelist and Blacklist.

Each filter has the following fields.
```json
{
    "type": "String", // Filter type. (Allowed: whitelist | blacklist)
    "target":" String", // Target resource location. Can be an item, tag or entity.
    "priority": "Int", // Optional field, defines in which priority the filter must be applied, higger = first.
    "xp": "Double", // Experience given by the filter. How much experience the source must give if the current filter is applied.
    "inverse": "Boolean" // Inverse operation. If the filter must remove experience if it gets applied. If you don't want to use this making "xp" negative is valid as well.
}
```

