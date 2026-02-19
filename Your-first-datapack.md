**Koko** is a fully modular mod that allows you to create your own **skills**, their **experience sources**, and their **effects** on the player.

Let's look at an example:

You want to add the **creativity** skill to your mod pack. But you soon realize that none of the modern RPG mods include it.

**Koko** allows you to do this.

First, you need to download and install **Koko**. After that, create a datapack in the following path: YourDatapackName/data/YourDatapackName/koko/skills/

Now, simply create the .json file for your skill e.g "creativity.json":

This is the default pattern.
### Please, don't include the // aka comments in your json or it will fail! Json files doesn't support comments.
```json
{
  "display_name": "Creativity",
  // This is a translable component!

  "description": "Hi! I am creativity skill!",
  // This is also a translable component too!

  "icon": "lantern",
  // This must be a valid item resource location!
  
  "min_level": 0,
  // Minimal level for that skill
  
  "default_xp": 0,
  // Default xp when the player join world for first time. This isn't the same of level!
  
  "max_level": 10,
  // Max level for that skill
  
  "overclocked_max_level": 20
  // This a special level that can only be unlocked by code. 
  // Useful to restrict player to "max_level" until they complete some challenge.
}
```
Alright now you have your creativity skill!

## `How do I add a experience source to it tho?`

It's easy! Let's say that everytime your player craft they get 10 XP.

Add a new field to your .json called **"sources"**.

```json
{
  // Main content

  "sources": [
    {
      "type": "player/craft", // The type of the source.
      "filters": {
        { "type": "whitelist", "target": "iron_sword", "xp": 10 }
        // This a default filter targetting a item.
        // Using "minecraft:iron_sword" is optional, but for mod items is required!
        
        { "type": "whitelist", "target": "#minecraft:planks", "xp": 5 }
        // The mod support tags!
        
        { "type": "blacklist", "target": "minecraft:oak_planks", "priority": 1 }
        // You can blacklist certain items if you using a tag.
        // You also need to define priority in some cases, bigger is better.

        { "type": "whitelist", "target": "crimson_planks", "xp": 5, "inverse": true }
        // You allowed to remove xp as well!
        // Do that by using negative number in `xp` field or **true** in `inverse` field.
      }
    }
  ]
}
```

## `Ok, now how I do that affect player?`
Alright since you now definied how player must gain experience you may now define their limitations.

Add another field to your .json called **"effects"**.

```json
{
  // Main content
  
  "effects": [
    {
      "type": "player/craft",
      "filter": { "type": "filter/blocked", "until": 9 }
      // Effects only supports one filter for while! And "until" refers to level not xp.
    }
  ]
}
```

And here we go. Your skill is done to be applied to the game, just enable the datapack when creating the world and see the magic happen!
