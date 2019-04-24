Multi-access (Updated in [update 2.0.0](https://github.com/SparklingComet/TradeShop/wiki/2.0-Release-notes)) allows shop owners to give a user permissions and access to their tradeshops. Currently, there are five types of access level:
* ``Shopper`` - Default access level, aka everyone (normal buyers);
* ``Member`` - Every shop has its members, aka players the owner trusts and have permissions to open the chests and manage the shops' inventories;
* ``Manager`` - A step up from the members, these players can access the shops' inventories, change what the shop sells/buys and the quantities, and remove ``Members`` from the shop;
* ``Owner`` - The owner of the shop, who has permission to break the sign/chest as well as grant/revoke ``Mamber`` and ``Manager`` access to/from other users;
* ``Admin`` - Usually server operators or players with the permission [``tradeshop.admin``](https://github.com/SparklingComet/TradeShop/blob/master/src/main/java/org/shanerx/tradeshop/Utils.java#L48).

## Versions prior to 2.0
For versions 1.6.x-1.8.x please view the old version of Multi-access [here](https://github.com/SparklingComet/TradeShop/wiki/Multi-access-Pre-2.0).

## More information
See the
* [2.0 Release notes](https://github.com/SparklingComet/TradeShop/wiki/2.0-Release-notes) for more information about the update
* [Command Reference](https://github.com/SparklingComet/TradeShop/wiki/Commands) for more information on how to manage your shop's collaborators.

## Conflicts
* Plugins that modify the chest inventory's title may cause conflicts. If you see errors and think it may be because of this, submit an issue ticket [here](https://github.com/SparklingComet/TradeShop/issues).
* As of 2.0.0, **CraftBukkit/Spigot 1.12** (and their forks) are **no longer compatible!** We will **not** accept reports about this nor will this be fixed. Read the [2.0 Release notes](https://github.com/SparklingComet/TradeShop/wiki/2.0-Release-notes) for more information.