# Introduction & Prerequisites 
Since Splendid Slimes is purely data-driven, creating custom Slime breeds can be done purely by creating Json files and textures! This is best used for Modpack developers who want to add Slimes based on modded items, or resources not included in the base mod.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- Basic texturing skills for Plort and Slime textures

In the following example, we will be making a "Bunny Slime" breed.

# Defining the Breed
Before anything else, you must define the breed of the Slime and it's diet in the directory `splendid_slimes\slimes`. Since we're making a Bunny slime, the file should be named `bunny.json`. _When possible, include the breed of the Slime in the file name for organization!_

Inside of `bunny.json`, add the following:

```
{
  "breed": "bunny",
  "name": "Bunny",
  "color": "#644d38",
  "diet": "Carrots",
  "foods": [
    { "item": "minecraft:carrot" },
    { "item": "minecraft:golden_carrot" }
  ],
  "favorite_food": {
    "item": "minecraft:golden_carrot"
  },
  "entities": [
      "minecraft:spider",
      "minecraft:cave_spider"
  ],
  "favorite_entity": "minecraft:cave_spider",
  "negative_emit_effects": [
    {
      "effect": "minecraft:unluck",
      "duration": 120,
      "amplifier": 0
    }
  ],
  "positive_emit_effects": [
    {
      "effect": "minecraft:luck",
      "duration": 300,
      "amplifier": 0
    }
  ]
}
```

- `breed` - ID of the slime breed. Should follow the same conventions as Minecraft IDs.
- `name` - Human readable Slime name.
- `color` - Hex code for the primary Slime color. This is used in a few places such as Slime Hearts to reduce the amount of textures needed to be created.
- `diet` - Description of the foods Slimes eat for players using Jade (See image). Be as vague or mysterious as you'd like.
  - ![image](https://github.com/user-attachments/assets/9b7d52d8-5a27-48f3-98dc-d04a885b8103)
- *`foods` - Array of `item` or `tag`s that set which foods the Slime will eat or target.
- *`favorite_food` - The food item that will make the Slime produce double Plorts when eaten. This food should be included in `foods`!
- *`entities` - Array of entities that Slime will target, attack, and eat.
- *`favorite_entity` - The entity that will make the Slime produce double Plorts when eaten. This entity should be included in `entities`!
-  *`negative_emit_effects` - Array of effects that will be emitted in a radius around the Slime when its happiness is low
-  *`positive_emit_effects` - Array of effects that will be emitted in a radius around the Slime when its happiness is high

*This property is optional, though you should at least have one food/entity included so the Slime can eat.

# Recipes
## Plort Ripping
**Plort Rippits** have recipe types defined that can be used to turn Plorts into resources. These can be placed in the `recipes` directory of your datapack (e.x: `bunny_plort_ripping.json`, and has the following schema:

```
{
  "type": "splendid_slimes:plort_ripping",
  "ingredient": {
    "item": "splendid_slimes:plort",
    "nbt": {
      "plort": {
        "id": "splendid_slimes:bunny"
      }
    }
  },
  "results": [
    {
      "item": "minecraft:rabbit_hide",
      "count": 2,
      "weight": 3
    },

    {
      "item": "minecraft:rabbit_foot",
      "count": 1,
      "weight": 1
    }
  ]
}
```
- `type` - Must be set to `splendid_slimes:plort_ripping`