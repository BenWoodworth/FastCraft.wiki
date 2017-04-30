# Blacklisting recipes
Stop certain recipes from appearing in the FastCraft interface using the `blacklist.yml` config file. Alternatively.

## Specific recipes
### Disable specific recipes in the FastCraft using the recipe's hash:
1. Have the unwanted recipe show up in the FastCraft interface.
2. Close the interface, and run the command `/fastcraft craft fastcraft*`
3. Hover over the recipe you want to disable, and take note of the Hash.
4. In the `hashes` section of the `blacklist.yml` file, add the hash.
   * Should be written like `<item name>: <hash>`
   * Replace `<item name>` with anything. It's just for your own reference.
   * Replace `<hash>` with the hash code from step 3.

### Example:
```
  hashes:
    bread: LH8FGFI
```