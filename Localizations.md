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
1. Download the locale file for your server's version of Minecraft
   - Go to https://github.com/InventivetalentDev/minecraft-assets/branches/all
   - Search for your server's Minecraft version and click on it
   - Go to `assets/minecraft/lang/`
   - Go to open the locale file you want, click Raw, and download it
2. Move the file to `plugins/FastCraft/minecraft-lang-override-<minecraft version>.json`
   - e.g. `plugins/FastCraft/minecraft-lang-override-1.15.2.json`

You should now see a message like this when the server starts up:
```
[14:04:02] [Server thread/INFO]: [FastCraft] Enabling FastCraft v3.1.1
[FastCraft] Using minecraft-lang-override-1.15.2.json for Minecraft localizations
```