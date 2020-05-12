A configuration has not yet been implemented. One will be added in a future release.

An issue for adding a configuration can be found here:
https://github.com/BenWoodworth/FastCraft/issues/162

## Configuration Options
- `disabled-recipes`: Recipe IDs to disable. `*` can be used as a wildcard.
- `fastcraft-ui`: User interface customization.
  - `height`: The inventory height. Can be between `1` and `6`.
  - `background`: The item shown where there are no buttons. Can be an item ID or a Bukkit `Material` name.
  - `recipe-buttons`: The region containing craftable recipes.
    - `row`: The row the recipe region begins. The topmost row is `0`. 
    - `column`: The column the recipes begin to appears in. The leftmost column is `0`.
    - `width`: The width of the region containing the recipes.
    - `height`: The height of the region containing the recipes.
  - `crafting-grid-button`, `craft-amount-button`, `refresh-button`, `page-button`:
    - `enabled`: Whether the button is shown in FastCraft.
    - `row`: The row the button appears in. The topmost row is `0`. 
    - `column`: The column the button appears in. The leftmost column is `0`.
    - `item`: The item used for the button. Can be an item ID or a Bukkit `Material` name.