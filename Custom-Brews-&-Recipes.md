You can add your own brews and recipes to the mod by using **datapacks**.

> [!IMPORTANT]
> Since originally writing this page, I have created a datapack generator available [here](https://fabian2611.github.io/brewerymod/).
> This page will be kept available, but using the generator instead is highly recommended, as it handles all the syntax for you and lets you focus on the content you want to add.
> The generator does *not* support cocktail recipes.
> Note that the localization section of this page may also still be helpful, even if you use the generator.

## Adding a brew type
For adding a new brew type, you need to create a new JSON file in the `data/brewery/brew_types/` folder of your datapack.
It should be named like your brew type, e.g. `cool_brew.json`.
The content will look something like this:

> [!NOTE]
> The `customTexture` field was implemented in version 1.3.0 of the mod and is not functional in earlier versions.

> [!NOTE]
> The `overageable` field was implemented in version 1.4.0 of the mod and is not functional in earlier versions.

```json5
{
  "builtin": false, // If true, this brew type is treated as a built-in brew type and will be disabled if the config useBuiltinBrews is set to false. You should normally keep this as false.
  "customLore": "yournamespace.brew.cool_brew.lore", // The lore of the brew, as seen when hovering over it. Can be a translation key or literal text.
  "customName": "yournamespace.brew.cool_brew.name", // The name of the brew. Can be a translation key or literal text.
  "customTexture": "yournamespace:item/cool_brew", // The resource location of your brew's custom texture or model. May cause issues with semitransparent textures; each pixel's opacity should be either 0% or 100%.
  "overageable": true,  // Whether this brew can be aged for longer to get a special "Aged for X year(s)" lore. Brews that have this disabled spoil when aged for too long. Does only work when aging is configured in the brew's recipe.
  "effects": [ // This opens a list of effects that the brew will apply when consumed.
    {
      "amplifier": 1, // The amplifier of the effect, e.g. 0 for level I, 1 for level II, etc.
      "duration": 4800, // The duration of the effect in ticks, where one second consists of 20 ticks, e.g. 4800 for 4 minutes.
      "effect": "effect.brewery.alcohol" // The registry key of the effect that will be applied. This can be a custom effect or a vanilla effect.
    },
    {
      "amplifier": 0,
      "duration": 4800,
      "effect": "effect.minecraft.fire_resistance" // For vanilla effects, the registry key is usually `effect.minecraft.<effect_id>`.
                                                   // For e.g. Fire Resistance, you can find the ID at https://minecraft.wiki/w/Fire_Resistance#ID.
    }
  ],
  "maxAlcoholLevel": 2, // Unused. You can safely leave this out.
  "maxPurity": 5, // The maximum possible purity of the brew.
  "tintColor": 10231566 // The color of the brew, as a decimal RGB value. This is used for the tint of the brewed potion (if customTexture is not set) and the water color in the brewing cauldron.
                        // You can calculate this value as (red * 65536) + (green * 256) + blue, where red, green and blue are the RGB values in the range of 0-255.
                        // I usually use a color picker tool to get the RGB hex value and then convert it to decimal.
}
```

If `customTexture` is not set, the default Minecraft potion will be used, tinted by `tintColor`. If `customTexture` is set, the mod will check whether this is a valid item model location. If it is, this model will be rendered. If it is a valid item texture location, that texture will be used. If the model resource location is additionally present in the `tintableTextures` client config key, `layer0` of that model will be tinted by `tintColor`, and `layer1` will be added like normal.

## Adding a brewing recipe
To add a recipe for your brew type, you need to create a new JSON file in the `data/brewery/recipes/` folder of your datapack.
It should be named like your brew type, e.g. `cool_brew.json`, except when you define multiple recipes for a single brew type. In this case, you should name the files like `cool_brew_from_sugarcane.json`, `cool_brew_from_bamboo.json`, etc. to distinguish them.
The content will look something like this:

```json5
{
  "type": "brewery:brewing", // This line needs to be present in every brewing recipe file.
  "brewing_data": {
    "allowedWoodTypes": [ // A list of wood types that can be used for aging the brew. If empty, no aging is allowed for this brew type. Can contain "acacia", "bamboo", "birch", "cherry", "dark_oak", "jungle", "mangrove", "oak", "spruce", "crimson" and "warped".
      "oak",
      "spruce"
    ],
    "brew_type": "cool_brew", // The brew type that this recipe is for. This should match the name of the brew type JSON file.
    "distillingItem": "glowstone_dust", // The item that is used for distilling the brew. This must be one of "glowstone_dust", "redstone" or "gunpowder". Can also be "" (empty) to disallow distilling for this brew type.
    "inputs": [ // A list of items that are needed inside of the brewing cauldron in order to start this recipe. 
      {
        "item": "minecraft:sugar_cane", // The full item id of the item, including the namespace.
        "maxCount": 17, // The maximum amount of this item that can be used in the recipe. If the player has input more than this amount, the brew will fail.
        "minCount": 11  // The minimum amount of this item that is needed in the recipe. If the player has input less than this amount, the brewing will not start.
                        // The optimal amount for purity calculation is the average of minCount and maxCount, so in this case 14. To ensure that the player can achieve the optimal purity, you should set minCount and maxCount so that this value is an integer.
      },
      { // Adding a second item for demonstation purposes; up to 5 items can be used in a recipe.
        "item": "minecraft:redstone",
        "maxCount": 5,
        "minCount": 3
      }
    ],
    "optimalAgingTime": 336000, // The optimal aging time in ticks, where one second consists of 20 ticks. This should usually be some multiple of 24000 (20 minutes), since this is the time it takes for a day to pass in Minecraft. e.g. 336000 for 28 days.
    "optimalBrewingTime": 6000, // The optimal brewing time in ticks, where one second consists of 20 ticks, e.g. 6000 for 300 seconds, or 5 minutes.
    "maxAgingTimeError": 0.1 ,  // The maximum allowed error for the aging time in a fraction so that the brew still succeeds, e.g. 0.1 for 10%. This means that the aging time can be between 90% and 110% of the optimal aging time.
    "maxBrewingTimeError": 0.15 // The maximum allowed error for the brewing time in a fraction so that the brew still succeeds, e.g. 0.15 for 15%. This means that the brewing time can be between 85% and 115% of the optimal brewing time.
  }
}
```

If you are still unsure on how to use this, you can take a look at this mod's source code, which contains the built-in brews [here](https://github.com/Fabian2611/brewerymod/tree/master/src/main/resources/data/brewery/brew_types), and the built-in recipes [here](https://github.com/Fabian2611/brewerymod/tree/master/src/main/resources/data/brewery/recipes).

## Adding a cocktail recipe
> [!NOTE]
> This feature was implemented in version 1.4.0 of the mod and is not functional in earlier versions.

> [!NOTE]
> The cocktail station can hold up to 4 brews and up to three stacks of different items.

To add a cocktail recipe, you also need to create a new JSON file in the `data/brewery/recipes/` folder of your datapack.
It should be named like your brew type, e.g. `cool_brew.json`, except when you define multiple recipes for a single brew type. In this case, you should name the files like `cool_brew_from_sugarcane.json`, `cool_brew_from_bamboo.json`, etc. to distinguish them.
The content will look something like this:

```json5
{
  "type": "brewery:cocktail", // This line needs to be present in every cocktail recipe.
  "cocktail_data": {
    "brew_inputs": [ // A list of brews this is mixed from
      { "brewTypeId": "whiskey", "count": 1 }, // The brew's ID (its file name in /data/yournamespace/brew_types/) and how many of it are needed.
      { "brewTypeId": "beer", "count": 2 } // can be multiple
    ],
    "extras": [ // A list of extra items you need to add in the cocktail station.
      { "item": "minecraft:glow_berries", "minCount": 4, "maxCount": 8 }
    ],
    "result_brew_type": "highball" // The ID of the brew that should result from this recipe.
  }
}
```

If you are still unsure on how to do this, you can take a look at some builtin cocktail recipes: [daiquiri](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/daiquiri.json), [highball](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/highball.json) and [flip](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/flip.json).

## Adding a coffee recipe
> [!NOTE]
> This feature was implemented in version 1.6.0 of the mod and is not functional in earlier versions.

> [!NOTE]
> The coffee maker can hold up to 3 brews and up to two stacks of different items.

This is basically the exact same as a cocktail recipe, except for `type` being `"brewery:coffee"` and `cocktail_data` being renamed to `coffee_data`.
The content will look something like this:

```json5
{
  "type": "brewery:coffee", // This line needs to be present in every cocktail recipe.
  "coffee_data": {
    "brew_inputs": [ // A list of brews this is made from; usually only coffee_essence or coffee_extract
      { "brewTypeId": "coffee_essence", "count": 1 } // The brew's ID (its file name in /data/yournamespace/brew_types/) and how many of it are needed; can be multiple
    ],
    "extras": [ // A list of extra items you need to add in the coffee maker.
      { "item": "minecraft:milk_bucket", "minCount": 1, "maxCount": 1 },
      { "item": "minecraft:sugar", "minCount": 1, "maxCount": 1 }
    ],
    "result_brew_type": "latte" // The ID of the brew that should result from this recipe.
  }
}
```

If you are still unsure on how to do this, you can take a look at some builtin coffee recipes: [latte](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/latte.json), [mocha](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/mocha.json) and [espresso](https://github.com/Fabian2611/brewerymod/blob/master/src/main/resources/data/brewery/recipes/espresso.json).

## Localization
For the `customLore` and `customName` fields, you can use translation keys to allow for localization.
`yournamespace` should be replaced with your resource pack's namespace, where the localization files are stored.
More on this can be found at the [Minecraft Wiki](https://minecraft.wiki/w/Resource_pack#Language). You can also (unintendedly) use literal text. If your text collides with a translation key, the translation key will be prioritized.

### Example
Your folder structure could look like this:
```text
data/
└── yournamespace/
    └── lang/
        └── en_us.json
        └── de_de.json
```
where `en_us.json` contains the English translations and `de_de.json` contains the German translations.
The content of `en_us.json` could look like this:
```json5
{
  "yournamespace.brew.cool_brew.name": "Cool Brew",
  "yournamespace.brew.cool_brew.lore": "This is a cool brew that makes you feel cool."
}
```
And the content of `de_de.json` could look like this:
```json5
{
    "yournamespace.brew.cool_brew.name": "Cooles Gebräu",
    "yournamespace.brew.cool_brew.lore": "Dies ist ein cooles Gebräu, das dich cool fühlen lässt."
}
```
