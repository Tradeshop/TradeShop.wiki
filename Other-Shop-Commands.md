`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                              | Aliases        | Usage                       | Versions        | Permission   |
|--------------------------------------|----------------|-----------------------------|-----------------|--------------|
| [Close](Other-Shop-Commands#Close)   | N/A            | /TradeShop close            | [2.0.0][2.0.0]+ | [N/A][Perm]  |
| [Multi](Other-Shop-Commands#Multi)   | multiply, many | /TradeShop multi `[amount]` | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [Open](Other-Shop-Commands#Open)     | N/A            | /TradeShop open             | [2.0.0][2.0.0]+ | [N/A][Perm]  |
| [Switch](Other-Shop-Commands#Switch) | N/A            | /TradeShop switch           | [2.0.0][2.0.0]+ | [Edit][Perm] |


### Close

This command allows the player to close a shop they are looking at if they are a [user][shopUsers] that is capable of closing it.

### Multi

With no variable, this command will tell the player what their current [multiplier][multiBuy] is.

With a variable, this command will set the players [multiplier][multiBuy] to the given amount.

### Open

This command allows the player to open a shop they are looking at if they are a [user][shopUsers] that is capable of opening it.

### Switch

This command allows the player to switch a shop they are looking at between a [Trade][shopType] and [BiTrade][shopType] shop if they are a [user][shopUsers] that is capable of switching it.

# More Information

See

* [Shop Users][shopUsers] for more information about shop users and what each level can do. 
* [Sign Type][shopType] for more information about shop types.
* [Multiply Trade][multiBuy] for more information about purchase multipliers.
* [Permissions][Perm] for more information about permissions. 
* [2.0 Release Notes][2.0.0] for more information about the 2.0 release. 
* [2.1 Release Notes][2.1.0] for more information about the 2.1 release. 

[multiBuy]: Multiply-Trade
[shopType]: Sign-Types
[shopUsers]: Shop-Users
[Perm]: Permissions
[2.0.0]: 2.0-Release-notes
[2.1.0]: 2.1-Release-notes