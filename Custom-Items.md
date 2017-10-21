Custom Items (Introduced in [update 1.7.0](https://github.com/SparklingComet/TradeShop/wiki/1.7-Release-notes)) allows server owners to create custom items that can be used in trades

## How to Use
Simply use the name of the custom item in place of the item material on any trade sign.<br />
For example, by default there is a custom item named `Key`.<br />
If you wanted to receive this item the 3<sup>rd</sup> line of the sign would be `1 Key`

## Related Config
* `allow-custom-illegal-items:` 
  - Whether or not to allow Custom Items when they use a [Illegal Item](https://github.com/SparklingComet/TradeShop/wiki/Illegal-Items)
* `customitems.yml` 
  - List of all custom items on the server.
  - It is recommended that you not edit this unless you know what you are doing. <br />
Items can be added and deleted from within the game using commands.

## Related Commands
All commands can be seen on the [Commands Page](https://github.com/SparklingComet/TradeShop/wiki/Commands)
* `/ts getCustomItems`
  - Shows list of all custom items on server
* `/ts addItem <Item Name>`
  - Adds the item in hand to the custom items config with name specified
* `/ts removeItem <Item Name>`
  - Removes specified item from config

## More information
* [1.7 Release notes](https://github.com/SparklingComet/TradeShop/wiki/1.7-Release-notes)
* [Commands](https://github.com/SparklingComet/TradeShop/wiki/Commands)
* [Illegal Items](https://github.com/SparklingComet/TradeShop/wiki/Illegal-Items)
* [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

## Conflicts
* None