# Blacklisting recipes
Stop certain recipes from appearing in the FastCraft interface using the `blacklist.yml` config file.

## Specific recipes
Disable specific recipes in the FastCraft using the recipe's hash:
1. Have the unwanted recipe show up in the FastCraft interface.
2. Close the interface, and run the command `/fastcraft craft fastcraft*`
3. Hover over the recipe you want to disable, and take note of the Hash.
4. Add the hash the `hashes` section of `blacklist.yml`, in the form `<name>: <hash>`.
   * Replace `<name>` with text, maybe the recipe name. It's for your own reference.
   * Replace `<hash>` with the hash code from step 3.

Example:
```
  hashes:
    bread: LH8FGFI
```