A configuration has not yet been implemented. One will be added in a future release.

An issue for adding a configuration can be found here:
https://github.com/BenWoodworth/FastCraft/issues/162

## Configuration Options
- `disable-recipes`: Recipes to hide in FastCraft.
  - `recipe-ids` (`Expr` List): Recipe IDs to disable.
- `layout`: User interface customization.
  - `height` (`Int`): The inventory height. Can be in the range `1..6`.
  - `recipe-buttons`: The region containing craftable recipes. Buttons can be placed in this region.
    - `row` (`Int`): The row the recipe region begins. The topmost row is `0`. 
    - `column` (`Int`): The column the recipes begin to appears in. The leftmost column is `0`.
    - `width` (`Int`): The width of the region containing the recipes.
    - `height` (`Int`): The height of the region containing the recipes.
  - `buttons`
    - `crafting-grid-button`, `craft-amount-button`, `refresh-button`, `page-button`:
      - `enable` (`Boolean`)
      - `item` (`Item`)
      - `row` (`Int`): The row the button appears in. The topmost row is `0`. 
      - `column` (`Int`): The column the button appears in. The leftmost column is `0`.
  - `background`: An item shown in all of FastCraft's unused item slots.
    - `enable` (`Boolean`)
    - `item` (`Item`)

## Value Types
- Int: An integer.
- Boolean: Either `true` or `false`.
- Expr: Text, with `*` as a wildcard.
  - Example values:
    - `iron_sword`: Only matches "iron_sword".
    - `*gold*`: Matches anything containing "gold".
    - `minecraft:*stained_glass_pane': Matches all stained glass IDs.
- Item: An item ID, with an optional data tag.
  - Can be a Minecraft item ID, or a Bukkit [`Material`](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) name.
  - Same format as the id/tag in the `/give` command.
  - Example values:
    - `crafting_table`
    - `minecraft:anvil`
    - `IRON_SWORD{display:{Name:"\"I'm a sword!\""}}`