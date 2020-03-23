# Blacklisting Recipes (FastCraft v2)
Stop certain recipes from appearing in the FastCraft interface using the `blacklist.yml` config file. This file has no affect on recipes in the usual crafting table.

## Use as a Whitelist
To have `blacklist.yml` act as a whitelist, making it so only the listed recipes appear in the FastCraft interface, change the `use-as-whitelist` option to true.
Example:
```
use-as-whitelist: true
```

## Specific Recipes
Disable specific recipes in the FastCraft using the recipe's hash:
1. Have the unwanted recipe show up in the FastCraft interface.
2. Close the interface, and run the command `/fastcraft craft fastcraft*`
3. Hover over the recipe you want to disable, and take note of the Hash.
4. Add the hash the `hashes` section in the form `<name>: <hash>`.
   * Replace `<name>` with text, maybe the recipe name. It's for your own reference.
   * Replace `<hash>` with the hash code from step 3.
```
hashes:
  bread: LH8FGFI
```

## All Recipes that Craft a Specific Item
Disable all recipes that craft a certain item:
1. Determine the ID of the item you don't want crafted.
   * Diamonds have the ID `minecraft:diamonds`
   * Pistons have the ID's `minecraft:piston` and `minecraft:sticky_piston`
2. Determine the data value of the item variant being disabled.
   * `minecraft:coal` has two variants: coal=`0`, and charcoal=`1`
   * Use `ANY` instead of a number to disable all variants
3. Determine what data tags the item has.
   * Written the same way as data tags in the `/give` command. ([See here](http://minecraft.gamepedia.com/Commands#Data_tags))
4. Add to the `results` section in the form `<name>: ['<id>', <variant>, '<data tag>']`
   * Replace `<name>` with text, maybe the item name. It's for your own reference.
   * Replace `<id>` with the item's ID from step 1.
   * Replace `<variant>` with the variant ID, or `ANY`, from step 2.
   * Replace `<data tag>` with the data tag from step 3.
   * The `<variant>` and `<data tag>` are optional.
```
results:
  all planks: ['minecraft:planks']
  oak plank: ['minecraft:planks', 0]
  all planks named Zombie: ['minecraft:planks', ANY, '{display:{Name:"Zombie"}}']
  all planks without data: ['minecraft:planks', ANY, '{}']
```

## All Recipes that Have Specific Ingredients
Disable all recipes that are crafted with certain ingredients:
1. Follow the same [steps for `results`](https://github.com/BenWoodworth/FastCraft/wiki/Blacklisting-Recipes/_edit#all-recipes-that-craft-a-specific-item), except in the `ingredients` section.
```
ingredients:
  all planks: ['minecraft:planks']
  oak plank: ['minecraft:planks', 0]
  all planks named Zombie: ['minecraft:planks', ANY, '{display:{Name:"Zombie"}}']
  all planks without data: ['minecraft:planks', ANY, '{}']
```