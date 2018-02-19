```
[Server thread/INFO]: [FastCraft] Enabling FastCraft v2.0.2
[Server thread/WARN]: org.bukkit.configuration.InvalidConfigurationException: expected '<document start>', but found BlockMappingStart
 in 'string', line 12, column 1:
    language: EN
    ^
```

Steps to fix:
- Rename FastCraft plugin file from `.jar` to `.zip`.
- Open it, and edit the `plugin.yml` file.
- Remove the lines before `language: EN`, starting from the line `# If the language specified...`.
- Save, then rename the plugin file back to `.zip`.
