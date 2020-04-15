# Contributing Localizations
FastCraft's language files can be found [here](https://github.com/BenWoodworth/FastCraft/tree/master/fastcraft-core/src/main/resources/lang). To contribute a new localization, [create a pull request](https://github.com/BenWoodworth/FastCraft/pulls), or [create an issue](https://github.com/BenWoodworth/FastCraft/issues) with your localization file. Minecraft's locales and locale codes can be found [here](https://minecraft.gamepedia.com/Language#Available_languages), under **Available Languages**.

# Customizing FastCraft Text
Configuring FastCraft text is currently not supported, but will be [coming in the future](https://github.com/BenWoodworth/FastCraft/milestones). As a workaround, the language files in FastCraft.jar can be edited pretty easily. In FastCraft.jar there's a lang/ folder, and the language files in there can be edited.

To edit FastCraft text:
1. Rename FastCraft.jar to FastCraft.zip
2. Open FastCraft.zip, and edit the files in lang/ as desired
3. Rename FastCraft.zip back to FastCraft.jar

# Change Item Name Language
![item names](https://user-images.githubusercontent.com/1829157/79144758-7ed57300-7d8d-11ea-9ebd-a47815bf85c0.png)

Currently, [item names only show up in English](https://github.com/BenWoodworth/FastCraft/issues/160). This will be fixed in a later release, but for now, here is a workaround for Minecraft 1.13+:
1. Download your locale file
   - Go to https://github.com/InventivetalentDev/minecraft-assets/branches/all
   - Search for your server's Minecraft version and click on it
   - Go to `assets/minecraft/lang/`
   - Go to open the locale file you want, click Raw, and download it
2. Rename the file to en_us.json (e.g. `zh_cn.json` -> `en_us.json`)
3. Rename your server jar to .zip (e.g. `CraftBukkit.jar` -> `CraftBukkit.zip`)
5. Open the server zip and go to `assets/minecraft/lang/`
6. Replace the `en_us.json` file in the zip with the one you downloaded
7. Rename the server zip back to .jar (e.g. `CraftBukkit.zip` -> `CraftBukkit.jar`)