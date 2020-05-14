Using a resource pack, the FastCraft UI can be configured to look like this:

![Custom UI](https://github.com/BenWoodworth/FastCraft/raw/master/assets/fastcraft-ui.png)

This resource pack re-textures `light_gray_stained_glass_pane`s (with custom data) so it seamlessly fills in item slots. This item works particularly well, since the default texture is basically invisible in item slots, since it's the same color. So, if a player doesn't have this resource pack, the FastCraft UI won't look ugly.

### Setting up the resource pack
The resource pack can be found here:
https://github.com/BenWoodworth/FastCraft/tree/master/assets/resource-pack

Find 

### Configuring FastCraft (Minecraft 1.14+)
To make FastCraft work with this resource pack, change these settings in the plugin configuration:
- `layout`.`background`:
  - `enable`: `true`
  - `item`: `light_gray_stained_glass_pane{CustomModelData:0,display:{Name:"\"\""}}`

### Configuring FastCraft (Minecraft pre-1.14)
- `layout`.`background`:
  - `enable`: `true`
  - `item`: `diamond_hoe{Unbreakable:1,Damage:1,display:{Name:"\"\""},HideFlags:63}`