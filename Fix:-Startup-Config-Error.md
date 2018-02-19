## Console Error
```
[Server thread/INFO]: [FastCraft] Enabling FastCraft v2.0.2
[Server thread/WARN]: org.bukkit.configuration.InvalidConfigurationException: expected '<document start>', but found BlockMappingStart
 in 'string', line 12, column 1:
    language: EN
    ^
```

## Config: plugin.yml
```
     # Plugin configuration for FastCraft

-->  # If the language specified does not exist, a new language file will
-->  # be added to the lang folder in the FastCraft plugin directory.
-->  # Available languages:
-->  # English (EN), Deutsch (DE), Espa\xf1ol (ES)
-->  "# \u0420\u0443\u0441\u0441\u043a\u0438\u0439 \u044f\u0437\u044b\u043a (RU),\
-->    \ \u010ce\u0161tina (CS),"
-->  # T\xfcrk\xe7e (TR), Nederlands (NL),
-->  # \u4e2d\u6587 (ZH-CN), \u53f0\u8a9e (ZH-TW),
-->  # Ti\u1ebfng Vi\u1ec7t (VI), Polskie (PL)
     language: EN

     # Whether FastCraft is enabled for players by default.
     default-enabled: true

     ...
```

## Steps to Fix
- Rename FastCraft plugin file from `.jar` to `.zip`.
- Open it, and edit the `plugin.yml` file.
- Remove the lines before `language: EN`, shown with an arrow (`-->`) above.
- Save, then rename the plugin file back to `.jar`.
