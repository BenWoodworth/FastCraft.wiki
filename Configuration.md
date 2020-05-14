A configuration has not yet been implemented. One will be added in a future release.

An issue for adding a configuration can be found here:
https://github.com/BenWoodworth/FastCraft/issues/162

## Configuration Options
- `disable-recipes`: Recipes to hide in FastCraft.
  - `recipe-ids` (Expr List): Recipe IDs to disable.
- `layout`: User interface customization.
  - `height`: The inventory height. Can be in the range `1..6`.
  - `recipe-buttons`: The region containing craftable recipes. Buttons can be placed in this region.
    - `row` (Int): The row the recipe region begins. The topmost row is `0`. 
    - `column` (Int): The column the recipes begin to appears in. The leftmost column is `0`.
    - `width` (Int): The width of the region containing the recipes.
    - `height` (Int): The height of the region containing the recipes.
  - `buttons`
    - `crafting-grid-button`, `craft-amount-button`, `refresh-button`, `page-button`:
      - `enable` (Boolean)
      - `item` (Item)
      - `row` (Int): The row the button appears in. The topmost row is `0`. 
      - `column` (Int): The column the button appears in. The leftmost column is `0`.
  - `background`:
    - `enable` (Boolean)
    - `item` (Item)