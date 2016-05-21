A common problem server owners run into is conflicting commands. For FastCraft+, many server owners have reported /cr clashing with CrateReloaded's /cr command, and /wb conflicting with a world border command. This page will show you how to fix these conflicts.

The commands.yml file can be used to tell Bukkit to use another plugin's command instead of the FastCraft+ command with the same name.

This is an example commands.yml file that tells Bukkit to use CrateReloaded's /cr command instead:
```
command-block-overrides: []
aliases:
  cr:
  - cratereloaded:cr $1-
```

This template can be used for other commands/plugins:
```
command-block-overrides: []
aliases:
  <command>:
  - <plugin name>:<command> $1-
```

The plugin name can be found in the server console where the plugins load. For instance, the plugin name for FastCraft+ is FastCraftPlus:
```
[12:52:00 INFO]: [FastCraft+] Enabling FastCraftPlus v0.21.1
```