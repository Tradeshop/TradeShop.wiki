`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                                             | Aliases             | Usage                             | Versions        | Permission    |
|-----------------------------------------------------|---------------------|-----------------------------------|-----------------|---------------|
| [What](Info-Player-Commands#What)                   | peek, shop, view    | /TradeShop what                   | [2.0.0+][2.0.0] | [Info][Perm]  |
| [Who](Info-Player-Commands#Who)                     | N/A                 | /TradeShop who                    | [2.0.0+][2.0.0] | [Info][Perm]  |
| [Multi](Info-Player-Commands#Multi)                 | multiply, many      | /TradeShop multi `[amount]`       | [2.1.0+][2.1.0] | [N/A][Perm]   |
| [Status](Info-Player-Commands#Status)               | stats, s            | /TradeShop status `[Player Name]` | [2.3.0+][2.3.0] | [Info][Perm]  |
| [Toggle Status](Info-Player-Commands#Toggle-Status) | togglemotd, tstatus | /TradeShop togglestatus           | [2.3.0+][2.3.0] | [Info][Perm]  |



### What

This command shows the player the exact costs and products of a shop in a gui.

### Who

This command allows the player to view all [users][shopUsers] of a shop.

### Multi

With no variable, this command will tell the player what their current [multiplier][multiBuy] is.

With a variable, this command will set the players [multiplier][multiBuy] to the given amount.

### Status

This command allows the player to view all the status of all shops the player has a relation to.

### Toggle Status

Toggles the join message containing the list of shops the player has a relation to.


# More Information

See

* [Multiply Trade][multiBuy] for more information about purchase multipliers.
* [Permissions][Perm] for more information about permissions.

[Perm]: Permissions
[2.0.0]: 2.0.0-Release-notes
[2.1.0]: 2.1.0-Release-notes
[2.3.0]: 2.3.0-Release-notes
[multiBuy]: Multiply-Trade
